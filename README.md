# sparkrun Agent Skill

Agent skill for safely managing NVIDIA DGX Spark inference workloads with the `sparkrun` CLI.

It covers read-only inspection, cluster and recipe discovery, safe `run`/`stop` flows, log reattachment, recipe export, benchmark usage, and direct endpoint verification.

## Install

```bash
npx skills add jibanez-staticduo/sparkrun-agent-skill -g -y
```

## Use

Invoke this skill when working with `sparkrun`, DGX Spark recipe launches, Spark Arena recipes, or `sparkrun_<cluster_id>` inference containers.
