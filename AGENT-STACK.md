# A2A Inspector in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [a2aproject/a2a-inspector](https://github.com/a2aproject/a2a-inspector) by A2A Project (Linux Foundation) · License: Apache-2.0 (see LICENSE).

**Layer:** Faces — How you see what agents are doing, and how agents show results as real UI.

## What it is

A web tool that connects to any Agent2Agent (A2A) server, shows its Agent Card, validates it against the spec, and lets you send messages and watch the raw JSON-RPC traffic.

## Its job in a swarm

The protocol face. When swarm agents talk over A2A, this is how you check each one speaks the protocol correctly.

## Install

```bash
docker run --rm -p 127.0.0.1:8080:8080 ghcr.io/a2aproject/a2a-inspector
```

## Quick start

```bash
docker run --rm -p 127.0.0.1:8080:8080 ghcr.io/a2aproject/a2a-inspector
# open http://127.0.0.1:8080 and paste your agent URL
```

## Wiring it in, step by step

1. Run the container (or go install the binary).
2. Open the UI and enter an A2A agent URL.
3. Check the Agent Card validation.
4. Send test messages and read the debug console.

## Works well with

- **ADK Web** — The Agent Development Kit developer UI: watch every agent, tool call and event live. ([mirror](https://github.com/chaitu0608/adk-web))
- **A2UI** — Generative UI: agents answer with real widgets instead of walls of text. ([mirror](https://github.com/chaitu0608/A2UI))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `docker image inspect ghcr.io/a2aproject/a2a-inspector` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/a2aproject/a2a-inspector
