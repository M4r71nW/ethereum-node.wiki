Source of ansible roles is maintained in `./controls` directory: https://github.com/stereum-dev/ethereum-node/tree/main/controls

### Scope
The roles are responsible for all complex tasks that need to be automised in order for the server to run without any input/correction of a human.

This includes (incomplete list):
- [Unattended updates](https://github.com/stereum-dev/ethereum-node/wiki/Unattended-Updates) of Stereum itself as well as the services: execution & consensus clients, Grafana, ...
- Provisioning data for services: Grafana dashboards, Prysm SSZ file for Prater testnet, ...
- OS security: Updates, firewall settings, ...

Launcher also uses ansible roles for complex tasks.

### Role Details
#### `configure-firewall`
Installs necessary OS packages for the firewall (ufw) and fail2ban. Also sets firewall to `incoming: deny` except `sshd` ports.
<br> ufw firewall settings are made automatic based on your current node arrangements. look it up using this command on your remote-host: `sudo ufw status`

#### `configure-updates` (not used right now)
Adds script for [unattended updates](https://github.com/stereum-dev/ethereum-node/wiki/Unattended-Updates) to root's crontab.

#### `fastsync`
Deprecated soon, replaced by [SyncLink](https://synclink.io)

#### `manage-service`
Start/stop/restart service as well as provision necessary data for the service according to Stereum configuration. It also writes the configuration to the service's Stereum yaml. Special configuration for:
- Prater testnet SSZ for Prysm beacon client
- Prometheus' configuration of targets
- Grafana configuration as well as dashboards for each service managed by Stereum

#### `setup`
Prepares the OS to support a Stereum Ethereum Node.
- OS updates
- Docker installation
- Minimal Stereum configuration
- `timesyncd` installation
- ansible installation
- [setup ufw firewall](#configure-firewall)
- `zip` for CentOS (deprecated when role `fastsync` is removed)

#### `ssv-key-generator`
Generates a keypair for [Blox SSV](https://ssv.network/) and writes the keypair to the Blox SSV service's configuration file.

#### `update-services`
Updates either a specific service managed by Stereum or updates all services managed by Stereum that are not running the latest version according to the [update metadata](https://github.com/stereum-dev/ethereum-node/wiki/Unattended-Updates#update-source).

#### `update-stereum`
Updates Stereum Ansible Roles to latest commit according to the [update metadata](https://github.com/stereum-dev/ethereum-node/wiki/Unattended-Updates#update-source).

#### `validator-delete-api`
Deletes multiple specified validator account keys on the specified validator service.

#### `validator-fee-recipient-api`
Sets a fee recipient for a specified validator account key on the specified validator service.

#### `validator-import-api`
Imports multiple specified validator account keys on specified validator service.

#### `validator-list-api`
Lists all validator account keys of a specified validator service.