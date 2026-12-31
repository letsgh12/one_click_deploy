# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

One-command provisioning of a data-analytics course environment on GCP: a kubeadm Kubernetes cluster (1 master, 2 workers) running Airflow, JupyterHub and a monitoring stack for 16 analysts (`analityk01`–`analityk16`). Comments, log messages and README are in Polish.

Spark was removed from the project. `stress_test.py`, the `spark_master_ui` output, some firewall ports and the default `course_name` (`airflow-spark-course`) are leftovers.

## Rules

### Infrastructure changes go through GitHub Actions only

Never change infrastructure or the cluster from a local machine or over SSH, even to fix something quickly. Edit the code, open a pull request, and let a GitHub Actions workflow apply it. Do not run:

- `scripts/deploy.sh`, `scripts/destroy.sh`, `terraform apply` / `destroy` / `import`, or `terraform state` subcommands that write
- `scripts/green-blue-switch.sh deploy` / `switch` / `rollback`
- `helm install` / `upgrade` / `rollback` / `uninstall`, or `kubectl` commands that change state (`apply`, `patch`, `scale`, `delete`, `edit`, ...)
- `gcloud` / `gsutil` commands that create, change or delete resources

Local work is limited to editing, linting and the read-only commands below.

**How to apply:** the user runs the `Deploy` workflow (`.github/workflows/deploy.yml`, `workflow_dispatch`). `run_apply` and `run_smoke_test` are both off by default, so a plain run only plans. Jobs: `lint` → `plan` → `apply` (waits for approval in the `production` environment) → `smoke-test`; the last two are skipped outside `main`. The plan passes between jobs as an artifact encrypted with `TF_PLAN_PASSPHRASE`, because plan files contain the passwords and the repo is public; never upload it unencrypted. Do not trigger it with `run_apply` unless the user asks for that run. Required variables and secrets are listed in the README.

**State** is in GCS: `backend "gcs" {}` is empty, and bucket and prefix are passed with `-backend-config` at init. If a local state from earlier deploys exists, an administrator migrates it by hand before the first CI run (steps in the README); this is the one exception to the rule above. An empty state makes the plan recreate everything.

**Enforcement:** `permissions.deny` in `.claude/settings.json` blocks these commands for Claude Code, plus reading `.env`. If a command is denied, do not look for another way to run it; tell the user.

- Deny beats allow, so `settings.local.json` cannot add exceptions. Change the rule in a pull request instead.
- It also blocks `kubectl exec`, `gcloud compute ssh` and `gsutil cp` / `gcloud storage cp` in both directions, because patterns cannot tell reads from writes there. Use `kubectl logs` and `gsutil cat`.
- It is a guardrail, not a security boundary. Patterns match command text, so these are not caught: `sudo` / `env` prefixes, `/usr/bin/terraform`, most `bash -c '...'` strings, commands passed to `ssh`, and scripts that call these tools. The rule above still applies to all of them. Real enforcement needs restricted GCP IAM.
- A trailing ` *` also matches the bare command only when it is the pattern's sole wildcard. Rules with an earlier `*` (such as `terraform -chdir=* apply`) therefore need a second entry without the trailing ` *`.
- `*.json` is gitignored; `.claude/settings.json` is an explicit exception.

### Conventional Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<optional scope>): <description>`.

- Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`
- Scopes match the area changed: `terraform`, `scripts`, `helm`, `k8s`, `dags`, `notebooks`
- Breaking changes, such as ones that recreate VMs or lose data, take `!` and a `BREAKING CHANGE:` footer

Example: `fix(scripts): escape dollar sign in master-init log line`. Commits before this rule do not follow it.

## Commands

There is no build or test suite.

### Lint

`.github/workflows/lint.yml` runs these on pull requests to `main`, and other workflows can reuse it through `workflow_call`. It needs no configured secrets or GCP access.

```bash
terraform -chdir=terraform fmt -check -diff -recursive      # drop -check to fix
terraform -chdir=terraform init -backend=false -lockfile=readonly && terraform -chdir=terraform validate
tflint --chdir=terraform --init && tflint --chdir=terraform
ruff check                                                  # --fix to fix
for f in scripts/*.sh; do bash -n "$f" || echo "FAIL $f"; done

# Not in CI
shellcheck scripts/*.sh
yamllint -d relaxed helm k8s
```

- Tool versions are pinned in the `env` block of `lint.yml`, and actions by commit SHA. `deploy.yml` repeats the Terraform version; keep them equal. The TFLint version is also in `terraform/.tflint.hcl` (`required_version`), so change both.
- After changing the provider version, run `terraform -chdir=terraform providers lock -platform=linux_amd64 -platform=darwin_arm64 -platform=darwin_amd64`. Otherwise `validate` fails in CI on missing Linux checksums.
- YAML and Python embedded in `master-init.sh` heredocs are not checked by any of these.

### Read-only

```bash
# kubectl on the master is already configured for the ubuntu user
ssh ubuntu@<MASTER_IP> tail -n 100 /var/log/master-init.log    # workers: /var/log/worker-init.log
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl describe pod -n airflow <pod>
kubectl logs -n airflow -l component=scheduler --tail=100
kubectl logs -n jupyterhub -l component=hub --tail=100
kubectl get events -n airflow --sort-by=.lastTimestamp
helm list -A
./scripts/green-blue-switch.sh status

gcloud compute instances list --project <gcp-project-id>
gsutil ls gs://<gcp-project-id>-airflow-spark-course-dags/dags/
terraform -chdir=terraform output                # after init with -backend-config
```

Some reads expose secrets: `gcloud compute instances describe` (passwords in instance metadata), `helm get values`, `kubectl get secret -o yaml`, the Terraform state file, and `join-command.sh` / `admin.conf` in the bootstrap bucket. Avoid printing them.

### Legacy local scripts

Replaced by `deploy.yml`, which calls Terraform directly.

`deploy.sh <gcp-project-id>` needs `.env` in the repo root, runs `terraform apply -auto-approve`, polls the master over SSH, and prints all passwords at the end, so its output must not reach CI logs as is. `destroy.sh <gcp-project-id>` waits for `kasuj` on stdin. `green-blue-switch.sh deploy` needs cluster access and the `apache-airflow` helm repo added.

`.env` must define `REGION`, `ZONE`, `TF_STATE_BUCKET`, `TF_STATE_PREFIX`, `AIRFLOW_ADMIN_PASSWORD`, `AIRFLOW_ANALYST_PASSWORD`, `JUPYTERHUB_ADMIN_PASSWORD`, `JUPYTERHUB_ANALYST_PASSWORD` and `GRAFANA_ADMIN_PASSWORD`. The README refers to a `.env.example`, which is not in the repo. The five password variables have no Terraform defaults, so a bare `terraform plan/apply/destroy` (including `destroy.sh`) prompts for them.

## Architecture

**Provisioning flow.** `deploy.yml` passes GitHub variables and secrets to Terraform as `TF_VAR_*` (`deploy.sh` passes `.env` values as `-var`s) → `terraform/vms.tf` puts them in instance metadata (`tf_*` keys) and sets `scripts/master-init.sh` / `worker-join.sh` as startup scripts → the scripts read them back from the metadata server. A new setting therefore has to be added in `deploy.yml` (and `.env` / `deploy.sh`), `variables.tf`, `vms.tf` and `master-init.sh`.

The master writes its kubeadm join command to the bootstrap GCS bucket, and workers poll for it (max 10 min). `deploy.sh` detects completion by grepping the master log for `SETUP ZAKOŃCZONY`, so keep that string in sync.

**`master-init.sh` is the source of truth for the initial cluster.** It installs everything from inline heredocs and `--set` flags; it does not read `helm/` or `k8s/`, which never reach the VM. Those directories are parallel copies that have already drifted (extra alerts and dashboards, for example). Only `helm/airflow/values-{green,blue}.yaml` are used by code, in `green-blue-switch.sh deploy`. To change what a fresh deploy produces, edit `master-init.sh`, and mirror the change in `helm/` / `k8s/`.

The startup script is not idempotent (`kubeadm init`, `kubectl create namespace`, `helm install`), and GCE runs startup scripts on every boot. Editing it and re-applying Terraform does not reconfigure a running cluster.

**Scheduling.** The master keeps its control-plane taint. Only pods that need `/opt/airflow/dags` tolerate it (Airflow and JupyterHub user pods); Postgres, monitoring and the hub run on workers, so `master-init.sh` waits for a worker before installing them. Airflow is installed with `useHelmHooks: false` for the migration and create-user jobs, because `helm install --wait` deadlocks with them as post-install hooks.

**SSH key.** `ssh_public_key` (content, used in CI) wins over `ssh_pub_key_path` (file, local fallback). Both are trimmed so CI and local plans agree.

**DAG storage.** DAGs live in a hostPath, `/opt/airflow/dags`, on the master only. `master-init.sh` pins the Airflow components, KubernetesExecutor workers and JupyterHub user pods to the master with `nodeSelector` so they can mount it. JupyterHub mounts the same directory, with `~/dags` symlinked to the user's subfolder. There is no git-sync or GCS sync: files in the repo's `dags/` are not deployed automatically.

The DAGs bucket (`{project}-{course_name}-dags`) holds analyst *scripts*, not DAG definitions. Each analyst gets a generated `run_script_<user>` DAG that downloads `dags/<user>/<script_name>` from the bucket and runs it. That template is embedded in `master-init.sh` (`DAG_TEMPLATE`); `dags/analityk_gcs_runner.py` is the separate admin version (`admin_run_script`) with near-identical logic. Both read the bucket name from the Airflow Variable `dag_bucket`, which nothing in the repo sets.

**Per-analyst isolation** in Airflow comes from a role named after the user plus `access_control` on their DAG. The user list is `var.analitycy` in Terraform, but the JupyterHub allowlist is hardcoded in `master-init.sh` (and `helm/jupyterhub/values.yaml`), so change both.

**Green-blue.** Two Helm releases, `airflow-green` and `airflow-blue`, share one Postgres metadata DB. The `airflow-active` NodePort Service (30080) selects pods by the `slot` label. Only the active slot should run a scheduler: blue is deployed with `scheduler.replicas: 0`, and `switch` scales the target scheduler up, patches the Service selector, then scales the old one down. JupyterHub's `AIRFLOW_HOST` and the OTel Airflow scrape target point at `airflow-green-webserver` directly, so they do not follow a switch.

**NodePorts:** Airflow 30080, JupyterHub 30088, Prometheus 30090, Grafana 30300. New ones must also be opened in `terraform/network.tf` (`allow_ui`).

## Known inconsistencies

Found by reading the code, not by running a deploy:

- `values-green.yaml` / `values-blue.yaml` lack the master `nodeSelector` and set the admin password to `admin`, unlike the initial install. `green-blue-switch.sh deploy green` on a live cluster would apply both differences.
- JupyterHub user pods are pinned to the master, but the default `e2-standard-2` cannot hold 16 of them: their guarantees alone (0.25 CPU, 512 MB each) add up to 4 vCPU and 8 GB.
- `JUPYTERHUB_ADMIN_PASSWORD` is never used: DummyAuthenticator has one password, so any analyst can log in as `admin`.
- OTel metrics do not reach Prometheus: the exporter targets `kube-prom-kube-prometheus-stack-prometheus`, but the chart names the service `kube-prom-kube-prometheus-prometheus`, and the remote-write receiver is not enabled. The Airflow alerts use `absent(...)`, so they fire permanently.
- `notebooks/airflow_helper.py` does not match the deployed setup: it triggers a DAG named `analityk_run_script`, derives passwords as `<user>Pass123!`, and needs `DAG_BUCKET`, which JupyterHub does not set.
- Passwords are hardcoded in `helm/monitoring/kube-prometheus-values.yaml` and `stress_test.py`.
- The README gives the bucket names as `{project}-airflow-spark-*`, omitting the `-course` part of the default `course_name`, and links several `.md` files that do not exist.
