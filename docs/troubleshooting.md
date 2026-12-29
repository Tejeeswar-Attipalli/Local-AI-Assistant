# Troubleshooting and Optimization

This document records the main technical challenges encountered while deploying the local AI infrastructure, the diagnostic steps taken, and the solutions implemented.

## 1. NVIDIA GPU Not Being Utilized

### Problem

During the initial deployment, Ollama was running the Qwen 3.5 9B model primarily on the CPU instead of utilizing the dedicated NVIDIA RTX 5060.

The system also detected the integrated AMD Radeon GPU, which complicated the initial GPU troubleshooting process.

Initial monitoring showed:

```text
100% CPU
```

The NVIDIA GPU was not receiving the expected inference workload.

### Diagnosis

Several checks were performed:

**Verify NVIDIA GPU detection:**

```powershell
nvidia-smi -L
```

This confirmed that the NVIDIA RTX 5060 Laptop GPU was detected by the system.

**Inspect Ollama model allocation:**

```powershell
ollama ps
```

The initial output indicated CPU-only execution.

**Inspect Ollama logs:**

The logs indicated that the integrated GPU was being dropped from consideration:

```text
dropping integrated GPU; to enable, set OLLAMA_IGPU_ENABLE=1
```

The investigation also identified CPU inference backend selection.

### Solution

The CUDA 13 backend was explicitly selected through an environment variable.

```powershell
OLLAMA_LLM_LIBRARY=cuda_v13
```

This was configured as a persistent Windows user environment variable.

The Ollama application was then completely restarted to ensure the new environment configuration was applied.

### Verification

The model was launched again and its allocation was checked:

```powershell
ollama run qwen3.5:9b
```

```powershell
ollama ps
```

A subsequent test showed:

```text
100% GPU
```

This confirmed that the NVIDIA GPU acceleration issue had been resolved.

---

## 2. Context Window and Request Size Errors

### Problem

After connecting the model to Hermes, requests began failing because the requested conversation context exceeded the context capacity being used by the running Ollama model.

Hermes initially advertised a much larger context window than the actual context allocated by Ollama.

This caused request-size errors and prevented some longer conversations from being processed.

### Diagnosis

The issue involved two separate configurations:

1. Ollama's context allocation.
2. Hermes' configured model context window.

Changing only one configuration did not necessarily synchronize the two.

### Solution

The Ollama context environment variable was configured:

```powershell
OLLAMA_CONTEXT_LENGTH=65536
```

This was stored as a persistent Windows user environment variable.

The Hermes model configuration was also adjusted:

```text
Main model context window override: 32768
```

The intention was to keep Hermes' advertised context aligned with the context allocation observed during testing.

### Verification

The running model was inspected using:

```powershell
ollama ps
```

A later successful configuration reported:

```text
CONTEXT: 32768
```

The model was subsequently able to process the tested Hermes requests.

### Observation

The configured Ollama environment variable and the context reported by the running model were not necessarily identical.

The observed runtime allocation was 32,768 tokens, so that is the value used when documenting the verified configuration.

---

## 3. CPU and GPU Resource Allocation

### Problem

After enabling CUDA acceleration, the model needed to be tested under a larger context configuration.

The goal was to use the dedicated GPU effectively while keeping the model within the laptop's available hardware memory.

The RTX 5060 Laptop GPU has 8 GB of VRAM.

### Diagnosis

Ollama's process monitoring was used to observe model allocation:

```powershell
ollama ps
```

The output provides information about:
- Model memory allocation.
- CPU/GPU allocation.
- Context size.

### Results

During one successful test, the following allocation was observed:

| Metric | Observed value |
|---|---:|
| Model | Qwen 3.5 9B |
| Memory allocation | 7.4 GB |
| CPU allocation | 24% |
| GPU allocation | 76% |
| Context | 32,768 tokens |

An earlier test also showed 100% GPU allocation at a smaller 4,096-token context.

### Outcome

The final tested configuration successfully used hybrid CPU/GPU inference.

This was a practical way to utilize the available hardware rather than relying entirely on CPU execution.

These figures represent observed configurations, not guaranteed allocation percentages for every workload.

---

## 4. Connecting Ollama to Hermes

### Problem

The locally hosted Qwen model needed to be accessible through Hermes so that it could function as the inference backend for an AI agent.

### Solution

A custom OpenAI-compatible provider was configured in Hermes Desktop.

The provider used the following settings:

| Setting | Configuration |
|---|---|
| Provider | Ollama Local |
| Provider ID | ollama-local |
| API mode | Chat Completions |
| Endpoint | `http://127.0.0.1:11434/v1` |
| Model | qwen3.5:9b |

The API key was left blank for this local configuration.

### Verification

Hermes successfully connected to the local Ollama instance and processed requests using Qwen.

This established communication between the agent framework and the locally hosted inference server.

---

## 5. Remote Access Through Tailscale

### Objective

The locally hosted Hermes instance needed to be accessible from an iPhone without publicly exposing the laptop's local service.

### Solution

Tailscale was installed on both Windows and iOS.

Both devices were connected to the same tailnet.

Tailscale Serve was configured to forward HTTPS traffic to the Hermes Web Access service running locally on port 9120.

Command used:

```powershell
tailscale serve --bg 9120
```

The local destination was:

```text
http://127.0.0.1:9120
```

### Verification

The configuration was checked using:

```powershell
tailscale serve status
```

The expected configuration included:

```text
(tailnet only)
|-- / proxy http://127.0.0.1:9120
```

The Hermes interface was successfully accessed from Safari on the iPhone.

Tailscale Funnel was reset and left unconfigured.

### Outcome

Private remote access was established without intentionally exposing Hermes to the public internet.

---

## 6. Diagnostic Commands Reference

The following commands were useful throughout the deployment.

### NVIDIA GPU detection

```powershell
nvidia-smi
```

### List detected NVIDIA GPUs

```powershell
nvidia-smi -L
```

### Check Ollama model allocation

```powershell
ollama ps
```

### Check installed Ollama version

```powershell
ollama --version
```

### Check persistent Ollama environment variables

```powershell
[Environment]::GetEnvironmentVariable("OLLAMA_LLM_LIBRARY", "User")

[Environment]::GetEnvironmentVariable("OLLAMA_CONTEXT_LENGTH", "User")
```

### Check Tailscale connection

```powershell
tailscale status
```

### Check private Serve configuration

```powershell
tailscale serve status
```

### Check Funnel configuration

```powershell
tailscale funnel status
```

---

## 7. Final Observations

The most important troubleshooting lesson from this deployment was that successful local LLM inference depends on more than simply downloading a model.

The inference backend, GPU detection, available memory, context allocation, and agent configuration all affect the final system.

Monitoring actual runtime behavior was essential. Configuration values alone were not sufficient to establish whether the system was operating as intended.
