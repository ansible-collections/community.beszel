# `community.beszel.agent`

Install and configure a [Beszel](https://github.com/henrygd/beszel) binary agent.

## Role Variables

### Authentication Variables

```yaml
agent_public_key: ""
```

Public key used for system-specific registration to authenticate the Beszel binary agent to the Beszel hub. **Must be provided**.

```yaml
agent_token: ""
# Example
agent_token: "633f71ba-e38b-4fdl-a454-3a214900b0u5"
```

> [!IMPORTANT]
> When `agent_token` is specified the `agent_hub_url` variable **must be provided** to ensure successful registration using the Universal token. This is because the Beszel binary agent connects to Beszel hub using WebSockets in this scenario.

Universal token used for automatic registration with Beszel hub.

```yaml
agent_hub_url: ""
# Example
agent_hub_url: https://beszel.example.tld
```

URL of the Beszel hub for the Beszel binary agent to connect to. When specified the Beszel binary agent connects via WebSocket to the Beszel hub. When specified the `agent_token` **must be provided** for successful registration.

### General Variables

```yaml
agent_state: present
```

State of the Beszel binary agent installation. Can be either `present` or `absent`.

```yaml
agent_version: latest
```

Version of the Beszel binary agent to install. Can be a specific version from GitHub (e.g., `v0.9.1`). The download is verified against the SHA-256 checksums published with the release.

```yaml
agent_port: 45876
```

Port for the Beszel binary agent to listen on.

```yaml
agent_install_dir: /usr/local/bin
```

Directory to install the Beszel binary agent into. The directory is created if it does not exist, but its owner and mode are left unchanged because the default is the shared `/usr/local/bin`. Only the `beszel-agent` binary is installed there (not the `LICENSE`, `readme.md` and `beszel-agent-launcher.sh` files from the release tarball), owned by `agent_user_name` with group `agent_user_group`.

```yaml
agent_user_name: beszel
```

Name of the user to create and run the Beszel binary agent as. The legacy
`agent_user` variable remains supported as a deprecated alias;
`agent_user_name` takes precedence when both are set.

```yaml
agent_user_group: "{{ agent_user_name }}"
```

Primary group for the Beszel binary agent user. The role creates a system group with this name. Defaults to the value of `agent_user_name`. To configure a different primary group:

```yaml
agent_user_group: monitoring
```

```yaml
# agent_user_uid: 1001
```

UID for the agent user used to run the Beszel binary agent (chosen automatically
by the OS if not specified). The legacy `agent_uid` variable remains supported
as a deprecated alias; `agent_user_uid` takes precedence when both are set.

```yaml
agent_args: ""
```

Custom arguments for the Beszel binary agent. See [Beszel - Agent Installation](https://beszel.dev/guide/agent-installation) for more details.

```yaml
agent_extra_filesystems: []
# Example with extra file systems
agent_extra_filesystems:
  - sdb1
  - sdc1
  - mmcblk0
  - /mnt/network-share
```

Extra filesystems to be monitored by the Beszel binary agent. Configures the [EXTRA_FILESYSTEMS](https://beszel.dev/guide/additional-disks#binary-agent) environment variable in the agent systemd unit file.

```yaml
# Example to only monitor specific sensors (supports * wildcards)
agent_sensors: "cpu_thermal,nct6798_*"
# Example to monitor all sensors except the listed ones
agent_sensors: "-nvme_composite,acpitz"
# Example to disable temperature monitoring
agent_sensors: ""
```

Temperature sensors to be monitored by the Beszel binary agent. All sensors are monitored if not specified. Configures the [SENSORS](https://beszel.dev/guide/environment-variables) environment variable in the agent systemd unit file.

```yaml
agent_smart_disks: []
# Example with disks to be S.M.A.R.T monitored by the Beszel binary agent
agent_smart_disks:
  - /dev/sda
  - /dev/nvme0n1
```

Disks to be S.M.A.R.T monitored by the Beszel binary agent. Installs `smartmontools` and configures the [Capabilities and DeviceAllow](https://beszel.dev/guide/smart-data) in the agent systemd unit file.

```yaml
agent_smart_udev_rule: true
```

When `agent_smart_disks` is not empty, install the udev rule `/etc/udev/rules.d/99-smartctl-disk-group.rules`, which gives the `disk` group access (mode `0660`) to NVMe devices (`/dev/nvme*`) and SATA/SCSI disks (`/dev/sd*`, whole disks only, not partitions), based on the Beszel [NVMe device permissions](https://beszel.dev/guide/smart-data#adjust-nvme-device-permissions) documentation. Some distributions, such as Ubuntu, create NVMe controller devices like `/dev/nvme0` as `root:root 0600`, so without this rule the agent logs `smartctl failed ... no serial number`. When the rule changes, the role reloads the udev rules, re-applies them to the existing devices and restarts the agent. Set to `false` to manage device permissions yourself; the rule is then removed, as it is when `agent_smart_disks` is empty.

```yaml
agent_smart_interval: 1h
```

Interval between S.M.A.R.T checks by the Beszel binary agent.

```yaml
agent_additional_devices:
  - device: /dev/zfs
    mode: rw
```

Devices and access modes to grant to the Beszel binary agent's systemd service. In this example, the Beszel binary agent monitors a [zfs storage pool](https://www.beszel.dev/guide/storage-pools#zfs).

```yaml
agent_package_updates_interval: 1h
# Example to disable package update checks
agent_package_updates_interval: "0"
```

Interval between [package update](https://github.com/henrygd/beszel/releases/tag/v0.21.0) checks by the Beszel binary agent (v0.21.0+), as a Go duration such as `30m` or `6h`. Set to `"0"` to disable the checks. The agent only reads the host's existing package manager cache (`apt`, `dnf`, `zypper`, `pacman` or `apk`) and does not refresh it, so the results are only as current as the host's own cache refresh (e.g. `apt-daily.timer` or `dnf-makecache.timer`).

```yaml
agent_icmp: false
```

Grant the Beszel binary agent the `CAP_NET_RAW` capability so it can send ICMP echo requests for [network monitors](https://beszel.dev/guide/network-monitors#icmp) (v0.20.0+). When `false`, ICMP monitors only work if the host allows unprivileged ICMP datagram sockets (`net.ipv4.ping_group_range`). The fallback to the system `ping` command is not available, because the unit sets `NoNewPrivileges=yes`. TCP, HTTP and DNS monitors need no extra permissions.

```yaml
agent_gpus: []
# Example for NVIDIA GPU
agent_gpus:
  - path: /dev/nvidia0
    type: nvidia
# Example for AMD GPU
agent_gpus:
  - path: /dev/card0
    type: amd
# Example for Intel GPU
agent_gpus:
  - path: /dev/card0
    type: intel
```

GPU devices to be monitored by the Beszel binary agent. Installs the required packages depending on the GPU type and configures the [DeviceAllow](https://beszel.dev/guide/gpu) directives in the agent systemd unit file. Intel GPUs also configure `CAP_PERFMON` as the service's ambient capability and capability bounding set.

```yaml
agent_disable_ssh: false
```

> [!IMPORTANT]
> When `agent_disable_ssh` is `true`, both `agent_hub_url` and `agent_token` **must be provided**. Without the SSH server, the WebSocket connection is the only way for the Beszel binary agent to reach the Beszel hub, and it requires both the hub URL and a universal token. The role fails if either is missing.

Disable the SSH server of the Beszel binary agent (v0.18.4+), so the agent only connects to the Beszel hub via WebSocket and no longer listens on `agent_port`.

```yaml
agent_service_enabled: true
```

Enable the Beszel binary agent systemd service on boot.

```yaml
agent_service_state: started
```

State of the Beszel binary agent systemd service.

```yaml
agent_name: ""
# Example
agent_name: "My host"
```

Name of the host in the Beszel hub that is used instead of the system hostname when registering with the Beszel hub (v0.13.0+). Only applicable when using `agent_token` and `agent_hub_url` variables.

```yaml
agent_airgap: false
```

> [!WARNING]
> When using air-gapped deployment mode, the user assumes all risks and burdens associated with obtaining, verifying, and maintaining the correct Beszel binary agent for their target systems. This includes ensuring architecture compatibility, binary integrity, and version management.

Enable air-gapped deployment mode. When set to `true`, the Beszel binary agent will be copied from the Ansible Controller to the target host instead of being downloaded from GitHub. The `beszel-agent` binary must be placed in a `files/` directory in your playbook project on the Ansible Controller. This mode is useful for disconnected or restricted network environments where direct internet access is not available.

```yaml
agent_user_groups: []
# Example to restore old docker-group behaviour (not recommended):
agent_user_groups:
  - docker
```

> [!WARNING]
> Adding the agent user to the `docker` group grants effective root access on the host and defeats the systemd sandboxing configured by this role. Use `agent_docker_host` with a socket proxy instead. See [issue #28](https://github.com/ansible-collections/community.beszel/issues/28) for context.

Additional OS groups to add the Beszel binary agent user to as supplementary groups. The user's primary group is set by `agent_user_group`. Defaults to an empty list (no supplementary groups). If you previously relied on automatic `docker` group membership (which was removed in favour of this variable), you can restore that behaviour by setting `agent_user_groups: [docker]`, but it is strongly discouraged.

```yaml
agent_docker_host: ""
# Example (socket proxy):
agent_docker_host: "tcp://localhost:2375"
```

Docker host URL for the Beszel binary agent to use for container statistics. When set, a `DOCKER_HOST` environment variable is added to the systemd unit file. The recommended approach for Docker socket access is to run a socket proxy (e.g. [tecnativa/docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy)) and point `agent_docker_host` at it, rather than adding the agent user to the `docker` group. See [issue #28](https://github.com/ansible-collections/community.beszel/issues/28) for details.

```yaml
agent_systemd_journal_access: true
```

Enable systemd journal access for service logs. When set to `true`, the agent service will have `SupplementaryGroups=systemd-journal` allowing it to read service logs from the systemd journal. Requires systemd 243+. Set to `false` to disable.

## Dependencies

This role depends on precompiled binaries published on GitHub at [henrygd/beszel](https://github.com/henrygd/beszel/releases).

## Example Playbook

### Using System-Specific Registration (`agent_public_key`)

```yaml
- name: Install and configure a Beszel binary agent with public key.
  hosts: all
  roles:
    - role: community.beszel.agent
      vars:
        agent_public_key: "<Public key for Beszel hub>"
```

When using System-Specific Registration the user must either: Manually register the system with Beszel hub or use the [community.beszel.system](../../plugins/modules/system.py) module to register the system with Beszel hub. For an example of the latter, see the [`agent_default`](../../extensions/molecule/agent_default/converge.yml) molecule scenario.

### Using Universal Token Authentication (`agent_token`)

```yaml
- name: Install and configure a Beszel binary agent with universal token.
  hosts: all
  roles:
    - role: community.beszel.agent
      vars:
        agent_public_key: "<Public key for Beszel hub>"
        agent_token: "633f71ba-e38b-4fdl-a454-3a214900b0u5"
        agent_hub_url: https://beszel.example.tld
```

When using Universal Token Authentication the system is automatically registered with Beszel hub. Manual registration or use of the [community.beszel.system](../../plugins/modules/system.py) module is **not** required. By default the system is registered with Beszel hub using the hostname but this can be customized in Beszel hub (v0.13.0+) using the `agent_name` variable.

For an example of using the Beszel hub Pocketbase REST API to enable and retrieve the `agent_token` see the [`agent_token`](../../extensions/molecule/agent_token/create.yml) molecule scenario.

### Using Air-Gapped Deployment (`agent_airgap`)

```yaml
- name: Install and configure a Beszel binary agent in air-gapped mode.
  hosts: all
  roles:
    - role: community.beszel.agent
      vars:
        agent_public_key: "<Public key for Beszel hub>"
        agent_airgap: true
```

When using air-gapped deployment mode, place the `beszel-agent` binary in a `files/` directory in your playbook project on the Ansible Controller. The binary will be copied to the target host instead of being downloaded from GitHub. This mode is suitable for disconnected or restricted network environments.

## Original Contributors from [dbrennand/ansible-role-beszel](https://github.com/dbrennand/ansible-role-beszel)

[Daniel Brennand](https://github.com/dbrennand)

[Matthias Stegmann](https://github.com/stegmatze)

[Matthew Andersen](https://github.com/crzykidd)
