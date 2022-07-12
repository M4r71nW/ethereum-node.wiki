# SSH commands
Stereum Launcher connects via SSH to the host to run commands, using either:
* password authentication
* rsa/ed25519 key authentication

## Privilege escalation
Most of the commands run by Stereum Launcher are wrapped to escalate priviliges, following this schema:
```
sudo -u 'root' -i <<'=====EOF'
cat /etc/stereum/ethereum2.yaml
=====EOF
```

# SSH tunnels
Stereum Launcher opens up ssh tunnels dynamically to allow the user to access the following services on the managed host:
* Grafana
* Prometheus
* APIs of execution/consensus client(s) (tba - [#386](https://github.com/stereum-dev/ethereum-node/issues/386))

