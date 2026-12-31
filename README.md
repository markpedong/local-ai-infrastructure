<div align="center">

# Local AI Infrastructure

**Self-hosted agents. On-device inference.**

A local agentic AI environment on Apple Silicon.

![Hermes Agent](https://img.shields.io/badge/Hermes_Agent-6366F1?style=flat-square)
![Qwen](https://img.shields.io/badge/Qwen-615CED?style=flat-square)
![oMLX](https://img.shields.io/badge/oMLX-007AFF?style=flat-square&logo=apple&logoColor=white)
![MLX](https://img.shields.io/badge/MLX-333333?style=flat-square&logo=apple&logoColor=white)

</div>

---

## Overview

An exploration of running autonomous software-engineering workflows with locally served language models on Apple Silicon. The emphasis is on predictable resource usage, privacy-conscious inference, and practical agent execution without relying on a hosted model for routine work.

## Architecture

~~~mermaid
flowchart LR
    User[Developer] --> Agent[Hermes Agent]
    Agent --> Context[Session and context management]
    Agent --> Tools[Authorized developer tools]
    Agent --> Server[oMLX local inference server]
    Server --> Model[Qwen model]
    Model --> Hardware[Apple Silicon / MLX]
~~~

## Engineering focus

| Component | Role |
| --- | --- |
| Hermes Agent | Agent orchestration, tool execution, and session continuity |
| oMLX | Local model-serving layer |
| Qwen | Language model for agentic workflows |
| Apple Silicon / MLX | Hardware and inference foundation |

## Deployment principles

1. Select a model and quantization appropriate for available unified memory.
2. Serve it locally and verify the agent is using the intended inference endpoint.
3. Tune context windows, output limits, and compression against memory pressure.
4. Validate agent execution, context recovery, and session persistence.
5. Limit network exposure, keep credentials out of source control, and restrict tool permissions to authorized tasks.

## Evaluation checklist

- Model routing and unexpected fallback behavior
- Memory pressure and response stability
- Context compression and long-running sessions
- Session recovery and successful tool execution
- Local service availability and failure handling

## Scope

A public overview of a personal infrastructure experiment. This repository does not contain machine-specific configuration, credentials, private logs, model weights, or unverified benchmark claims.

---

<div align="center">
<sub>Maintained by <a href="https://github.com/markpedong">Mark Pedong</a>.</sub>
</div>
