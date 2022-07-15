User sets up the node via a desktop (Linux, MacOS, Windows) and receives optionally alerts on a smartphone (iOS, Android).

![image](https://user-images.githubusercontent.com/54934211/178484451-ea7835cc-823a-4e72-a0a2-e6373bb3a9ea.png)

## Launcher
Source of `Launcher` is maintained in `./launcher` directory: https://github.com/stereum-dev/ethereum-node/tree/main/launcher

### Scope
The Launcher connects via SSH to a remote host, see how it works here: [SSH](https://github.com/stereum-dev/ethereum-node/wiki/SSH)

Furthermore it runs commands only users would run, e. g.:
- Setup of a node: Write service configuration files according to user input
- Open SSH ports: Make Grafana, etc. easily accessible to the user

## Stereum Ansible Roles
Source of ansible roles is maintained in `./controls` directory: https://github.com/stereum-dev/ethereum-node/tree/main/controls

### Scope
The roles are responsible for all complex tasks that need to be automised in order for the server to run without any input/correction of a human.

This includes (incomplete list):
- [Unattended updates](https://github.com/stereum-dev/ethereum-node/wiki/Unattended-Updates) of Stereum itself as well as the services: execution & consensus clients, Grafana, ...
- Provisioning data for services: Grafana dashboards, Prysm SSZ file for Prater testnet, ...
- OS security: Updates, firewall settings, ...

Launcher also uses ansible roles for complex tasks.

## Services (Docker container)
Stereum uses [Docker](https://www.docker.com/) for managing the different services needed in order to run an Ethereum full node and more. Each of these services managed by Stereum got a configuration file in `/etc/stereum/services/` with all parameters needed to run this specific. This enables Stereum to stop and start services for [unattended updates](https://github.com/stereum-dev/ethereum-node/wiki/Unattended-Updates) & maintenance without the help of Launcher.

### Service configuration
Configurations of services are stored in [yaml format](https://en.wikipedia.org/wiki/YAML) as files in `/etc/stereum/services` Different services require different configuration methods and the configuration format supports passing configuration via:
- Environment variables
- Command arguments
- Shell scripts

Configuration files usually get built by Stereum Launcher, but also Ansible roles modify them in case of updates.

### Ports
Some docker containers use p2p technology to connect to networks or protocols. In order to give the service the best environment possible to work as expected sometimes ports need to be bound to the host for optimal connectivity. This happens fully automatically until Launcher supports customization of these rules for each service individually.

### Volumes
Services need to persist data in order to preserve the state of their workings. There is also a need to share secrets across services, e. g. JWT for bi-directional communication between execution & consensus client, read more on this ["The Merge: bi-directional communication for el & cl"](https://github.com/stereum-dev/ethereum-node/issues/488).