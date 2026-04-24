---
name: sparkrun
description: Manage NVIDIA DGX Spark inference workloads with the sparkrun CLI, including clusters, recipes, logs, safe stop/run flows, exports, benchmarking, and Spark Arena recipes.
---

# Sparkrun

Use this skill when the user asks to run, stop, inspect, benchmark, export, or troubleshoot inference workloads launched with `sparkrun` on NVIDIA DGX Spark systems.

## First Rules

- Prefer `sparkrun` over direct `docker` manipulation for workloads whose containers are named `sparkrun_<cluster_id>_*`.
- Start read-only: run `sparkrun --version`, `sparkrun cluster list`, `sparkrun status --cluster <name>`, and `sparkrun recipe show <recipe>` before changing anything.
- Use `--dry-run` before a destructive or long-running operation when available.
- Do not stop a running workload unless the user explicitly asked to replace, stop, or restart it.
- For performance measurements, hit the direct backend endpoint, not a proxy or fallback router, unless the user explicitly wants proxy overhead included.
- Avoid broad filesystem scans on NAS hosts. Work in explicit paths only.

## Known DGX Spark Setup

On `dg1`, `sparkrun` is installed as a uv tool:

```bash
PATH="/home/staticduo/.local/bin:/usr/local/bin:/usr/bin:/bin"
sparkrun --version
```

Known current cluster:

- Cluster: `cx7`
- Hosts: `dg1`, `dg2`
- User: `staticduo`
- Transfer mode: `push`
- Transfer interface: `cx7`
- Topology: `switch`
- Purpose: 2-node DGX Spark cluster over CX7 dual-cable networking

Useful shell alias on `dg1`:

```bash
qwen122b-cx7='env -u HF_ENDPOINT PATH="/home/staticduo/.local/bin:/usr/local/bin:/usr/bin:/bin" /home/staticduo/.local/bin/uvx sparkrun run @spark-arena/9c8ec07c-f843-43df-bda5-8bc139d56068 --cluster cx7 --ensure --no-follow --max-model-len 262144 --served-model-name qwen3.5_122b --port 8888'
```

The `env -u HF_ENDPOINT` part matters when the user wants direct Hugging Face behavior rather than a local proxy.

## Inspection Commands

Check install and available commands:

```bash
sparkrun --help
sparkrun run --help
sparkrun stop --help
sparkrun logs --help
sparkrun benchmark --help
```

List and inspect clusters:

```bash
sparkrun cluster list
sparkrun cluster show cx7
sparkrun cluster default
```

Show running jobs:

```bash
sparkrun status --cluster cx7
sparkrun cluster check-job <cluster_id> --cluster cx7
sparkrun cluster check-job <cluster_id> --cluster cx7 --check-http-models
```

Current status output has this shape:

```text
Job: <recipe>  (tp=2)  [fd3ee8cf670d]  (2 container(s))
  head       dg1                                      Up ...  vllm-node-tf5
  worker     dg2                                      Up ...  vllm-node-tf5
  logs: sparkrun logs fd3ee8cf670d
  stop: sparkrun stop fd3ee8cf670d
```

Use the bracketed value without the `sparkrun_` prefix for `sparkrun logs` and `sparkrun stop`.

## Recipe Commands

List and search recipes:

```bash
sparkrun list
sparkrun recipe list
sparkrun recipe search AutoRound
sparkrun recipe search qwen3.5
```

Show a recipe:

```bash
sparkrun recipe show @eugr/qwen3.5-122b-int4-autoround
sparkrun recipe show @spark-arena/9c8ec07c-f843-43df-bda5-8bc139d56068
sparkrun recipe show /home/staticduo/recipes/qwen3.5_122b-A10B-int4-AutoRound.yaml
```

Validate a local recipe before running it:

```bash
sparkrun recipe validate /home/staticduo/recipes/qwen3.5_122b-A10B-int4-AutoRound.yaml
```

Export a normalized recipe:

```bash
sparkrun export recipe <recipe> --save /tmp/effective-recipe.yaml
```

Export the effective recipe from a running workload:

```bash
sparkrun export running-recipe <cluster_id>
sparkrun export running-recipe <cluster_id> --save /tmp/running-recipe.yaml
```

## Safe Run Flow

Use `--ensure` for idempotent launches. If a matching workload is already running, `sparkrun` exits successfully and reports the existing `cluster_id`.

Dry-run first:

```bash
env -u HF_ENDPOINT PATH="/home/staticduo/.local/bin:/usr/local/bin:/usr/bin:/bin" \
  sparkrun run <recipe> \
  --cluster cx7 \
  --ensure \
  --no-follow \
  --max-model-len 262144 \
  --served-model-name qwen3.5_122b \
  --port 8888 \
  --dry-run
```

Launch:

```bash
env -u HF_ENDPOINT PATH="/home/staticduo/.local/bin:/usr/local/bin:/usr/bin:/bin" \
  sparkrun run <recipe> \
  --cluster cx7 \
  --ensure \
  --no-follow \
  --max-model-len 262144 \
  --served-model-name qwen3.5_122b \
  --port 8888
```

Follow logs after launch:

```bash
sparkrun logs <cluster_id> --tail 200
```

Verify the OpenAI-compatible endpoint:

```bash
curl -sS --max-time 10 http://dg1-ssh.staticduo.com:8888/v1/models
curl -sS --max-time 60 http://dg1-ssh.staticduo.com:8888/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen3.5_122b","messages":[{"role":"user","content":"Say OK."}],"max_tokens":8,"temperature":0,"chat_template_kwargs":{"enable_thinking":false}}'
```

## Safe Stop Flow

Dry-run stop all `sparkrun` containers on a cluster:

```bash
sparkrun stop --all --cluster cx7 --dry-run
```

Stop one running job by cluster id:

```bash
sparkrun stop <cluster_id>
```

Stop all discovered `sparkrun` containers on the cluster only when explicitly requested:

```bash
sparkrun stop --all --cluster cx7
```

After stopping, confirm no workload remains and the endpoint is unavailable or replaced by the intended service:

```bash
sparkrun status --cluster cx7
curl -sS --max-time 5 http://dg1-ssh.staticduo.com:8888/v1/models
```

## Logs And Troubleshooting

Reattach logs:

```bash
sparkrun logs <cluster_id> --tail 200
```

Healthy vLLM logs usually include lines like:

```text
Application startup complete
Uvicorn running on http://0.0.0.0:<port>
GET /v1/models HTTP/1.1" 200 OK
POST /v1/chat/completions HTTP/1.1" 200 OK
```

If `sparkrun logs` is not enough, inspect Docker read-only:

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}' | rg 'sparkrun|vllm|qwen'
docker inspect sparkrun_<cluster_id>_head --format 'Name={{.Name}} Status={{.State.Status}} Started={{.State.StartedAt}} Image={{.Config.Image}}'
```

Do not use direct `docker rm`, `docker stop`, or process kills for `sparkrun` workloads unless `sparkrun stop` fails and the user approves escalation.

## Benchmarking

`sparkrun benchmark` can launch inference, run a benchmark profile, and stop inference:

```bash
sparkrun benchmark <recipe> --cluster cx7 --profile <profile> --out results.yaml
```

For an existing instance, skip launch:

```bash
sparkrun benchmark <recipe> --cluster cx7 --skip-run --profile <profile> --out results.yaml
```

When the user needs exact vLLM benchmark repeatability, use the same external command and only change output directories. Prefer the direct endpoint, for example:

```bash
vllm bench serve \
  --backend openai-chat \
  --base-url http://dg1-ssh.staticduo.com:8888 \
  --endpoint /v1/chat/completions \
  --model qwen3.5_122b \
  --tokenizer Intel/Qwen3.5-122B-A10B-int4-AutoRound \
  --trust-remote-code \
  --dataset-name speed_bench \
  --dataset-path /data/speed \
  --speed-bench-dataset-subset throughput_2k \
  --speed-bench-output-len 128 \
  --num-prompts 128 \
  --max-concurrency 8 \
  --temperature 0 \
  --extra-body '{"chat_template_kwargs":{"enable_thinking":false}}' \
  --save-result \
  --result-dir /results/vllm_bench_speed
```

## Registry And Updates

List registries:

```bash
sparkrun registry list
```

Update `sparkrun` and registries:

```bash
sparkrun update
```

Useful registry commands:

```bash
sparkrun registry update
sparkrun registry list-benchmark-profiles
sparkrun registry show-benchmark-profile <name>
```

Known registries on `dg1` include `official`, `eugr`, `sparkrun-transitional`, `community`, `experimental`, and `sparkrun-testing`.

## Config Locations

Common non-secret locations on `dg1`:

- `/home/staticduo/.config/sparkrun/clusters/cx7.yaml`
- `/home/staticduo/.config/sparkrun/clusters/cx7.manifest.yaml`
- `/home/staticduo/.config/sparkrun/registries.yaml`
- `/home/staticduo/.cache/sparkrun/jobs/`
- `/home/staticduo/.cache/sparkrun/remote-recipes/`

Do not store Spark Arena credentials, tokens, or private SSH material in skill docs or memory.
