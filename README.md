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

- Set up a dedicated Python virtual environment and attempted to install ModelAudit for pre-import inspection of model files.
- Downloaded a quantised 9B GGUF model separately from the inference runtime.
- Configured Ollama to store model data on a secondary drive, bind to IPv4 loopback, and disable its cloud features.
- Successfully imported the model and connected Open WebUI to the local runtime.
- Configured DDGS web search without an API key.
- Monitored GPU utilisation and dedicated graphics memory with Windows Task Manager.

The model was successfully loaded and generated local responses. No model weights, chat transcripts or personal filesystem paths are included here.

## Security considerations

| Control | Purpose | Status |
|---|---|---|
| Loopback binding | Reduce exposure of the inference endpoint | Configured; listening-address verification should be recorded |
| Cloud features disabled | Limit dependency on hosted inference | Configured |
| Model file inspection | Identify potential supply-chain risks | Scanner installation encountered antivirus scrutiny; final scan outcome not documented |
| SHA-256 verification | Compare model integrity against an independently trusted digest | Planned; import hashes alone do not prove authenticity |
| Outbound firewall rules | Limit unnecessary runtime network connections | Recommended; enforcement not independently verified |
| Tool permissions | Avoid unrestricted terminal and filesystem actions | Keep restricted; verify permissions before enabling integrations |
| Search privacy | Avoid submitting secrets or sensitive logs to external services | Operational precaution |

A model scanner is not a sandbox and a clean scan would not rule out malicious behaviour or model errors. Local inference does not guarantee that an online search interface is private.

## Troubleshooting and observations

| Challenge | Investigation / action | Outcome |
|---|---|---|
| Python package installation failed with insufficient storage | Identified critically low system-drive free space; freed capacity before retrying | Storage bottleneck addressed |
| Antivirus inspection of a Python launcher | Treated warning as unresolved rather than automatically excluding the executable | Supply-chain verification remains a follow-up item |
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

- Record successful model integrity and security-scan results where available.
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
