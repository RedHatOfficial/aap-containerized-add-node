# S-090: Non-Root User Matrix (Online and Offline)

## Metadata

- **Priority**: P1
- **Topology**: AIO + EN (outbound dial)
- **Status**: Run 2026-12-23 (AAP 2.7-13.2 AIO, RHEL 9.9, controller user `aap`)
- **Tracking**: [#113](https://github.com/RedHatOfficial/aap-containerized-add-node/issues/113)

## Description

Determine whether online/SSH and offline-bundle installs both support an arbitrary dedicated
non-root user, or whether the offline path (or both) require the controller's install user.
Investigation and documentation first: no implementation change until this matrix is run.

## Prerequisites

| Requirement | Value |
|-------------|-------|
| Controller | Containerized AAP 2.6+ AIO; record its install user: `aap` (lab: AAP 2.7-13.2 bundle install) |
| Node | One rebuildable RHEL 9.x EN (>= 4 GB RAM, >= 32 GB disk, prefer 64 GB); snapshot before each case |
| Users on node | `aap` and a second dedicated user, e.g. `autouser` |
| EE | One execution environment image loadable by the node user (registry or preloaded) |

## Matrix

| # | Method | Node user | Result | Notes |
|---|--------|-----------|--------|-------|
| 1 | Online/SSH | `aap` | PASS | 2026-12-23, AAP 2.7-13.2 AIO (install user `aap`). `add_node.yml` failed=0; Demo Job Template successful on node-only instance group; job_execution dir owned by `aap`, Linger=yes |
| 2 | Online/SSH | other user (`nodeuser`) | FAIL | 2026-12-23. Install `failed=0`, node Ready (capacity 136), receptor up, Linger=yes, `~/aap/controller/data/job_execution` under `/home/nodeuser`. Job status `error`: `PermissionError: [Errno 13] Permission denied: '/home/aap'` (ansible-runner `os.makedirs(private_data_dir)`). Cause: controller global setting `AWX_ISOLATION_BASE_PATH=/home/aap/aap/controller/data/job_execution` (installer `controller_data_dir`) is sent for every job, so every node needs that exact path |
| 3 | Offline bundle | `aap` | PASS | 2026-12-23. `generate_bundle` (images included) + bundle `install.yml` as `aap`, failed=0. Needed manually: `podman-remote` (README prereq 4) and EE preloaded from installer bundle `images/ee-supported-rhel9.tar.gz` (prereq 9); without the EE the job fails pulling from registry.redhat.io. Demo Job Template successful on node-only group; job_execution owned by `aap`, Linger=yes |
| 4 | Offline bundle | other user (`nodeuser`) | FAIL | 2026-12-23. Offline install failed=0, node Ready, receptor up, Linger=yes, EE preloaded. Job `error`: `PermissionError: [Errno 13] Permission denied: '/home/aap'` (same as case 2) |

## Steps (per case, from a clean snapshot)

1. Create the user, enable linger (`loginctl enable-linger <user>`), confirm rootless Podman works.
2. Install: online (`add_node.yml`, `ansible_user=<user>`) or offline (`generate_bundle` then bundle `install.yml` as `<user>`).
3. Controller UI: Administration → Topology — node is Ready.
4. Run a job (trivial playbook) with an EE on an instance group containing only this node.
   Record success, or the exact error (e.g. `PermissionError: /home/...`).
5. Verify on the node as `<user>`:
   - `podman ps` shows receptor; `systemctl --user status receptor` active
   - `ls -ld ~/aap/controller/data/job_execution` exists and matches the path in the job error/logs
   - `loginctl show-user <user> | grep Linger`
   - Mesh: `receptorctl --socket <sock> status` lists the controller
6. Cleanup: deprovision/uninstall, then confirm no receptor containers, user units, or `~/aap` leftovers.

## Findings (2026-12-23)

- Result is driven by the user, not the method: `aap` passes online and offline; `nodeuser` fails
  both with `PermissionError: /home/aap`. The offline path is not the outlier.
- Root cause: controller setting `AWX_ISOLATION_BASE_PATH` (installer `controller_data_dir` +
  `/job_execution`, here `/home/aap/aap/controller/data/job_execution`) is global and sent with
  every job; ansible-runner on the node does `os.makedirs` on that exact path. A node needs the
  same absolute path, which a different user's home does not provide.
- Offline-only prerequisites hit in the lab (documented, not bugs): `podman-remote` and a preloaded
  EE in the node user's rootless store.
- Unrelated: `playbooks/generate_bundle.yml` uses short role names (fails outside the repo layout
  unless `ANSIBLE_ROLES_PATH` is set); `community.general` is not in the installer bundle.

## Decision

**Both require the controller's user** (path). Documented and enforced with a preflight/`install.yml`
assertion that states the reason: [ADR-006](../../adrs/ADR-006-job-execution-path-match.md).
Caution notes in OFFLINE.md, TROUBLESHOOTING.md and the bundle README now state the rule
definitively. Verified 2026-12-23 in the lab: online preflight fails `nodeuser` with expected/actual paths
and passes `aap`; offline `install.yml` as `nodeuser` stops at the new assert (before any change) and
`aap` passes it.

### Verification of the fix with a non-`aap` controller user (2026-12-23)

Controller rebuilt from scratch with install user `autouser` (AAP 2.7-13.2 AIO); node users `aap` and `autouser`:

| Check | Result |
|-------|--------|
| Online preflight, node user `aap` | Blocked: expects `/home/autouser/aap/controller/data/job_execution`, node would use `/home/aap/...` |
| Online preflight + full `add_node.yml`, node user `autouser` | Pass; Demo job successful on node-only instance group |
| Offline `install.yml`, node user `aap` | Stops at the path assertion (2 tasks, no changes) |
| Offline `install.yml` (images in bundle, EE preloaded), node user `autouser` | Pass; Demo job successful |
| Hop bundle | `vars.yml` has no `controller_job_execution_dir`; no job-path check applies |
| `aap_add_node_preflight_enabled=false` (controller user `aap`) | Bundle still records the controller path |

The rule is "same job execution path as the controller", not "user `aap`".

Original decision matrix:

- Online arbitrary user OK, offline fails -> align offline config with the online contract (new ADR if architectural).
- Both require the controller's user (or `aap`) -> document and enforce with a preflight assertion and the stated reason.
- Both OK -> remove the "match the controller's user" caution from OFFLINE.md, TROUBLESHOOTING.md, and the bundle README.
