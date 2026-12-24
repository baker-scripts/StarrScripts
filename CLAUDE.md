# StarrScripts

Bash and Python scripts for Radarr, Sonarr, and the tools around them (qui, qbit_manage, Kometa, ZFS).

## Structure
- `servarr/` — Servarr Wiki bot branch rebase script
- Root scripts — Individual automation tools (backup, dedup, update, etc.)

## Conventions
- Bash scripts use `.sh` extension
- Python scripts use `.py` extension
- All scripts should be POSIX-compatible where possible
- Use `.env.sample` as template for required environment variables

## Pre-commit
Pre-commit hooks configured via `.pre-commit-config.yaml`. Run `pre-commit run --all-files` before committing.
