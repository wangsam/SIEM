# AGENTS.md

## Cursor Cloud specific instructions

This repository is a newly initialized SIEM (Security Information and Event Management) project. As of the initial setup, the repository contains only a `README.md` placeholder.

### Current state

- No application code, services, or dependencies exist yet.
- No build system, package manager, or test framework is configured.
- No lint, test, or build commands are available.

### When code is added

Future agents should re-evaluate the development environment setup once application code is committed. Look for:
- `package.json`, `requirements.txt`, `go.mod`, `Cargo.toml`, or other dependency manifests
- `docker-compose.yml` for service orchestration
- `Makefile` or scripts in a `scripts/` directory for build/run commands

Update this file and the VM update script accordingly when the tech stack is established.
