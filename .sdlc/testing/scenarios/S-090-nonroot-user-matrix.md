# S-090: Non-Root User Matrix (Online and Offline)

## Metadata

- **Priority**: P1
- **Topology**: AIO + EN (outbound dial)
- **Status**: Not run
- **Tracking**: [#113](https://github.com/RedHatOfficial/aap-containerized-add-node/issues/113)

## Description

Determine whether online/SSH and offline-bundle installs both support an arbitrary dedicated
non-root user, or whether the offline path (or both) require the controller's install user.
Investigation and documentation first: no implementation change until this matrix is run.

## Prerequisites

| Requirement | Value |
|-------------|-------|
| Controller | Containerized AAP 2.6+ AIO; record its install user: `________` |
| Node | One rebuildable RHEL 9.x EN (>= 4 GB RAM, >= 32 GB disk, prefer 64 GB); snapshot before each case |
| Users on node | `aap` and a second dedicated user, e.g. `autouser` |
| EE | One execution environment image loadable by the node user (registry or preloaded) |

## Matrix

| # | Method | Node user | Result | Notes |
|---|--------|-----------|--------|-------|
| 1 | Online/SSH | `aap` | Not run | |
| 2 | Online/SSH | other user | Not run | |
| 3 | Offline bundle | `aap` | Not run | |
| 4 | Offline bundle | other user | Not run | |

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

## Decision (fill after the matrix)

- Online arbitrary user OK, offline fails -> align offline config with the online contract (new ADR if architectural).
- Both require the controller's user (or `aap`) -> document and enforce with a preflight assertion and the stated reason.
- Both OK -> remove the "match the controller's user" caution from OFFLINE.md, TROUBLESHOOTING.md, and the bundle README.
