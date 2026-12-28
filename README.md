# Local AI Agent Infrastructure

A self-hosted AI assistant built on Windows using Ollama, NVIDIA CUDA, Qwen, and Hermes Agent, with secure remote access through Tailscale.

This project documents the deployment, configuration, optimization, and troubleshooting of a local AI system running on consumer laptop hardware.

The goal was to run an open-weight language model locally, connect it to an AI agent framework, integrate external tools, and access the assistant remotely from an iPhone without exposing the local service publicly.

---

## 1. Hardware and Environment

### Hardware

| Component | Specification |
|---|---|
| Laptop | Gigabyte AERO X16 AI |
| CPU | AMD Ryzen AI 7 350 |
| Dedicated GPU | NVIDIA GeForce RTX 5060 Laptop GPU |
| GPU VRAM | 8 GB |
| Integrated GPU | AMD Radeon Graphics |
| System RAM | 32 GB |
| Storage | 1 TB SSD |
| Operating System | Windows 11 |

### Software Stack

| Software | Purpose |
|---|---|
| Ollama | Local LLM inference |
| Qwen 3.5 9B | Local language model |
| NVIDIA CUDA 13 | GPU acceleration |
| Hermes Desktop | AI agent framework |
| Tailscale | Private networking |
| Tailscale Serve | Secure remote access |
| PowerShell | Windows configuration and troubleshooting |

---

## 2. System Architecture

The system consists of three main layers:

1. **Inference layer:** Ollama runs Qwen locally, using the laptop's CPU and NVIDIA GPU.
2. **Agent layer:** Hermes connects to Ollama through its OpenAI-compatible API and provides agent functionality and external tool integrations.
3. **Remote access layer:** Tailscale provides private connectivity between the Windows laptop and iPhone.

### Architecture Diagram

```mermaid
flowchart TB
    subgraph Laptop["Gigabyte AERO X16 AI - Windows 11"]
        subgraph Inference["Inference Layer"]
            Ollama["Ollama"]
            Qwen["Qwen 3.5 9B"]
            CPU["AMD Ryzen AI 7 350"]
            GPU["NVIDIA RTX 5060 8GB"]
            Ollama --> Qwen
            Qwen --> CPU
            Qwen --> GPU
        end

        subgraph Agent["Agent Layer"]
            Hermes["Hermes Desktop"]
            Tools["External Tool Integrations"]
            Hermes --> Tools
        end

        Qwen <-->|"OpenAI-compatible API"| Hermes
    end

    subgraph Network["Private Network"]
        TS["Tailscale Serve"]
    end

    Phone["iPhone / Hermes Mobile"]

    Hermes --> TS
    TS <-->|"HTTPS - tailnet only"| Phone
```

---

## 3. Implementation and Configuration

### Phase 1: Deploying the Local Language Model

Installed Ollama on Windows and downloaded the Qwen 3.5 9B model.

Initial objective:
- Run the model locally.
- Utilize the NVIDIA RTX 5060 for inference acceleration.
- Avoid relying entirely on CPU inference.

The model was initially running primarily on the CPU rather than the intended dedicated NVIDIA GPU.

### Phase 2: Troubleshooting NVIDIA GPU Acceleration

**Problem:**

Ollama initially failed to utilize the NVIDIA RTX 5060 as intended.

The system was relying on CPU computation, and the integrated AMD GPU was also being detected and considered during troubleshooting.

**Investigation:**

- Inspected GPU availability using `nvidia-smi`.
- Checked Ollama's GPU allocation using `ollama ps`.
- Examined Ollama logs to investigate GPU detection.
- Identified the CUDA backend selection as an issue.

**Solution:**

Configured a Windows environment variable:

```powershell
OLLAMA_LLM_LIBRARY=cuda_v13
```

This explicitly selected Ollama's CUDA 13 inference backend.

The variable was configured at the Windows user environment level so it would persist across restarts.

**Result:**

Ollama successfully began utilizing the NVIDIA RTX 5060 for model inference.

This resolved the initial CPU-only inference problem.

### Phase 3: Context Window Optimization

**Problem:**

The model's context configuration was not aligned with the available hardware and Hermes' advertised context window.

This resulted in oversized requests and context-related errors.

**Configuration changes:**

Ollama context environment variable:

```powershell
OLLAMA_CONTEXT_LENGTH=65536
```

Hermes model configuration:

- Main model context window override: 32768 tokens.

The Hermes override was configured to reflect the context size observed during subsequent testing.

**Important observation:**

The final observed `ollama ps` output reported a context allocation of 32,768 tokens.

The environment variable configuration and the actual context reported by the running model were not necessarily identical.

This distinction is important when troubleshooting context-window errors.

### Phase 4: CPU and GPU Allocation Optimization

After enabling CUDA, the model was successfully using the dedicated GPU, but the goal was to find an effective balance between CPU and GPU resource utilization.

The system was monitored using:

```powershell
ollama ps
```

A successful later test showed approximately:

| Resource | Allocation |
|---|---:|
| CPU | 24% |
| GPU | 76% |
| Model memory allocation | 7.4 GB |
| Context | 32,768 tokens |

This demonstrated successful hybrid CPU/GPU execution and improved efficient battery consumption.

**Outcome:**

- NVIDIA GPU acceleration was working.
- CPU and GPU were both participating in inference.
- The configuration utilized the available hardware more effectively than the initial CPU-only setup.

The final allocation was a working configuration, not a universal performance optimum. Actual performance depends on context length, workload, and available memory.

### Phase 5: Connecting Ollama to Hermes Desktop

Once local inference was working, the next objective was to turn the model into a usable AI assistant.

Configured a custom OpenAI-compatible provider in Hermes Desktop.

**Provider configuration:**

| Setting | Value |
|---|---|
| Provider name | Ollama Local |
| Provider ID | ollama-local |
| API mode | Chat Completions |
| Endpoint | `http://127.0.0.1:11434/v1` |
| Model | `qwen3.5:9b` |
| API key | Not required for this local configuration |

The model was successfully connected to Hermes.

This allowed Hermes to use the locally hosted Qwen model as its inference backend rather than depending on a cloud-hosted model for that configuration.

### Phase 6: External Tool Integrations

After establishing the local model connection, external tool integrations were configured within Hermes.

One successfully tested integration was Gmail.

The local agent was able to read an email and identify its relative importance.

This expanded the system beyond basic text generation into an agent capable of interacting with external services.

**Key distinction:**

Ollama handles model inference, while Hermes provides the agent functionality and tool integration.

### Phase 7: Remote Access Through Tailscale

The final objective was to access the locally hosted Hermes instance from an iPhone.

Rather than publicly exposing the local service, Tailscale was selected for private network connectivity.

**Configuration:**

- Installed Tailscale on Windows and iPhone.
- Connected both devices to the same tailnet.
- Configured Tailscale Serve to forward HTTPS traffic to Hermes' local Web Access service.

Command used:

```powershell
tailscale serve --bg 9120
```

The local destination was:

```text
http://127.0.0.1:9120
```

Tailscale provided an HTTPS hostname accessible to authorized devices within the tailnet.

**Security decision:**

Tailscale Serve was used instead of Tailscale Funnel.

- Serve restricts access to the tailnet.
- Funnel can expose a service publicly.
- Funnel was reset and left unconfigured.

**Final result:**

Hermes Web Access was successfully configured with the Tailscale HTTPS address.

The Hermes interface loaded successfully in Safari on the iPhone.

The Hermes Mobile app was subsequently connected to the self-hosted server.

---

## 4. Major Challenges and Solutions

| Challenge | Resolution |
|---|---|
| Ollama initially relied on CPU inference | Explicitly selected the CUDA 13 backend |
| Integrated GPU detection complicated GPU troubleshooting | Identified the NVIDIA CUDA backend as the intended inference path |
| Context-window mismatch | Adjusted Ollama and Hermes context configuration |
| Limited dedicated GPU memory | Tested hybrid CPU/GPU allocation |
| Local model needed an agent interface | Connected Ollama to Hermes using its OpenAI-compatible API |
| Agent needed external capabilities | Configured and tested external tool integrations |
| Needed access from iPhone | Configured Tailscale Serve |
| Needed private rather than public remote access | Used tailnet-only Serve instead of Funnel |

---

## 5. Security Considerations

Because this system can interact with external services and access personal information, security was an important part of the deployment.

Security decisions included:

- Using Tailscale Serve for private remote connectivity.
- Avoiding public exposure through Tailscale Funnel.
- Keeping authentication credentials and API tokens out of source control.
- Avoiding the publication of private network identifiers.
- Keeping sensitive configuration files outside the repository.

Remote access should remain restricted to authorized devices.

---

## 6. Lessons Learned

This project provided practical experience with:

- Deploying locally hosted language models.
- Configuring NVIDIA CUDA acceleration on Windows.
- Troubleshooting GPU detection and inference allocation.
- Understanding context windows and memory limitations.
- Connecting local LLMs to agent frameworks.
- Integrating external services with AI agents.
- Configuring private HTTPS access.
- Using PowerShell for system administration.
- Balancing performance, hardware limitations, and security.

One of the biggest takeaways was that successfully running a local language model is only one part of building a useful AI system. The surrounding infrastructure, including model configuration, agent integration, networking, and security, is equally important.

---

## 7. Future Improvements

Potential improvements include:

- Creating automated startup and shutdown scripts.
- Measuring inference speed and token generation performance.
- Comparing CPU-only, GPU-only where supported, and hybrid inference.
- Benchmarking different context-window configurations.
- Monitoring GPU power consumption and laptop battery impact.
- Improving agent permissions and tool security.
- Documenting multi-account integrations.
- Exploring alternative local models.

---

## 8. Project Status

**Core deployment:** Successful

- [x] Local Qwen model deployed through Ollama.
- [x] NVIDIA CUDA acceleration configured.
- [x] CPU/GPU allocation tested.
- [x] Context configuration adjusted.
- [x] Ollama connected to Hermes Desktop.
- [x] External tool integration tested.
- [x] Tailscale configured on Windows and iPhone.
- [x] Private Tailscale Serve configured.
- [x] Hermes Web Access tested on iPhone Safari.
- [x] Hermes Mobile connection established.

**Project type:** Personal infrastructure and AI experimentation.

**Primary objective:** Building a locally hosted AI agent with GPU acceleration and secure remote access.
