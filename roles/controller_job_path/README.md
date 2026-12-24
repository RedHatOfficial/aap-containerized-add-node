# controller_job_path

Read the controller's job execution base path with
`awx-manage print_settings AWX_ISOLATION_BASE_PATH` (via `podman exec` on the controller task
container).

The controller sends this exact absolute path with every job, and ansible-runner on the
execution node creates it. A node whose
`<install user home>/aap/controller/data/job_execution` differs from it fails every job with
`PermissionError` (issue #113). The `preflight` role compares the node with this value, and
`generate_bundle` records it in the offline bundle so `install.yml` can check it.

Publishes:

- `aap_add_node_controller_job_execution_dir` (no trailing slash)

## Requirements

- SSH to the controller and a running controller task container (same prerequisites as
  `assert_controller_container`, which callers run first).

## Role Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `aap_add_node_controller_container` | `automation-controller-task` | Podman name of the controller task container |
| `aap_add_node_controller_target` | `''` | Override controller host (default `automationcontroller[0]`) |

See `meta/argument_specs.yml`.

## Dependencies

None. Call it after `assert_controller_container`.

## Example Playbook

```yaml
- hosts: localhost
  roles:
    - role: redhat_official.aap_containerized_add_node.assert_controller_container
    - role: redhat_official.aap_containerized_add_node.controller_job_path
```

## License

GPL-3.0-or-later
