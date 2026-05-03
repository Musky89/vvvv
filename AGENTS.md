# AGENTS.md

## Cursor Cloud specific instructions

This repository (`vvvv`) is currently an empty/bare-bones project with only a `README.md`. There are no application services, dependencies, build systems, or tests to run.

### Current state
- Single file: `README.md`
- No package manager, no language runtime requirements beyond the system default
- No services to start, no tests to run, no linter configured

### When the codebase gains content
Future agents should re-evaluate the environment setup once application code is added. Look for:
- `package.json` / `pyproject.toml` / `Cargo.toml` / `go.mod` or similar dependency manifests
- `docker-compose.yml` for service orchestration
- `Makefile` or scripts in a `scripts/` directory for build/run commands
- `.env.example` for required environment variables

Update this file and the VM update script accordingly when the project takes shape.
