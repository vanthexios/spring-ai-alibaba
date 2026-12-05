> **Upstream Attribution:** Vanthex English Edition of [alibaba/spring-ai-alibaba](https://github.com/alibaba/spring-ai-alibaba), originally developed by its upstream authors and distributed under the **Apache-2.0** license. All original `LICENSE`, `NOTICE`, and copyright notices are preserved intact.

<p align="center">
  <a href="https://vanthex.io">
    <img src="./assets/vanthex-logo.png" alt="Vanthex Logo" width="220" />
  </a>
</p>

<h1 align="center">Spring AI Agentic Framework — Vanthex English Edition</h1>

<p align="center">
  Java Spring framework for stateful graph workflows, ReAct multi-agent orchestration, checkpointing, and MCP.<br />
  <strong>Maintained English Distribution by <a href="https://vanthex.io">Vanthex Labs, Inc.</a></strong>
</p>

<p align="center">
  <a href="https://vanthex.io"><img src="https://img.shields.io/badge/Website-vanthex.io-111111?style=flat-square" alt="Website" /></a>
  <a href="https://vanthex.io/docs/"><img src="https://img.shields.io/badge/Docs-vanthex.io%2Fdocs-111111?style=flat-square" alt="Docs" /></a>
  <a href="https://github.com/vanthexios"><img src="https://img.shields.io/badge/GitHub-vanthexios-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://x.com/vanthex"><img src="https://img.shields.io/badge/X-@vanthex-000000?style=flat-square&logo=x" alt="X" /></a>
  <a href="https://www.linkedin.com/company/vanthex/"><img src="https://img.shields.io/badge/LinkedIn-Vanthex-0A66C2?style=flat-square&logo=linkedin" alt="LinkedIn" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square" alt="License" /></a>
</p>

---

## Overview

An enterprise Java agentic framework built on Spring AI and Spring Boot. It combines an opinionated `ReactAgent` layer with `Graph Core`, a stateful execution engine supporting durable checkpoints, parallel branches, human-in-the-loop approvals, and typed streaming.

## Key Capabilities

- **ReactAgent & Multi-Agent Patterns**: Sequential, parallel, routing, loop, and supervisor orchestration.
- **Graph Core Runtime**: Explicit state schemas, conditional edges, subgraph isolation, and durable checkpoints.
- **Checkpointing & Recovery**: Managed persistence across PostgreSQL, MySQL/InnoDB, MongoDB, Redis, and local storage.
- **Enterprise Integrations**: RAG pipelines, MCP Java SDK client support, A2A connectivity, and Spring Boot starters.

## Quick Start

### Clone Repository

```bash
git clone https://github.com/vanthexios/spring-ai-alibaba.git
cd spring-ai-alibaba
```

### Installation & Setup

Requires **Java 17+** and **Maven 3.9+**.

```bash
mvn clean install -DskipTests
```

### Basic Usage

Explore runnable modules in the repository:

- `spring-ai-alibaba-agent-framework` — `ReactAgent`, scoped memory, and tool permissions
- `spring-ai-alibaba-graph-core` — Stateful graph runtime, checkpointing, and streaming
- `spring-boot-starters` — Auto-configuration starters for Spring Boot applications
- `examples/` — Runnable RAG, multimodal, voice, and multi-agent workflow examples

## License

Distributed under the **Apache-2.0** license. See [`LICENSE`](./LICENSE) for full legal terms and preserved original copyright notices.

---

## Vanthex Official Links & Support

| Channel | Link |
| --- | --- |
| Website | [https://vanthex.io](https://vanthex.io) |
| Documentation | [https://vanthex.io/docs/](https://vanthex.io/docs/) |
| GitHub | [https://github.com/vanthexios](https://github.com/vanthexios) |
| X (Twitter) | [https://x.com/vanthex](https://x.com/vanthex) |
| LinkedIn | [https://www.linkedin.com/company/vanthex/](https://www.linkedin.com/company/vanthex/) |
| Community | [https://vanthex.io/community/](https://vanthex.io/community/) |
| System Status | [https://status.vanthex.io/](https://status.vanthex.io/) |
| Contact | [founder@vanthex.io](mailto:founder@vanthex.io) · [support@vanthex.io](mailto:support@vanthex.io) |
