# Homelab: Ring MQTT - Configuration

[![License](https://img.shields.io/github/license/muhlba91/homelab-ring-mqtt-configuration?style=for-the-badge)](LICENSE.md)
[![Verify](https://img.shields.io/github/actions/workflow/status/muhlba91/homelab-ring-mqtt-configuration/verify.yml?style=for-the-badge)](https://github.com/muhlba91/homelab-ring-mqtt-configuration/actions/workflows/verify.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/muhlba91/homelab-ring-mqtt-configuration/badge?style=for-the-badge)](https://scorecard.dev/viewer/?uri=github.com/muhlba91/homelab-ring-mqtt-configuration)

This repository contains [Ring MQTT](https://github.com/tsightler/ring-mqtt) configuration and lifecycle scripts.

---

## Requirements

- [mise](https://mise.jdx.dev)

## Environment Variables

The lifecycle scripts read the following variables; `local.env` (not committed) holds them for local use.

Google Cloud (sops):

- `GOOGLE_APPLICATION_CREDENTIALS`: the path to the service account key used for the Cloud KMS key

Scaleway (backup and restore):

- `SCW_ACCESS_KEY`: the access key of the S3 account
- `SCW_SECRET_KEY`: the secret key of the S3 account
- `SCW_DEFAULT_REGION`: the region of the S3 endpoint (`https://s3.<region>.scw.cloud`)

S3 location:

- `S3_ASSETS_BUCKET`: the bucket that holds the backup
- `S3_ASSETS_BUCKET_PATH`: the path inside the bucket; the backup is stored under `<path>/ring-mqtt`

---

## Configuration

***Attention:*** the configuration contains secrets; only the encrypted file is committed.

The Ring MQTT configuration is [`configuration/config.enc.json`](configuration/config.enc.json), encrypted with [sops](https://github.com/getsops/sops) and [Google Cloud KMS](https://cloud.google.com/security-key-management) (key defined in [`.sops.yaml`](.sops.yaml)). The decrypted `configuration/config.json` is ignored by git.

## Lifecycle Scripts

The directory [`lifecycle`](lifecycle/) contains all lifecycle scripts.

### sops.sh

Encrypts or decrypts `configuration/config.json`. The first argument is `e` (encrypt) or `d` (decrypt); the optional second argument is the repository path (default: `.`).

```bash
mise exec -- lifecycle/sops.sh d
mise exec -- lifecycle/sops.sh e
```

### backup_restore.sh

Backs up or restores the Ring MQTT data directory, depending on whether `<data path>/config.json` exists. Requires [s3cmd](https://s3tools.org/s3cmd); `jq` is used for validation if available.

```bash
lifecycle/backup_restore.sh <data path> [copy configuration (default: false)] [repository path (default: .)]
```

- backup (`config.json` exists): uploads `ring-state.json`, which holds the Ring refresh token, to S3; the upload is skipped if the file is missing, empty or invalid JSON; patterns in [`.s3ignore`](.s3ignore) are excluded; copies the configuration into the data path if the second argument is `true`
- restore (`config.json` is missing): deletes everything in the data path, downloads the backup from S3 and copies the configuration into the data path

---

## Continuous Integration and Automations

- GitHub Actions: commit message check (conform) and workflow lint (actionlint) on push and pull requests, plus dependency review and OpenSSF Scorecard
- Renovate Bot: updates GitHub Actions, pre-commit hooks and mise tools

## Development

Tool versions (`actionlint`, `rumdl`, `sops`, `shellcheck`) are managed with mise: run `mise trust` and `mise install` once, then use `mise exec -- shellcheck lifecycle/*.sh`, `mise exec -- rumdl check README.md` or `pre-commit run --all-files`.
