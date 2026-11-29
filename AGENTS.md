# AGENTS.md

Reminder app delivered on a single AWS EC2 instance running k3s and ArgoCD. See [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) for the file tree.

## Flow
1. `terraformpipeline.yaml` (workflow name `Terraform`) runs on every push: fmt, init, validate, plan, apply. Provisions an Ubuntu 24.04 EC2 instance and security group in `ap-south-1`.
2. `ansiblepipeline.yaml` (workflow name `Ansible`) runs when `Terraform` succeeds, or manually. It reads `public_ip` from Terraform state, exports it as `K3S_HOST`, then runs `k3s.yaml` and `argocd.yaml`.
3. `pipeline.yaml` (app build/deploy) and the `application/` files are not implemented yet.

## Conventions
- Workflow files use the `.yaml` extension.
- Terraform state is remote: S3 backend declared empty in `main.tf` and configured with `-backend-config` flags in CI. Requires Terraform >= 1.10 (`use_lockfile`).
- Never commit `*.tfstate*`, `.terraform/`, `*.tfvars`, `*.pem` (see `.gitignore`).
- Ansible hosts come from the `K3S_HOST` env var via `inventory.ini`; do not hardcode IPs.
- The SSH key is written to `~/.ssh/reminderapp.pem` by the Ansible workflow and must match `ansible_ssh_private_key_file` in `inventory.ini`.
- Playbooks must stay idempotent. Use `no_log: true` for tasks touching the ArgoCD admin secret (Actions logs may be public).

## GitHub Actions secrets
`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `TF_STATE_BUCKET`, `TF_KEY_NAME`, `SSH_PRIVATE_KEY` (full `.pem` contents for the key pair in `TF_KEY_NAME`).

## Known limits
- SSH (port 22) is open to `0.0.0.0/0` by default (`allowed_ssh_cidrs`). Only ports 22, 80, 443 are open, so ArgoCD is reached through an SSH tunnel and `kubectl port-forward`.
- Apply runs on every push to any branch.
