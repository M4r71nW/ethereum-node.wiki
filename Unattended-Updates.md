Updates can be triggered manually by the user via the Launcher or automatically via a cron job installed by Ansible roles.

Both methods call `./controls/unattended-update.sh` which is installed on the Stereum installation path in the subdirectory `ansible`. The script calls 3 ansible playbook/roles in consecutive order:

### Role: `update-stereum`
This role updates the Ansible roles to the latest version by using the latest commit hash of the update metadata.

### Playbook: `finishUpdate.yaml`
To apply changes to any configuration this playbook includes other roles and tasks to ensure compatibility with the new version.

Changes may include:
- OS configuration
- Adapt service configurations to breaking changes (e. g. service adds a new necessary argument or removes/renames an old one)

### Role: `update-services`
Last but not least all service versions are bumped up using the update metadata, if any new version is available the service will restart to apply the version update.

If there is no version change for a service there is no change to the service or the container.

### Update source
All of the roles mentioned above rely on https://stereum.net/downloads/updates.json to receive the latest update metadata. The data pulled off this centralized data endpoint include:
- Service versions (e. g. consensus/execution clients, Grafana, ...)
- Commit hashes of github versions (used for pulling roles updates)