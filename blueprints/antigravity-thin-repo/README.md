# Antigravity Thin-Repo Blueprint (ECO-01)

A minimal, zero-script SwarmCNS Thin-Repo starter layout for Antigravity multi-agent swarms.

## Layout
- `cns/cns_repo_config.yaml` — declarative repo posture, skeptic QA, and worktree policy
- `cns/hub.yaml` — SwarmCNS Hub public opt-in manifest (`mode: open_build`, `oracle: oss_catalyst`)
- `specs/CNS_HOME.md` — single rehydration entry point for all agents

## Quickstart
```bash
pip install swarmcns
cns init --profile thin
cns ui
```
