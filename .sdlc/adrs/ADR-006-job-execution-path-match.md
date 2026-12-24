# ADR-006: Node Install User Must Match the Controller's Job Execution Path

## Status

Accepted

## Date

2026-12-23

## Context

Issue [#113](https://github.com/RedHatOfficial/aap-containerized-add-node/issues/113) asked
whether online/SSH and offline-bundle installs both support an arbitrary dedicated non-root
user. Scenario [S-090](../testing/scenarios/S-090-nonroot-user-matrix.md) ran the matrix on
AAP 2.7-13.2 with a controller installed as `aap`:

| Method | Node user | Result |
|--------|-----------|--------|
| Online | `aap` | Pass |
| Online | other user | Fail: `PermissionError: /home/aap` |
| Offline | `aap` | Pass |
| Offline | other user | Fail: `PermissionError: /home/aap` |

The controller has one global setting, `AWX_ISOLATION_BASE_PATH` (installer
`controller_data_dir` + `/job_execution`), sent with every job. ansible-runner on the node
creates that exact path. The installer places the node's data directory under the node install
user's home, so the two paths only match when the node user's home equals the controller
user's home.

## Decision

**Require the node's job execution path to equal the controller's, and fail early with the
reason.** Do not change where the node stores its data.

- Online: `preflight` reads `AWX_ISOLATION_BASE_PATH` through the `controller_job_path` role
  and asserts it against `<node user home>/aap/controller/data/job_execution` for every
  execution node (hop nodes run no jobs and are skipped).
- Offline: `generate_bundle` records the controller path in `vars.yml`
  (`controller_job_execution_dir`); the bundle `install.yml` asserts it before changing
  anything.
- Practically: use an install user whose home gives the controller's path, normally the same
  username as the controller's install user. The name itself is not required to be `aap`.
- Online: the node path honors installer overrides, i.e. `controller_data_dir` (else
  `aap_volumes_dir` + `/controller/data`, else `<home>/aap/controller/data`) + `/job_execution`.
  The offline `install.yml` always uses `<home>/aap/controller/data/job_execution`.

## Alternatives Considered

### Alternative 1: Make arbitrary users work
Host prep (root) would create the controller's exact path on the node and grant the node user
access, with Receptor and the EE mounts using that path. Not tested: rootless Podman and
SELinux behavior for a path under another user's home, and creating `/home/<controller-user>`
on a node that has no such user. Deferred; a separate ADR if pursued.

### Alternative 2: Only document it
Leaves a late, confusing job-time failure (install reports success, jobs fail). Rejected.

## Consequences

- A mismatched node user now fails preflight (online) or `install.yml` (offline) with the
  expected and actual paths, instead of failing jobs after a successful install.
- Disabling preflight (ADR-005) also disables the online check; the offline `install.yml`
  check is part of the bundle and always runs.
- Bundles generated before this change have no `controller_job_execution_dir` and skip the
  check.
