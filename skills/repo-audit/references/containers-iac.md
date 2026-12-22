# Containers and IaC

Read during Phase 4.

## Commands

```bash
trivy config .                          # Dockerfile/k8s/terraform misconfig
trivy fs --scanners vuln,secret,misconfig --severity HIGH,CRITICAL .
trivy image <image> --severity HIGH,CRITICAL --ignore-unfixed
hadolint Dockerfile*                    # if installed
checkov -d . --compact                  # if installed
docker scout cves <image>               # if installed
```

First `trivy` run pulls a vulnerability DB (~100 MB); offline only with a cached DB.

## Dockerfile checklist

- base image tag pinned (`:1.2.3` or digest), not `latest`; how old is the tag;
- final image runs as non-root (`USER`), no build tools in the runtime stage;
- multi-stage build, `.dockerignore` present, no secrets in `ARG`/`ENV`/layers;
- `ADD` from URL, `curl | sh`, unpinned `apt-get install` without cleanup;
- image size and layer count; dev dependencies in the production image.

## Compose / k8s / terraform

- `privileged: true`, `network_mode: host`, `pid: host`, mounted
  `/var/run/docker.sock`, exposed database ports, `latest` images;
- k8s: missing resource limits, `runAsRoot`, `hostPath`, wildcard RBAC, no
  NetworkPolicy, `imagePullPolicy: Always` with mutable tags;
- terraform: public buckets, `0.0.0.0/0` security groups on non-HTTP ports, unencrypted
  volumes, hardcoded credentials in `*.tfvars`.

## Report

Image → tag → age → CVE counts by severity; then infra findings. Recommend digest
pinning and base upgrades, not rewrites.
