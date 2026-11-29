# Copilot instructions

Follow [AGENTS.md](../AGENTS.md) for the architecture, conventions and secrets. File layout is in [PROJECT_STRUCTURE.md](../PROJECT_STRUCTURE.md).

- Keep `PROJECT_STRUCTURE.md` in sync when adding or removing files.
- Infrastructure code lives in `infrastructure/terraform` (AWS, S3 backend) and `infrastructure/ansible` (k3s, ArgoCD). CI is in `.github/workflows` with the `.yaml` extension.
- Do not hardcode secrets, IPs or key pair names; use GitHub Actions secrets and Terraform outputs.
- Never commit Terraform state, `.terraform/`, `*.tfvars` or `*.pem` files.
- Run `terraform fmt` and `ansible-playbook --syntax-check` before finishing infrastructure changes.
