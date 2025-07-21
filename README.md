# Infrastructure as Code — Cisco

## Structure

- `site.yml`: main entry point
- `roles/`: modular configs (hostname, banner, etc.)
- `vault/`: vault pass files (not committed!)
- `group_vars/`, `host_vars/`: host-specific config (encrypted, not committed) 

## Run
```bash
ansible-playbook site.yml -i inventory.yml --vault-id group@vault/group-vault-pass.txt