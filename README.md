# ansible-role-trusttunnel

Installs and configures [TrustTunnel](https://github.com/TrustTunnel/TrustTunnel) VPN endpoint — a modern, obfuscated VPN protocol that disguises traffic as regular HTTPS.

TrustTunnel terminates TLS itself and listens directly on port 443 (TCP + UDP for QUIC/HTTP3). No reverse proxy is needed.

## Requirements

- Debian 11+ or Ubuntu 20.04+
- Port 443 (TCP + UDP) open from the internet
- Port 80 (TCP) open from the internet — required for Let's Encrypt HTTP-01 challenge when `trusttunnel_cert_type: certbot`
- A public domain name pointing to the server (required when `trusttunnel_cert_type: certbot`)

## Role Variables

### Core

| Variable | Default | Description |
|----------|---------|-------------|
| `trusttunnel_version` | `v1.0.7` | Version to install |
| `trusttunnel_install_dir` | `/opt/trusttunnel` | Installation directory |
| `trusttunnel_listen_address` | `0.0.0.0:443` | Endpoint listen address |

### TLS Certificate

| Variable | Default | Description |
|----------|---------|-------------|
| `trusttunnel_cert_type` | `certbot` | Certificate source: `certbot` or `existing` |
| `trusttunnel_domain` | `""` | Domain name (required for `certbot`) |
| `trusttunnel_certbot_email` | `""` | Email for Let's Encrypt notifications |
| `trusttunnel_cert_chain_path` | `""` | Path to certificate chain (required for `existing`) |
| `trusttunnel_key_path` | `""` | Path to private key (required for `existing`) |

### Users

| Variable | Default | Description |
|----------|---------|-------------|
| `trusttunnel_users` | `[]` | List of VPN users `[{username, password}]` |

Adding or removing users requires a service restart (~1-2 seconds downtime). Use `ansible-vault` to protect passwords.

### Client Config Export

| Variable | Default | Description |
|----------|---------|-------------|
| `trusttunnel_export_configs` | `true` | Generate client deep-link configs after install/update |
| `trusttunnel_client_address` | `""` | Address clients connect to: `ip`, `ip:port`, `domain`, `domain:port` |

Client configs are saved to `{{ trusttunnel_install_dir }}/client_configs/<username>.txt` as `tt://` deep-links usable in the TrustTunnel mobile/CLI clients.

### Network

| Variable | Default | Description |
|----------|---------|-------------|
| `trusttunnel_ipv6_available` | `true` | Allow IPv6 routing |
| `trusttunnel_allow_private_network` | `false` | Allow connections to endpoint's private network |

### Metrics

| Variable | Default | Description |
|----------|---------|-------------|
| `trusttunnel_metrics_enabled` | `false` | Enable Prometheus metrics endpoint |
| `trusttunnel_metrics_address` | `127.0.0.1:1987` | Metrics listen address |

When enabled: `http://127.0.0.1:1987/metrics` and `http://127.0.0.1:1987/health-check`

### Service

| Variable | Default | Description |
|----------|---------|-------------|
| `trusttunnel_service_name` | `trusttunnel` | systemd service name |
| `trusttunnel_service_enabled` | `true` | Enable service on boot |
| `trusttunnel_service_state` | `started` | Service state |

## Firewall

This role does not configure firewall rules. Add the following to your `ansible-role-firewall` variables:

```yaml
firewall_ports_tcp:
  - 443   # TrustTunnel (HTTP/1.1, HTTP/2)

firewall_ports_udp:
  - 443   # TrustTunnel QUIC (HTTP/3)
```

Port 80 must also be reachable during initial Let's Encrypt certificate issuance and renewals.

## Example Playbook

```yaml
- hosts: vpn
  roles:
    - role: trusttunnel
      vars:
        trusttunnel_version: "v1.0.7"
        trusttunnel_domain: "vpn.example.com"
        trusttunnel_certbot_email: "admin@example.com"
        trusttunnel_client_address: "vpn.example.com"
        trusttunnel_users:
          - username: "alice"
            password: "{{ vault_alice_password }}"
          - username: "bob"
            password: "{{ vault_bob_password }}"
```

## Update

To update TrustTunnel, bump `trusttunnel_version` and re-run the playbook. The role will:

1. Detect the version mismatch
2. Stop the service
3. Download and extract the new binaries
4. Restart the service

Configuration files and client configs are preserved across updates.

## Certificate Renewal

When `trusttunnel_cert_type: certbot`, the role configures a certbot deploy hook that automatically restarts TrustTunnel after each successful renewal. Certbot installs a systemd timer for automatic renewal checks.

To verify renewal works:

```bash
sudo certbot renew --dry-run
```

## Runtime Operations

```bash
# View logs
sudo journalctl -u trusttunnel -f

# Reload TLS certificates without restart (after manual cert update)
sudo systemctl reload trusttunnel

# View client config for a user
sudo cat /opt/trusttunnel/client_configs/alice.txt
```

## Files

| Path | Description |
|------|-------------|
| `/opt/trusttunnel/vpn.toml` | Main endpoint configuration |
| `/opt/trusttunnel/hosts.toml` | TLS hosts configuration |
| `/opt/trusttunnel/credentials.toml` | Client credentials (mode 0600) |
| `/opt/trusttunnel/client_configs/` | Exported client deep-links (mode 0600) |
| `/etc/systemd/system/trusttunnel.service` | systemd service unit |
