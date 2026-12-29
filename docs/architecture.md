# System Architecture

## 1. Overview

The Local AI Agent Infrastructure is composed of three primary layers:

1. **Inference Layer:** Hosts and executes the language model locally.
2. **Agent Layer:** Provides agent orchestration and external tool integrations.
3. **Networking Layer:** Enables private remote access from authorized devices.

The infrastructure runs primarily on a Gigabyte AERO X16 AI laptop running Windows 11.

## 2. Hardware Architecture

### Host System

| Component | Specification |
|---|---|
| Laptop | Gigabyte AERO X16 AI |
| CPU | AMD Ryzen AI 7 350 |
| Dedicated GPU | NVIDIA RTX 5060 Laptop GPU |
| VRAM | 8 GB |
| RAM | 32 GB |
| Storage | 1 TB SSD |
| Operating System | Windows 11 |

The CPU and dedicated GPU participate in local inference through Ollama's hybrid CPU/GPU execution.

## 3. Inference Layer

### Ollama

Ollama is responsible for hosting and executing the language model locally.

It exposes an API that allows other applications to communicate with the model.

Configuration:

```text
API: OpenAI-compatible
Host: 127.0.0.1
Port: 11434
Endpoint: /v1
```

### Qwen 3.5 9B

The selected model is Qwen 3.5 9B.

The model is loaded through Ollama and performs inference using the available CPU and NVIDIA GPU resources.

The inference configuration was adjusted to utilize NVIDIA CUDA acceleration.

The actual CPU/GPU allocation depends on the workload and available memory.

## 4. Agent Layer

### Hermes Desktop

Hermes acts as the agent framework between the user, the locally hosted model, and external tools.

It connects to Ollama through its OpenAI-compatible API.

The configured provider is:

```text
Provider: Ollama Local
Provider ID: ollama-local
Model: qwen3.5:9b
API Mode: Chat Completions
Endpoint: http://127.0.0.1:11434/v1
```

Hermes provides the agent functionality while Ollama handles model inference.

### External Tool Integrations

Hermes can connect the agent to external services through supported integrations.

Gmail was successfully tested as one of these integrations.

External services are not hosted locally by Ollama. They are accessed through the relevant integration and authentication mechanisms.

## 5. Remote Access Layer

### Hermes Web Access

Hermes Web Access provides the web interface used to interact with the local agent.

The configured local service runs on:

```text
127.0.0.1:9120
```

### Tailscale

Tailscale provides private connectivity between the Windows laptop and the iPhone.

Both devices are members of the same tailnet.

### Tailscale Serve

Tailscale Serve provides an HTTPS endpoint that forwards requests to the local Hermes Web Access service.

The forwarding configuration is:

```text
HTTPS Tailscale endpoint
        |
        v
http://127.0.0.1:9120
```

The service is configured for tailnet-only access.

Tailscale Funnel is not used.

## 6. Request Flow

When accessing Hermes remotely, the communication path is:

1. The user opens Hermes through Safari or Hermes Mobile on the iPhone.
2. The request travels through the private Tailscale network.
3. Tailscale Serve forwards the HTTPS request to the Windows laptop.
4. The request reaches Hermes Web Access on port 9120.
5. Hermes processes the interaction and uses the configured local model.
6. Hermes communicates with Ollama through the local OpenAI-compatible API.
7. Ollama executes inference using Qwen 3.5 9B.
8. The response returns through Hermes and the private connection to the iPhone.

When a tool integration is needed, Hermes can also communicate with the relevant external service, such as Gmail.

## 7. Component Responsibilities

| Component | Responsibility |
|---|---|
| Windows 11 | Host operating system |
| AMD CPU | CPU-side inference and general processing |
| NVIDIA RTX 5060 | GPU-accelerated inference |
| Ollama | Local model hosting and inference |
| Qwen 3.5 9B | Language generation and reasoning |
| Hermes Desktop | Agent orchestration and tool integration |
| Hermes Web Access | Remote web interface |
| Tailscale | Private device connectivity |
| Tailscale Serve | HTTPS reverse proxy |
| iPhone | Remote client |

## 8. Architectural Design Decisions

### Local inference

Running the model locally provides an alternative to relying entirely on cloud-hosted inference.

### Hybrid CPU/GPU execution

The system uses both CPU and GPU resources to accommodate the model and its context within the available hardware.

### OpenAI-compatible API

Using the OpenAI-compatible interface allows Hermes to communicate with the local Ollama instance through a supported API format.

### Private remote access

Tailscale Serve was selected to provide remote access without intentionally exposing the Hermes service publicly.

### Separation of responsibilities

The architecture separates inference, agent orchestration, and networking.

This makes it easier to troubleshoot individual components and replace or modify them independently.

## 9. Architecture Diagram

See the architecture diagram in the project README or the repository's `Detailed_Structure.png` directory.
