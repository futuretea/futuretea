# Hi, I'm Hang Yu 👋

**futuretea** | Cloud-native builder | Go, Kubernetes, MCP & Agent Tooling

Enrich & Enjoy. I build small, practical tools around infrastructure automation, Kubernetes operations, and agent/MCP integrations.

![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Shell](https://img.shields.io/badge/-Shell-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/-Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Rancher](https://img.shields.io/badge/-Rancher-0075A8?style=flat-square&logo=rancher&logoColor=white)

## Featured: Tea Agent Engineering Suite

| Stage | Project | What it does |
| --- | --- | --- |
| Run | [tea](https://github.com/futuretea/tea) | Open-source Pi CLI launcher and extension kit with isolated profiles, decoupled rule/skill/agent mounts, runtime guardrails, external gates, and role-capable subagents. |
| Guide | [tea-stack](https://github.com/futuretea/tea-stack) | Lightweight plugin that gives coding agents shared rules, reusable skills, and an independent code reviewer. |
| Connect | [tea-mcp](https://github.com/futuretea/tea-mcp) | Cross-platform Rust MCP CLI client with persistent sessions, progressive discovery, OAuth 2.1, never-replay safety, and a credential-isolated local proxy. |
| Guard | [tea-guard](https://github.com/futuretea/tea-guard) | Cross-language, single-binary Rust CLI enforcing repository architecture boundaries, incremental size ratchets, and Git entropy radar with zero target-runtime dependencies. |
| Evaluate | [tea-eval](https://github.com/futuretea/tea-eval) | Blind evaluation harness with a leaderboard for comparing coding agents, rules, and skill sets. |
| Ship | [tea-mate](https://github.com/futuretea/tea-mate) | Zero-dependency CLI for managing GitHub pull requests and GitLab merge requests across repositories. |

## Start Here

- 🤖 **[rancher-mcp-server](https://github.com/futuretea/rancher-mcp-server)** - MCP server for Rancher.
- 🧩 **[yunxiao-mcp-server](https://github.com/futuretea/yunxiao-mcp-server)** - MCP server for Alibaba Yunxiao.
- 🚀 **[harvester/harvester](https://github.com/harvester/harvester)** (5k+ stars) - open source hyperconverged infrastructure software. Former maintainer, 150+ commits.
- 🧱 **[kubevirt/kubevirt](https://github.com/kubevirt/kubevirt)** (6.8k+ stars) - Kubernetes virtualization API and runtime. Contributor.
- 🧰 **[harvester/terraform-provider-harvester](https://github.com/harvester/terraform-provider-harvester)** (90+ stars) - Terraform provider for Harvester. Main author, 140+ commits.
- ⚙️ **[harvester-auto](https://github.com/futuretea/harvester-auto)** - create a Harvester cluster with a single Slack command.
- 🌐 **[harvester-netboot](https://github.com/futuretea/harvester-netboot)** - declarative multi-cluster Harvester network boot server.

## Recent Work

### MCP Servers & Agent Tooling

All MCP servers below are built from **[mcp-server-template](https://github.com/futuretea/mcp-server-template)** — one template, many integrations.

**Data infrastructure**

- 📊 **[clickhouse-mcp-server](https://github.com/futuretea/clickhouse-mcp-server)** - MCP server for ClickHouse.
- 🐬 **[mysql-mcp-server](https://github.com/futuretea/mysql-mcp-server)** - MCP server for MySQL.
- 🐘 **[postgres-mcp-server](https://github.com/futuretea/postgres-mcp-server)** - MCP server for PostgreSQL.
- ⚡ **[redis-mcp-server](https://github.com/futuretea/redis-mcp-server)** - MCP server for Redis.
- 🔑 **[etcd-mcp-server](https://github.com/futuretea/etcd-mcp-server)** - MCP server for etcd.

**Platform & operations**

- 🤖 **[rancher-mcp-server](https://github.com/futuretea/rancher-mcp-server)** - Model Context Protocol server for Rancher.
- 🧩 **[yunxiao-mcp-server](https://github.com/futuretea/yunxiao-mcp-server)** - MCP server for Alibaba Yunxiao.
- 🚨 **[flashduty-mcp-server](https://github.com/futuretea/flashduty-mcp-server)** - MCP server for FlashDuty incident management.
- 🚪 **[higress-mcp-server](https://github.com/futuretea/higress-mcp-server)** - MCP server for Higress.
- 🎯 **[archery-mcp-server](https://github.com/futuretea/archery-mcp-server)** - MCP server for Archery.

**Messaging & utilities**

- 💬 **[wecom-bot-mcp-server](https://github.com/futuretea/wecom-bot-mcp-server)** - WeCom bot integration as an MCP server.
- 🧠 **[localrecall-mcp-server](https://github.com/futuretea/localrecall-mcp-server)** - MCP server for LocalRecall.

**Agent plugins**

- 🧑‍💻 **[rancher-assistant](https://github.com/futuretea/rancher-assistant)** - Claude Code plugin for Rancher workflows.
- 🚦 **[flashduty-assistant](https://github.com/futuretea/flashduty-assistant)** - Claude Code plugin for FlashDuty workflows.

### Harvester, Rancher & Kubernetes Ops

- 🚀 **[harvester-auto](https://github.com/futuretea/harvester-auto)** - Slack-driven Harvester cluster creation.
- 🌐 **[harvester-netboot](https://github.com/futuretea/harvester-netboot)** - declarative network boot for Harvester clusters.
- 🧾 **[harvester-inventory](https://github.com/futuretea/harvester-inventory)** - Ansible dynamic inventory backed by Harvester.
- 🛠️ **[kubectl-node-maintain](https://github.com/futuretea/kubectl-node-maintain)** - interactive TUI for Kubernetes node maintenance.
- 📦 **[harbor-proxy](https://github.com/futuretea/harbor-proxy)** - stateless reverse proxy for Harbor registry repository prefixing.

### Go Utilities & Platform Building Blocks

- 🔗 **[go-http-client](https://github.com/futuretea/go-http-client)** - lightweight Go HTTP client with a fluent chain API.
- 💬 **[go-wecom-bot](https://github.com/futuretea/go-wecom-bot)** - Go SDK for WeCom group robot APIs.
- 🌐 **[server](https://github.com/futuretea/server)** - simple HTTP server for logging GET and POST requests.
- 🧱 **[bci](https://github.com/futuretea/bci)** - base images.
- 🧰 **[se-skills](https://github.com/futuretea/se-skills)** - Solutions Engineer skills.

## Archive

Older repositories such as YApi helpers, Vagrant labs, Docker image experiments, and homelab scripts are kept public as history. I keep them out of the main project list so this profile reflects what I am actively building now.

## What I'm Doing

- Building the Tea Agent Engineering Suite to test agent workflows and ship changes across repositories.
- Building MCP servers that connect AI agents to real infrastructure — databases, platforms, and incident management systems.
- Turning Rancher workflows into repeatable CLI, GitOps, and chat-driven automation.
- Maintaining a large set of forks for Kubernetes, cloud-native, observability, and AI-agent infrastructure research.
- Learning and practicing AIOps with a bias toward tools that make operations more observable and repeatable.

## GitHub Activity

![GitHub Contribution Graph](https://ghchart.rshah.org/futuretea)

## Connect

[![GitHub](https://img.shields.io/badge/-futuretea-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/futuretea)
[![Email](https://img.shields.io/badge/-futuretea1024%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:futuretea1024@gmail.com)

> Keep the boring parts automated, keep the important parts understandable.
