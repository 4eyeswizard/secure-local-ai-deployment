# Local AI deployment: privacy, security and reliability

**Date:** 13–14 December 2026  
**Environment:** Windows desktop | Ryzen 5 5600X | 32 GB RAM | NVIDIA RTX 3070 Ti (8 GB VRAM)  
**Status:** Working local chat prototype; web-grounded answer reliability requires further validation.

## Objective

Deploy a self-hosted AI study assistant with local inference, controlled access to public documentation, and minimal dependence on cloud AI services. The project explores model supply-chain risk, network exposure, resource management and troubleshooting.

## Architecture

```mermaid
flowchart LR
    U[User] --> W[Open WebUI]
    W -->|Local HTTP loopback| O[Ollama]
    O --> M[Local GGUF model]
    W -->|Optional public search| S[DDGS search provider]
    S --> W
```

The inference service is configured for loopback access. Web research is handled separately by the interface; search queries and webpage requests can leave the machine, so the installation is not fully offline or anonymous.

## Implementation

- Set up a dedicated Python virtual environment for ModelAudit and scanned the downloaded GGUF file in quarantine before importing it into Ollama.
- Downloaded a quantised 9B GGUF model separately from the inference runtime.
- Configured Ollama to store model data on a secondary drive, bind to IPv4 loopback, and disable its cloud features.
- Successfully imported the model and connected Open WebUI to the local runtime.
- Configured DDGS web search without an API key.
- Monitored GPU utilisation and dedicated graphics memory with Windows Task Manager.

The model was successfully loaded and generated local responses. No model weights, private chat histories or personal user-profile paths are included here. Selected non-sensitive demonstration outputs are shown below.

## Security considerations

| Control | Purpose | Status |
|---|---|---|
| Loopback binding | Reduce exposure of the inference endpoint | Configured; listening-address verification should be recorded |
| Cloud features disabled | Limit dependency on hosted inference | Configured |
| Model file inspection | Identify potential supply-chain risks | Completed one GGUF scan; 5 checks passed, 0 failed; no issues detected by the scanner |
| SHA-256 verification | Compare model integrity against an independently trusted digest | Planned; import hashes alone do not prove authenticity |
| Outbound firewall rules | Limit unnecessary runtime network connections | Recommended; enforcement not independently verified |
| Tool permissions | Avoid unrestricted terminal and filesystem actions | Keep restricted; verify permissions before enabling integrations |
| Search privacy | Avoid submitting secrets or sensitive logs to external services | Operational precaution |

A model scanner is not a sandbox: the observed clean scan is limited to the tool’s checks and does not establish authenticity, absence of malicious behaviour, or model accuracy. Local inference does not guarantee that an online search interface is private.

## Deployment evidence

These are cropped screenshots from the actual Windows home lab. Personal profile details, unrelated desktop content and image metadata have been removed. Only selected non-sensitive demonstration content is shown.

### 1. ModelAudit pre-import security scan

![ModelAudit GGUF scan summary showing five passed checks and no detected security issues](evidence/modelaudit-scan-summary.png)

The downloaded GGUF was scanned in a dedicated quarantine directory before being moved into the model directory for import. ModelAudit reported:

| Scan metric | Observed result |
|---|---|
| Files scanned | 1 GGUF |
| Reported file size | 5.24 GB |
| Scan duration | 20.96 seconds |
| Security checks | 5 passed, 0 failed |
| Findings | No security issues detected |

The screenshot records the completed scan and its reported results. It does **not** prove that the model is safe or authentic, nor does the cloud login status establish that no network requests occurred. The scan summary has been cropped to show the relevant evidence without filesystem paths or unrelated commands.

### 2. Ollama command-line inference

![Ollama CLI generating a TCP versus UDP explanation](evidence/ollama-cli-response.png)

A benign networking study question produced a text response through the command-line interface. This documents local chat functionality; it does not independently verify network isolation or answer accuracy.

### 3. Open WebUI with web retrieval

![Open WebUI showing a response with nine retrieved sources](evidence/webui-retrieval-demo.png)

Open WebUI displays a study-related career question, a generated response and nine retrieved sources. This demonstrates the retrieval interface in use, not that every cited claim is correct. Source quality and freshness remain part of the validation work.

## Troubleshooting and observations

| Challenge | Investigation / action | Outcome |
|---|---|---|
| Python package installation failed with insufficient storage | Identified critically low system-drive free space; freed capacity before retrying | Storage bottleneck addressed |
| Antivirus inspection of a Python launcher | Treated warning as unresolved rather than automatically excluding the executable | Model file scan subsequently completed; the earlier launcher warning and provenance verification remain separate considerations |
| Imported model used a minimal conversation template | Inspected generated configuration | Template compatibility remains unverified |
| Request exceeded 4,096-token context window | Increased context to 8,192 and observed VRAM use | Larger requests could be processed; GPU memory approached capacity |
| Interface produced tool activity without a final response | Isolated tool-calling behaviour using a simpler chat configuration | Local text responses became available |
| Search results produced repetitive reasoning | Tested less complex interaction settings | A short response became much faster, but accuracy remained inconsistent |
| Current software release question returned stale or unsupported claims | Compared the answer and cited page against authoritative documentation | Demonstrated that real citations and low latency do not guarantee factual accuracy |

## Key lessons

- Loopback HTTP differs from unencrypted traffic crossing a network, but local processes still require appropriate access controls.
- GPU utilisation and GPU memory consumption are separate metrics.
- Context windows include retrieved documents, previous messages and generated tokens; more context consumes additional resources.
- Model/runtime compatibility and conversation formatting can matter as much as model size.
- External search is retrieval, not permanent model training.
- A reliable AI assistant needs source validation, not merely an answer with a citation.

## Follow-up work

- Verify the model’s integrity against an independently trusted SHA-256 digest and retain the full scanner report privately.
- Verify effective listening addresses, firewall enforcement and actual network traffic.
- Compare an official reference model against the same benign factual questions and source excerpts.
- Establish an accuracy test set for technical explanations and public documentation queries.
- Confirm offline chat operation independently of web search.

This is an educational home-lab experiment, not a production security deployment. The unresolved retrieval and factual accuracy issues are intentionally documented rather than represented as solved.

## References

- [Ollama documentation](https://docs.ollama.com/)
- [Open WebUI documentation](https://docs.openwebui.com/)
- [ModelAudit](https://github.com/promptfoo/modelaudit)
- [Microsoft Sysinternals TCPView](https://learn.microsoft.com/en-us/sysinternals/downloads/tcpview)
