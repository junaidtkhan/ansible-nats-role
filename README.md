## NATS Server Ansible Role

Provision and manage a NATS server (optionally with JetStream, TLS, and clustering) in a Docker container on Linux hosts. The role installs Docker (when needed), renders `nats.conf`, opens firewall ports (optional), starts the container, and verifies health via the monitoring endpoint.

### Supported platforms

- Debian: bullseye, bookworm
- Ubuntu: jammy
- Enterprise Linux: 8, 9 (Rocky/Alma/RHEL)

### Requirements

- Ansible ≥ 2.12 recommended (minimum per meta: 2.1)
- SSH with privilege escalation (become)
- Target hosts need internet access to install Docker and pull images
- Ansible collections:
  - `community.docker` (Docker modules)
  - `community.general` (UFW on Debian-family)
  - Optional: `ansible.posix` (firewalld on EL if needed)

Install collections (once):

```bash
ansible-galaxy collection install community.docker community.general ansible.posix
```

### What this role provides

- NATS in Docker with persistent data and logs
- Optional JetStream, TLS, simple auth
- Optional clustering across hosts
- Optional firewall management (UFW on Debian-family, firewalld on EL)
- Healthcheck of `http://localhost:8222/varz`

### Quick start

Inventory example (`inventory.ini`):

```ini
[nats_servers]
node1 ansible_host=10.0.0.11
node2 ansible_host=10.0.0.12

[nats_servers:vars]
ansible_user=ubuntu
```

Playbook (`setup-nats.yml`):

```yaml
- hosts: nats_servers
  become: true
  roles:
    - nats_servers
```

Run:

```bash
ansible-playbook -i inventory.ini setup-nats.yml
```

Verify:

```bash
curl http://<host>:8222/varz
```

### Role variables (defaults in `defaults/main.yml`)

- General:
  - `nats_server_name`: dynamic based on inventory index
  - `nats_timezone`: "UTC"
- Ports:
  - `nats_port_client`: 4222
  - `nats_port_cluster`: 6222
  - `nats_port_monitoring`: 8222
- Container:
  - `nats_image_name`: "nats:2.11.8-linux"
  - `nats_container_name`: "nats"
  - `nats_restart_policy`: "always"
  - `nats_network_mode`: "bridge"
- Paths:
  - `nats_conf_path`: /etc/nats
  - `nats_data_path`: /var/lib/nats
  - `nats_log_path`: /var/log/nats
  - `nats_tls_dir`: /etc/nats/tls
- Authentication:
  - `nats_auth_enable`: false
  - `nats_username`: "natsuser"
  - `nats_password`: "natspass"
- JetStream:
  - `nats_jetstream_enable`: true
  - `nats_store_dir`: `{{ nats_data_path }}`
  - `nats_store_total_memory`: "1Gb"
  - `nats_store_file_size`: "2Gb"
- TLS:
  - `nats_tls_enable`: false
  - `nats_tls_cert_file`: `{{ nats_tls_dir }}/server-cert.pem`
  - `nats_tls_key_file`: `{{ nats_tls_dir }}/server-key.pem`
  - `nats_tls_ca_file`: `{{ nats_tls_dir }}/ca.pem`
- Clustering:
  - `nats_cluster_enable`: true
  - `nats_cluster_name`: "nats-cluster"
  - `nats_cluster_routes`: auto-built from `nats_servers` group IPs (override as needed)
- Firewall:
  - `nats_manage_firewall`: true
  - `nats_allowed_subnet`: "0.0.0.0/0"
- Logging:
  - `nats_log_file`: `{{ nats_log_path }}/nats.log`
  - `nats_debug`: false
  - `nats_trace`: false
- NATS CLI:
  - `nats_cli_install`: true
  - `nats_cli_version`: "0.1.4"
  - `nats_cli_install_path`: "/usr/local/bin/nats"

### Common configurations

- Enable authentication:

```yaml
nats_auth_enable: true
nats_username: "myuser"
nats_password: "supersecret"
```

- Enable TLS (copy files to host `nats_tls_dir`):

```yaml
nats_tls_enable: true
nats_tls_cert_file: "/etc/nats/tls/server-cert.pem"
nats_tls_key_file: "/etc/nats/tls/server-key.pem"
nats_tls_ca_file:  "/etc/nats/tls/ca.pem"
```

- Form a cluster (routes can be IPs/hostnames of peers):

```yaml
nats_cluster_enable: true
nats_cluster_name: "prod-cluster"
nats_cluster_routes:
  - "nats://10.0.0.2:6222"
  - "nats://10.0.0.3:6222"
```

### Operational notes

- Re-running the role is safe and idempotent. The container task uses strict comparisons to avoid unnecessary restarts.
- If you manage firewall elsewhere, set `nats_manage_firewall: false`.
- Data persists under `nats_data_path`. Ensure adequate storage and backups if using JetStream.
- Logs are written to `nats_log_file` on the host.

### Testing (optional)

This repository includes a Molecule scenario under `molecule/default`. It targets Docker and may reference an internal base image. Replace the image in `molecule/default/molecule.yml` with a public systemd-enabled image if you want to run locally.

### License

Innosoft.sa
