=====================================================
Ansible community collection for Beszel Release Notes
=====================================================

.. contents:: Topics

v3.0.0
======

Minor Changes
-------------

- Update the Beszel hub container image used by Molecule scenarios from ``0.19.0`` to ``0.21.2``.
- community.beszel.agent - Add ``agent_user_name`` and ``agent_user_uid`` as the preferred variables for configuring the agent account.
- hub role - implement argument_spec for input validation.

Breaking Changes / Porting Guide
--------------------------------

- Drop support for Ansible Core 2.19, which reached end of life in November 2026. Ansible Core 2.20 or later is now required.

Deprecated Features
-------------------

- community.beszel.agent - Deprecate ``agent_user`` and ``agent_uid`` in favor of ``agent_user_name`` and ``agent_user_uid``. The old variables remain supported for backward compatibility.

Security Fixes
--------------

- community.beszel.agent - Install the ``beszel-agent`` binary owned by ``agent_user_name`` (with group ``agent_user_group``), like the official install script, instead of keeping the release tarball's owner (uid 1001). On hosts where uid 1001 belongs to another account, that account could replace the binary. The agent user is now created before the binary is installed.

Bugfixes
--------

- Ensure the Beszel agent user has an explicit primary system group, configurable with the new ``agent_user_group`` variable. It defaults to ``agent_user``; ``agent_user_groups`` continues to configure supplementary group memberships. The installed binary uses the configured group as well.
- community.beszel.agent - Create ``agent_install_dir`` if it does not exist, instead of failing to extract the Beszel binary agent into a missing directory.
- community.beszel.agent - Install a udev rule (``/etc/udev/rules.d/99-smartctl-disk-group.rules``) giving the ``disk`` group access to NVMe and SATA/SCSI disks when ``agent_smart_disks`` is set, so S.M.A.R.T monitoring works for NVMe controllers such as ``/dev/nvme0``, which Ubuntu creates as ``root:root 0600``. The rule can be turned off with the new ``agent_smart_udev_rule`` variable and is removed when ``agent_state`` is ``absent``.
- community.beszel.agent - Only extract the ``beszel-agent`` binary from the release tarball, instead of also installing its ``LICENSE``, ``readme.md`` and ``beszel-agent-launcher.sh`` files into ``agent_install_dir``. Files left behind by earlier versions are not removed automatically.
- community.beszel.hub - Restart the Beszel hub when its systemd service unit changes, so changes to variables such as ``hub_app_url``, ``hub_check_updates`` or ``hub_disable_ssh`` take effect without a manual restart.

v2.1.0
======

Release Summary
---------------

Release 2.1.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- Added `agent_additional_devices` variable. Devices and access modes to grant to the Beszel binary agent's systemd service.
- Added `agent_systemd_journal_access` variable (default: `true`) to enable systemd journal log access for the Beszel agent. This adds `SupplementaryGroups=systemd-journal` to the systemd service unit.
- community.beszel.agent - Add ``agent_disable_ssh`` variable to disable the Beszel binary agent SSH server (``DISABLE_SSH``). When enabled, ``agent_hub_url`` and ``agent_token`` must both be provided
- community.beszel.agent - Add ``agent_icmp`` variable to grant the Beszel binary agent the ``CAP_NET_RAW`` capability for ICMP network monitors.
- community.beszel.agent - Add ``agent_package_updates_interval`` variable to configure the Beszel binary agent package update check interval (``PACKAGE_UPDATES_INTERVAL``).
- community.beszel.agent - Add ``agent_sensors`` variable to configure which temperature sensors are monitored by the Beszel binary agent (``SENSORS``).
- community.beszel.hub - Add ``hub_app_url`` variable to set the public URL of the Beszel hub (``APP_URL``)
- community.beszel.hub - Add ``hub_check_updates`` variable to enable the update available notification in the Beszel hub web UI (``CHECK_UPDATES``)
- community.beszel.hub - Add ``hub_disable_ssh`` variable to disable the Beszel hub SSH fallback (``DISABLE_SSH``)
- community.beszel.hub - Add ``hub_share_all_systems`` variable to share all systems with all users of the Beszel hub (``SHARE_ALL_SYSTEMS``)
- community.beszel.hub - Add ``hub_sync_system_names`` variable to sync system names with agent hostnames (``SYNC_SYSTEM_NAMES``)

Bugfixes
--------

- community.beszel.agent - Set ``CapabilityBoundingSet`` whenever ambient capabilities are configured, not only when S.M.A.R.T disks are monitored.

v2.0.0
======

Release Summary
---------------

Release 2.0.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- Add unit test coverage reporting to the tox-ansible test matrix.
- Adopt the ansible-lint production profile and Ruff formatting checks.
- Consolidate GitHub Actions into a generated tox-ansible test matrix with a separate ansible-lint job.
- Refine collection build exclusions to omit development, test, cache, and local environment files from release artifacts.
- Replace antsibull-nox with tox-ansible to run sanity, unit, and integration tests across the supported Python and ansible-core versions.
- Run Molecule integration scenarios through the pytest-ansible Molecule fixture.
- Simplify development and test dependency management and remove obsolete test configuration and workarounds.
- community.beszel.agent - Add argument spec for role input validation.

Breaking Changes / Porting Guide
--------------------------------

- Drop support for ansible-core 2.17 and 2.18. The minimum supported version is now ansible-core 2.19.

v1.0.0
======

Release Summary
---------------

Release 1.0.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- community.beszel.agent - Add GPU and S.M.A.R.T disk monitoring support with agent_gpus and agent_smart_disks variables.
- community.beszel.hub - Add hub_bind_address to customize the bind address to listen on.
- community.beszel.hub - Add hub_uid and hub_user_groups variables

Breaking Changes / Porting Guide
--------------------------------

- community.beszel.agent - Replace auto docker-group detection with configurable agent_user_groups and agent_docker_host variables

Bugfixes
--------

- Remove append flag from user creation tasks in agent and hub roles

v0.7.1
======

Release Summary
---------------

Release 0.7.1 of the Ansible community collection for Beszel.

Bugfixes
--------

- community.beszel.agent - Skip tarball extraction tasks when running in Ansible check mode to prevent failures on fresh systems where the tarball has not been downloaded yet.
- community.beszel.hub - Skip tarball extraction tasks when running in Ansible check mode to prevent failures on fresh systems where the tarball has not been downloaded yet.

v0.7.0
======

Release Summary
---------------

Release 0.7.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- community.beszel.agent - Add 'agent_uid' role variable to specify the UID for the agent user.
- community.beszel.universal_token - Add persistence parameter to control token permanence with choices ephemeral (default) or permanent.

v0.6.2
======

Release Summary
---------------

Release 0.6.2 of the Ansible community collection for Beszel.

Minor Changes
-------------

- community.beszel.agent - Create beszel user as a system user without home directory.
- community.beszel.hub - Create beszel user as a system user without home directory.

v0.6.1
======

Release Summary
---------------

Release 0.6.1 of the Ansible community collection for Beszel.

Minor Changes
-------------

- community.beszel.agent - Ensure the beszel-agent systemd service is restarted to apply changes correctly.

v0.6.0
======

Release Summary
---------------

Release 0.6.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- Add GitHub Actions workflow for running antsibull-nox.
- Add antsibull-nox to the project.
- Fix linting issues with all modules.

New Modules
-----------

- community.beszel.universal_token - Enable or disable the universal token for the Beszel hub.

v0.5.0
======

Release Summary
---------------

Release 0.5.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- Add AGENTS.md to instruct AI agents how to perform development tasks within this project.
- community.beszel.agent - Add support for air-gapped deployment mode via the 'agent_airgap' variable. When enabled, the Beszel binary agent is copied from the Ansible Controller instead of being downloaded from GitHub, enabling deployment in disconnected or restricted network environments.
- community.beszel.agent - Add support for arm64 architecture.
- community.beszel.agent - Enhanced README documentation with additional information about authentication variables and their requirements.
- community.beszel.agent - Enhanced authentication validation logic to ensure 'agent_public_key' is always required, and 'agent_hub_url' must be provided when using 'agent_token' authentication.
- community.beszel.agent - Improve documentation of example playbooks.

v0.4.0
======

Release Summary
---------------

Release 0.4.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- community.beszel.agent - Add 'agent_name' role variable. Name of the host in the Beszel hub that is used instead of the system hostname when registering with the Beszel hub (v0.13.0+).

v0.3.0
======

Release Summary
---------------

Release 0.3.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- community.beszel.agent - Add 'agent_token' role variable. Universal token used by the Beszel binary agent to automatically register with Beszel hub.
- community.beszel.agent - Force flushing of handlers to resolve issue 6.

New Modules
-----------

- community.beszel.system - Manage Beszel systems.
- community.beszel.system_info - Get information about Beszel systems.

v0.2.0
======

Release Summary
---------------

Release 0.2.0 of the Ansible community collection for Beszel.

Minor Changes
-------------

- community.beszel.agent - Add 'agent_hub_url' role variable. URL of the Beszel hub for the Beszel binary agent to connect to.

v0.1.0
======

Release Summary
---------------

Release 0.1.0 of the Ansible community collection for Beszel.
