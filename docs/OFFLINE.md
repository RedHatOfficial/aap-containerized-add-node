# Offline (Air-Gapped) Installation

Add execution or hop nodes without SSH access from the control host to the target nodes.

## When to Use

- Control host cannot SSH to execution nodes (security policy)
- Execution nodes in isolated network segment
- Strict egress-only policies on EN networks
- Compliance requirements prevent direct access
- Hybrid cloud: controller in cloud, ENs on-premises
- Customer policy prohibits SSH from external hosts

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            CONTROL HOST                                      │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ ansible-playbook generate_bundle.yml                                   │ │
│  │   - SSH to controller (fetch CA, pre-register instance)               │ │
│  │   - Mint TLS certificates for target node                             │ │
│  │   - Create self-contained archive                                     │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
│                                    │                                         │
│                                    ▼                                         │
│                        offline-bundle-exec1.tar.gz                          │
└─────────────────────────────────────│───────────────────────────────────────┘
                                      │
                    [Transfer via approved channel]
                    (USB, secure file transfer, etc.)
                                      │
                                      ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           EXECUTION NODE                                     │
│  ┌────────────────────────────────────────────────────────────────────────┐ │
│  │ tar -xzf offline-bundle-exec1.tar.gz                                   │ │
│  │ cd offline-bundle-exec1                                                │ │
│  │ ansible-playbook -c local install.yml                                  │ │
│  │   - Install receptor from bundle                                       │ │
│  │   - Configure TLS from pre-minted certs                                │ │
│  │   - Start receptor service                                             │ │
│  └────────────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Preflight Checks

Offline bundle generation runs **controller-side preflight only**:
- SSH to controller
- Controller task container running
- AIO disruption warning (if local-only)
- Required variables provided

**Not checked** (no SSH to target):
- Target node SSH access
- Target node DNS resolution
- Target node firewall/connectivity
- Machine-ID uniqueness

Skip preflight: `-e aap_add_node_preflight_enabled=false`

## Prerequisites

### Control Host

- SSH access to controller (to fetch mesh CA and pre-register instance)
- `aap_setup_dir` pointing to installer directory
- Python cryptography library (`pip install cryptography`)

### Target Execution Node

- RHEL 9 or 10 with valid subscription
- Rootless `podman` installed and configured for target install user
- `podman-remote` installed for the target install user
- Rootless Podman API socket available to user systemd (`podman.socket`)
- `ansible-core` installed (to run the install playbook)
- Non-root AAP install user available on target, whose home gives the **same job execution
  path as the controller** (normally the same username as the controller's install user). The
  controller sends one job path under its own home with every job, so a different path fails every job (see [ADR-006](https://github.com/RedHatOfficial/aap-containerized-add-node/blob/devel/.sdlc/adrs/ADR-006-job-execution-path-match.md)
  and [S-090](https://github.com/RedHatOfficial/aap-containerized-add-node/blob/devel/.sdlc/testing/scenarios/S-090-nonroot-user-matrix.md))
- User lingering enabled: `sudo loginctl enable-linger <install-user>`
- TCP `27199` allowed by host firewall before install
- Receptor container image available:
  - Pre-pulled: `podman pull registry.redhat.io/ansible-automation-platform-26/receptor-rhel9:latest`
  - Or included in bundle with `aap_add_node_bundle_include_images=true`

**Note:** Image path varies by AAP version:
- AAP 2.5: `ansible-automation-platform-25/receptor-rhel8`
- AAP 2.6: `ansible-automation-platform-26/receptor-rhel9`

## Step 1: Generate Bundle

Run on the control host (which has SSH to the controller):

```bash
cd /path/to/aap_add_node/collection

ansible-playbook playbooks/generate_bundle.yml \
  -i inventory.yml \
  -e aap_setup_dir=/path/to/ansible-automation-platform-containerized-setup-2.x \
  -e _target_hostname=exec1.example.com \
  -e _receptor_peers='["controller.example.com"]'
```

The generator records the resolved Receptor image in `vars.yml`. Set
`receptor_image_override=...` only when intentionally selecting a different compatible image.

### Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `_target_hostname` | Yes | - | FQDN of target execution node |
| `_receptor_peers` | Yes | - | JSON list of peer hostnames to connect to |
| `_target_type` | No | `execution` | Node type: `execution` or `hop` |
| `_receptor_port` | No | `27199` | Receptor TCP port |
| `aap_add_node_bundle_include_images` | No | `false` | Include receptor container image (~500MB) |
| `aap_add_node_bundle_output_dir` | No | `./offline-bundles` | Output directory |

### Output

```
offline-bundles/
└── offline-bundle-exec1.example.com-2026-08-11.tar.gz
```

## Step 2: Transfer Bundle

Transfer the bundle to the target node via your approved secure channel:

- USB drive
- Secure file transfer (SFTP, SCP via jump host)
- Internal file share
- Sneakernet

**Security note:** The bundle contains TLS private keys. Handle with care and delete after installation.

## Step 3: Install on Target Node

On the target execution node:

```bash
# Extract bundle
tar -xzf offline-bundle-exec1.example.com-2026-08-11.tar.gz
cd offline-bundle-exec1.example.com-2026-08-11

# Review README and vars.yml
cat README.md
cat vars.yml

# Enable user services across logout/reboot (one-time host setup)
sudo loginctl enable-linger "$USER"

# Run install as the non-root AAP install user
ansible-playbook -c local install.yml
```

## Step 4: Verify

Wait 1-2 minutes for heartbeat, then verify:

```bash
# On the execution node
systemctl --user status receptor
journalctl --user -u receptor -f
podman logs receptor

# On the controller
podman exec automation-controller-task awx-manage list_instances
```

Look for green output with recent heartbeat timestamp. Capacity indicates controller
registration, not successful execution of every customer job.

### Manual job validation

Customer validates execution with a representative job template after mesh registration:

1. Select an existing customer-approved job template.
2. Select an instance group containing the new execution node.
3. Run the job using the customer's execution environment, credentials, and inventory.
4. Confirm expected output and inspect job/Receptor logs if it fails.

This remains manual. The collection cannot assume `Demo Template`, execution environment,
credentials, inventory, or project content exists in customer deployments.

The offline bundle contains the Receptor image only. It does not contain customer execution
environment images such as `ee-supported-rhel9`. Before running a job, the target must have
the selected execution environment loaded into the same rootless Podman store used by the
install user, or have registry access and rootless registry credentials.

The install also creates and bind-mounts the target user's
`ansible_user_dir/aap/controller/data/job_execution` directory. This path must remain
available to both the Receptor container and rootless Podman because AAP passes job data and
execution-environment bind mounts using that absolute path. The controller sends its own path
(`AWX_ISOLATION_BASE_PATH`) with every job, so the node's install user must have the same home as
the controller's. `install.yml` checks this before changing anything and stops with the expected
and actual paths; otherwise jobs fail with `PermissionError: /home/<controller-user>` ([#113](https://github.com/RedHatOfficial/aap-containerized-add-node/issues/113)).

Check Controller UI: **Administration → Topology** — node should appear with "Ready" status.

## Bundle Contents

```
offline-bundle-<hostname>-<date>/
├── README.md               # Installation instructions
├── install.yml             # Local install playbook
├── vars.yml                # Configuration variables
├── receptor/
│   ├── receptor.conf       # Receptor configuration
│   ├── work_public_key.pem # Work signature verification
│   └── tls/
│       ├── receptor.crt    # Node TLS certificate
│       ├── receptor.key    # Node TLS private key (SENSITIVE)
│       └── ca/
│           └── mesh-CA.crt # Mesh CA certificate
└── images/                 # (Optional) Container images
    ├── receptor.tar.gz     # Receptor image
    └── README.txt          # Image loading instructions
```

## Including Container Images

For fully air-gapped environments where the target node cannot pull from a registry:

```bash
ansible-playbook playbooks/generate_bundle.yml \
  -i inventory.yml \
  -e aap_setup_dir=/path/to/setup \
  -e _target_hostname=exec1.example.com \
  -e _receptor_peers='["controller.example.com"]' \
  -e aap_add_node_bundle_include_images=true
```

This increases bundle size from ~50KB to ~500MB but includes the receptor container image.

On the target node, the install playbook will automatically load the image from the bundle.
Execution environment images remain a customer-managed prerequisite and are not loaded by
this playbook.

## Hybrid Cloud Example

Controller in cloud, ENs on-premises, no SSH from control host to ENs:

```bash
# Generate bundle for hop node (install first)
ansible-playbook playbooks/generate_bundle.yml \
  -i inventory.yml \
  -e aap_setup_dir=/path/to/setup \
  -e _target_hostname=hop-onprem.example.com \
  -e _target_type=hop \
  -e _receptor_peers='["aap-controller.cloud.example.com"]' \
  -e aap_add_node_bundle_include_images=true

# Generate bundle for each on-prem EN
ansible-playbook playbooks/generate_bundle.yml \
  -i inventory.yml \
  -e aap_setup_dir=/path/to/setup \
  -e _target_hostname=exec-onprem-01.example.com \
  -e _receptor_peers='["hop-onprem.example.com"]' \
  -e aap_add_node_bundle_include_images=true
```

**Installation order:** Transfer bundles to on-prem site, install hop first, then ENs.

```
Cloud Controller ◄── outbound dial ── On-Prem Hop ◄── On-Prem EN1
                                          ▲
                                          └───── On-Prem EN2
```

## Split Network with Jumpbox

When control host cannot directly SSH to both controller and execution node (different network segments, each behind a jumpbox):

```
Control Host ──► Jumpbox A ──► Controller (Network A)
             ──► Jumpbox B ──► Execution Node (Network B)
```

### Option 1: ProxyJump Inventory

If control host can reach jumpbox(es) that can reach target nodes:

```yaml
# inventory-proxyjump.yml
all:
  vars:
    ansible_user: ansible
    registry_username: "{{ lookup('env', 'REGISTRY_USERNAME') }}"
    registry_password: "{{ lookup('env', 'REGISTRY_PASSWORD') }}"

  children:
    automationcontroller:
      hosts:
        controller.networkA.com:
          ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o ProxyJump=ansible@jumpboxA'
          ansible_python_interpreter: /usr/bin/python3

    execution_nodes:
      hosts:
        exec1.networkB.com:
          ansible_ssh_common_args: '-o StrictHostKeyChecking=no -o ProxyJump=ansible@jumpboxB'
          receptor_peers:
            - controller.networkA.com
```

**Tested:** 2026-08-12 with macOS control host, RHEL9 jumpbox.

**See also:** [examples/inventory-proxyjump.yml](https://github.com/RedHatOfficial/aap-containerized-add-node/blob/devel/examples/inventory-proxyjump.yml)

### Option 2: Offline Bundle (Recommended)

Better for strict network separation:

1. **Generate bundle** via JumpboxA to controller:
   ```bash
   ansible-playbook playbooks/generate_bundle.yml \
     -i inventory.yml \
     -e aap_setup_dir=/path/to/setup \
     -e _target_hostname=exec1.networkB.com \
     -e _receptor_peers='["controller.networkA.com"]'
   ```

2. **Transfer bundle** through approved channel to EN

3. **Install locally** on EN (no SSH needed):
   ```bash
   tar -xzf offline-bundle-*.tar.gz && cd offline-bundle-*
   ansible-playbook -c local install.yml
   ```

**Note:** Receptor mesh connectivity (TCP 27199) must still work between EN and controller at runtime.

## Troubleshooting

### Bundle generation fails

```bash
# Check SSH to controller
ssh controller.example.com "podman ps | grep controller"

# Check mesh material exists
ssh controller.example.com "ls ~/aap/receptor/etc/certs/"
```

### Install playbook fails

```bash
# Check ansible is available
ansible --version

# Check podman is available
podman --version

# Check receptor image (AAP 2.6)
podman image exists registry.redhat.io/ansible-automation-platform-26/receptor-rhel9:latest

# List available receptor images
podman images | grep receptor
```

### capacity=0 after installation

Check controller task logs for errors:

```bash
# On controller
podman logs automation-controller-task 2>&1 | grep -i "exec1"
```

Common causes:
- **PermissionError under the install user's home** — use a bundle generated from current
  templates. Offline install must run rootless as the AAP install user. The generated user
  service mounts the rootless receptor home volume at that user's `ansible_user_dir`, sets
  `HOME` to the same path, and validates writability. This preserves AAP's
  `ansible-runner` private data directory paths.
- **Rootful Podman detected** — stop; do not run offline `install.yml` with `sudo`.
  Enable lingering with `sudo loginctl enable-linger <install-user>`, then rerun the
  playbook as that non-root user.
- **Execution environment launch fails** — verify `systemctl --user status podman.socket`.
  Offline Receptor needs rootless Podman socket access to launch execution environments. Also
  verify the selected EE exists in `podman images` as the install user. If the node is offline,
  transfer an architecture-compatible image archive and run `podman load` as that same user.
- **Registry authentication failed** — the target is trying to pull an EE that is not cached.
  Run `podman login registry.redhat.io` as the install user before an online pull, or load the
  EE image archive on the offline target. Rootful login/image storage is not visible to the
  rootless receptor service.
- **Wrong receptor image** — inspect `receptor_image` in `vars.yml`; the generator records
  the resolved image automatically. Use `receptor_image_override=...` at install time only
  when intentionally selecting a different compatible image.
- **Unknown instance** — Instance deprovisioned after bundle generation

### No heartbeat after installation

```bash
# Check receptor is running
systemctl --user status receptor
podman logs receptor
journalctl --user -u receptor -f

# Check mesh routing tables in logs (should show peers)
podman logs receptor 2>&1 | grep -i "routing table"

# Check firewall
firewall-cmd --list-ports | grep 27199
```

## Security Considerations

1. **TLS private keys in bundle** — Handle bundle as sensitive material
2. **Delete after installation** — Remove bundle from target node after successful install
3. **Secure transfer** — Use approved secure channels for transfer
4. **Audit trail** — Bundle generation is logged; document transfers in your change management
5. **Pre-registration** — Instance is registered on controller during bundle generation

## Related Documentation

- [TOPOLOGY.md](TOPOLOGY.md) — Topology patterns and firewall requirements
- [REQ-005](https://github.com/RedHatOfficial/aap-containerized-add-node/blob/devel/.sdlc/specs/REQ-005-offline-bundle.md) — Requirement specification
- [REQ-006](https://github.com/RedHatOfficial/aap-containerized-add-node/blob/devel/.sdlc/specs/REQ-006-hybrid-cloud-topology.md) — Hybrid cloud topology
