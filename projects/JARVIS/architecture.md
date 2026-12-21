# JARVIS - System Architecture

## Architecture Overview

JARVIS uses a modular Python architecture
that separates system operations, AI providers,
local memory, voice interaction, and security.

```mermaid
flowchart TD
    U[User] --> T[Terminal]
    U --> V[Vosk Voice Recognition]

    T --> J[JARVIS Core]
    V --> J

    J --> S[Skills Engine]
    J --> H[Hybrid AI Router]

    S --> D[Read-Only System Diagnostics]
    S --> A[Authorization Layer]
    A --> X[Approved System Operations]

    H --> P[Privacy Controls]

    P -->|Local processing| M[Local Memory Context]
    M --> UL[Ultron]
    M --> O[Ollama]

    P -->|External query eligible| C[User Confirmation]
    C -->|Denied| M
    C -->|Approved| Q[Local Quota Manager]
    Q --> G[Groq API]

    G -->|Service failure| M

    D --> R[Response]
    X --> R
    O --> R
    UL -->|Direct memory response when applicable| R
    G --> R

    R --> T
    R -->|Optional voice output| PI[Piper TTS]
```

## System Diagnostics

- CPU and RAM monitoring
- Storage information
- Temperature monitoring
- Process diagnostics
- Network inspection
- Linux service status

## Security Design

Sensitive operations require authorization.

External AI requests pass through privacy controls,
user confirmation, and local request limits.

Detected private information stays on the local
processing path. Local memory context is not
included in Groq requests.

These mechanisms reduce risk but are not
a complete security boundary.

## Development Workflow

```mermaid
flowchart LR
    A[Development Branch] --> B[Local Pre-commit]
    B --> C[Pull Request]
    C --> D[GitHub Actions]
    D --> E[Security and Quality Validation]
    E -->|Passed| F[Main Branch]
    E -->|Failed| G[Corrections]
    G --> A
```

Integration into main is performed after
successful checks. Mandatory remote branch
protection is not enabled in the private repository.
