# AGENTS.md

Reminder app delivered on a single AWS EC2 instance running k3s and ArgoCD. See [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) for the file tree.

## Flow
`pipeline.yaml` (workflow name `Pipeline`) is the single entry point. It runs on every push and manually, and chains reusable workflows with `needs:`.
1. `terraformpipeline.yaml` (`workflow_call` + `workflow_dispatch`): fmt, init, validate, plan, apply. Provisions an Ubuntu 24.04 EC2 instance and security group in `ap-south-1` and returns `public_ip` as a workflow output.
2. `ansiblepipeline.yaml` (`workflow_call` + `workflow_dispatch`): receives `public_ip` from the Terraform job, exports it as `K3S_HOST`, then runs `k3s.yaml` and `argocd.yaml` (which installs ArgoCD, then applies `argo/application.yaml` from `basantashrestha/reminder-deploy` so ArgoCD tracks the deploy repo). When run manually with an empty `public_ip` input it reads the IP from Terraform state instead.
3. `build_and_push.yaml` (workflow name `Build and Push`, `workflow_call` + `workflow_dispatch`) runs after `ansible` (`needs: ansible`) in `pipeline.yaml`, whose job grants `packages: write`. It builds `application/Dockerfile` (nginx serving `application/app/index.html`) and pushes `ghcr.io/<owner>/reminder` tagged `latest` and the short commit SHA using `GITHUB_TOKEN`. `build_push_helmupdate.yaml` is a disabled variant that also updates the `reminder-deploy` repo.
4. `build_push_helmupdate.yaml` (workflow name `Build, Push and Update Deploy Repo`) is currently disabled (no push trigger, job has `if: false`). When enabled it is standalone, not chained from `pipeline.yaml`, and runs on push to `main` touching `application/**` and manually. It builds `application/Dockerfile` (nginx serving `application/app/index.html`), pushes `ghcr.io/<owner>/reminder` tagged `latest` and the short commit SHA, then rewrites the `image:` line in `deployment.yaml` of `basantashrestha/reminder-deploy` (branch `main`) and pushes, so ArgoCD syncs the new tag. The deploy repo holds `deployment.yaml`, `service.yaml` and `argo/applicaton.yaml`.

Do not add `push` triggers to the reusable workflows, or stages will run twice.

## Conventions
- Workflow files use the `.yaml` extension.
- Terraform state is remote: S3 backend declared empty in `main.tf` and configured with `-backend-config` flags in CI. Requires Terraform >= 1.10 (`use_lockfile`).
- Never commit `*.tfstate*`, `.terraform/`, `*.tfvars`, `*.pem` (see `.gitignore`).
- Ansible hosts come from the `K3S_HOST` env var via `inventory.ini`; do not hardcode IPs.
- The SSH key is written to `~/.ssh/reminderapp.pem` by the Ansible workflow and must match `ansible_ssh_private_key_file` in `inventory.ini`.
- Playbooks must stay idempotent. Use `no_log: true` for tasks touching the ArgoCD admin secret (Actions logs may be public).

## GitHub Actions secrets
`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `TF_STATE_BUCKET`, `TF_KEY_NAME`, `SSH_PRIVATE_KEY` (full `.pem` contents for the key pair in `TF_KEY_NAME`), `DEPLOY_REPO_TOKEN` (PAT with contents write on `basantashrestha/reminder-deploy`). GHCR login uses the optional `GHCR_TOKEN` (classic PAT with `write:packages`, needed when the existing GHCR package does not grant this repo write access) and falls back to the built-in `GITHUB_TOKEN`.

## Known limits
- SSH (port 22) is open to `0.0.0.0/0` by default (`allowed_ssh_cidrs`). Only ports 22, 80, 443, 8080 are open, so ArgoCD is reached through an SSH tunnel and `kubectl port-forward`.
- Apply runs on every push to any branch.
- The GHCR package must be public (or the cluster needs an imagePullSecret) for k3s to pull the image.
