# dcm-quay

Config-as-code reference implementation for deploying Red Hat Quay as a Podman Quadlet
service stack. Layer 2 of the composable service contract — consumes
[elise.quadlet](https://github.com/heatmiser/elise.quadlet) for generic Quadlet
lifecycle management.

## Stack

Six containers on a shared bridge network:

| Container | Role | Start tier |
|-----------|------|------------|
| dcm-quay-postgres | Quay database | 1 |
| dcm-quay-redis | Build logs / event cache | 1 |
| dcm-quay-app | Quay registry (pod member) | 2 |
| dcm-quay-clair-postgres | Clair database | 3 |
| dcm-quay-clair | Vulnerability scanner | 4 |
| dcm-quay-mirror | Repository mirror worker (pod member) | 4 |

## Usage

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook playbooks/site.yml -i inventory -e @vault.yml
```

## Required vault variables

| Variable | Description |
|----------|-------------|
| `dcm_quay_pg_password` | Shared PostgreSQL password |
| `dcm_quay_database_secret_key` | Quay `DATABASE_SECRET_KEY` |
| `dcm_quay_session_secret_key` | Quay `SECRET_KEY` |
| `dcm_quay_security_scanner_psk` | Clair/Quay PSK |
| `elise_quadlet_registry_username` | registry.redhat.io pull auth |
| `elise_quadlet_registry_password` | registry.redhat.io pull auth |

## Embedded (disconnected) mode

Set `elise_quadlet_service_mode: embedded` and ensure all images listed in `images.txt`
are pre-staged via `embed_image.sh` in the dcm-bootstrap build pipeline.
