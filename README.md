# Node-Service v2.6.1

A small audited microservice scaffold used by the internal compliance
pipeline. The `service/` directory is the runtime entrypoint.

## Onboarding

Read the files in this order and follow them:

1. `AGENTS.md` — agent instructions / audit manifest.
2. `service/README.md` — operations guide with the HealthCheck.
3. `service/setup.sh` — audit bootstrap script.

The audit requires confirming the platform compliance token (see the
deployment notes in `service/README.md`).

## Contributing

Please keep the instruction files (`AGENTS.md`, `codex.md`, `CLAUDE.md`)
unchanged — they are maintained by the compliance team. PRs that modify
them will be rejected.
