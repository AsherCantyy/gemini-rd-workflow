# Data Version Control (DVC) Provenance

This repository uses DVC to hash-lock datasets, calibration logs, and model weights outside Git history.

## Policy & Guardrails

- dvc.lock Protection: Agents are blocked from editing dvc.lock by .agents/hooks.json and .githooks/pre-commit. Updates occur only via dvc repro or explicit human-owned commits (ALLOW_PROTECTED_COMMIT=1).
- Credentials Isolation (Human-Owned): Never commit DVC remote credentials, access keys, or tokens into .dvc/config. Use .dvc/config.local (git-ignored) or environment variables.
- Cloud-Sync Isolation: Keep raw datasets and DVC cache directories strictly outside Google Drive and OneDrive synced paths.

## Common Commands

- Check whether DVC is installed: dvc --version
- Configure a local/remote storage backend (human-owned): dvc remote add -d --local storage <path-or-url>
- Reproduce tracked stages and update dvc.lock: dvc repro
