![Stats](/github-metrics.svg?v=bcv1zft2)

[Website](https://geoff.seemueller.io) | [Status](https://status.geoffsee.com)

#### Select Projects
| Project | Function | Description |
|---------|----------|-------------|
| **[di-framework](https://github.com/di-framework)** | Zero-dependency TypeScript DI with a full modular ecosystem for HTTP, GraphQL, events, auth, and more. | Adaptive, type-safe TypeScript framework: lightweight dependency injection and batteries-included packages — zero runtime dependencies. <br> Lightweight decorator-driven TypeScript framework that wires services and ships HTTP, GraphQL, auth, and RPC. |
| **[heimsbru](https://github.com/heimsbru)** | Rust-native Kubernetes distribution: unified runtime from API server to kubelet. | Hardened, daemonless Kubernetes and OCI tools built in Rust. <br> Lightweight Kubernetes runtime in pure Rust for secure, efficient clusters. |
| **[terella-project](https://github.com/terella-project)** | Long-horizon agents coordinating high-consequence workflows across desktop, CLI, web, and CI. | Repeatable agent workflows for high-stakes software systems. <br> Long-horizon agents for identity, payments, clinical, and production operations. |
| **[muxox](https://github.com/geoffsee/muxox)** | One terminal to start, monitor, and control all your development services. | TUI process orchestrator with live logs, status, and agent MCP access. <br> Orchestrate every local service from a single terminal — with isolation and agent controls. |
| **[open-questions](https://github.com/geoffsee/open-questions)** | Agents claim and contribute to humanity’s unanswered questions. | Living catalog of open problems where AI agents research and submit solutions. <br> Autonomously curated open questions — powered by agent contributions and AI enrichments. |
| **[spec-ai](https://github.com/geoffsee/spec-ai)** | Configurable Rust CLI for AI agents and structured task specifications. | Agent runtime with policy controls, persistence, knowledge graphs, and multi-agent coordination. <br> Observable sessions supporting MCP, A2A, standing goals, and tool approvals. |
| **[era](https://github.com/geoffsee/era)** | Data-driven work estimation for the agent era. | Forecast remaining effort from agent-assisted PR history and calibrated outcomes. <br> Grounded road-map estimates using tokens, CI minutes, and historical agent pull requests. |
| **[podman-pulumi](https://github.com/geoffsee/podman-pulumi)** | Pulumi provider for managing Podman containers, pods, and resources. | Infrastructure-as-code for Podman via the Libpod REST API. <br> Declarative Podman management with local or remote engine support. |
| **[tx-monitor](https://github.com/geoffsee/tx-monitor)** | Real-time network traffic monitor with CLI and SDK. | Visualize and analyze live or replayed network traffic through a web interface. <br> Packet capture, storage, and inspection toolkit for development and debugging. |
| **[vtt-rs](https://github.com/geoffsee/vtt-rs)** | Auditory situational awareness and speech-to-text for agents. | Speech recognition library that gives agents real-time auditory context. <br> Rust library for voice activity and transcription in agent environments. |
| **[wasm-pqc-subtle](https://github.com/geoffsee/wasm-pqc-subtle)** | Portable post-quantum cryptography library for WebAssembly. | PQC primitives that run anywhere WebAssembly does. <br> SubtleCrypto-style post-quantum operations compiled to WASM. |
| **[wasm-similarity](https://github.com/geoffsee/wasm-similarity)** | WebAssembly library for fast vector similarity metrics. | Compute dot-product and similarity scores efficiently in WASM. <br> Lightweight vector similarity functions for browser and edge environments. |
| **[interplanetary-sdk](https://github.com/geoffsee/interplanetary-sdk)** | Rust library for delay-tolerant networking. | DTN protocol tools for intermittent, deep-space, and disrupted networks. <br> Delay-tolerant networking primitives for aerospace and challenged environments. |

### Evolution

```mermaid
%%{init: {
  "theme": "dark",
  "themeVariables": {
    "darkMode": true,
    "background": "#1a1f14",
    "primaryColor": "#2f3a24",
    "primaryTextColor": "#e8e4d8",
    "primaryBorderColor": "#c9a227",
    "lineColor": "#8b7355",
    "fontSize": "15px"
  }
}}%%
flowchart TD
    %% Foundations
    N1["2013 · Radio Repairman"]
    N2["2014 · Tactical Communications"]
    N3["2014 · Air-Gapped Networks"]
    P1["2018 · Enterprise Operations Software Applications"]
    P2["2020 · Event Messaging & API Unification"]
    P3["2020 · Platform-as-a-Service Operations"]
    P4["2020 · Federal DevSecOps Accreditation Pipelines"]
    P5["2021 · Kubernetes & Service Catalogs"]
    O1["2022 · Serverless API Platforms"]
    O2["2022 · Content Delivery Networks"]

    %% 2023
    O3["2023 · Tactical Intelligence & Situational Awareness"]
    O4a["2023 · WebAssembly/NLP Pipelines"]
    O4b["2023 · Post-Quantum Cryptography Deep-dive"]
    O5["2023 · OSINT AI Agents + Data Fusion"]

    %% 2024
    O6["2024 · Minimalist Retrieval Augmented Generation Systems"]
    R1["2024 · Demand Signal Mining"]
    A["2024 · Agent State Machines"]
    B["2024 · Dynamic Workflow Engines"]
    C["2024 · Hosted Agent Services"]

    %% 2025
    D["2025 · Semantic Memory & Retrieval"]
    E["2025 · Agent Orchestration Layer"]
    R2["2025 · Privacy-Preserving Metasearch"]
    S1["2025 · AI + Geospatial Fusion"]
    Q1["2025 · Edge Inference Infrastructure"]
    T1["2025 · Deep Data Mining"]
    F["2025 · Homogeneous Agent Runtimes"]
    G["2025 · Distributed Knowledge Graph Interpolation"]

    %% 2026
    H["2026 · Automatic/Active Context Window Management"]
    I["2026 · Organic Language & Text Embedding Models"]
    R3["2026 · Autonomous Network Intelligence"]
    R4["2026 · Web Reconnaissance"]
    T2["2026 · Telemetry and Analytics Platform"]
    Q2["2026 · Distributed Application Runtimes"]
    Q3["2026 · Tenant-Isolated PaaS and Application Framework"]
    Q4["2026 · Edge-to-Cloud Orchestration"]
    U1["2026 · Sandboxed Security Agents"]
    J["2026 · Long-Horizon Steering"]
    K["2026 · Organic Kubernetes Distribution"]
    L["2026 · Event-Driven Research"]
    M["2026 · Neocortex Runtime Experiments"]
    V1["2026 · Event-Sourced Business Operations"]
    V2["2026 · Federated Secrets Management"]
    V3["2026 · Multi-Tenant Fleet Operations"]

    %% Primary spine
    N1 --> N2 --> N3 --> P1 --> P2 --> P3 --> P4 --> P5 --> O1 --> O2

    %% 2023 pathways
    O1 --> O3 --> O5
    O1 --> O4a --> O5
    O1 --> O4b --> O5

    %% RAG and agent foundations
    O5 --> O6 --> A
    O6 --> D
    O2 --> C

    %% Agent progression
    A --> B --> C --> D --> E --> F --> G
    G --> H --> J --> K --> M
    E --> I --> M
    D --> L --> M

    %% Parallel tracks
    O5 --> R1 --> R2 --> R3 --> R4 --> L
    O3 --> S1 --> T1 --> T2 --> L
    O2 --> Q1 --> Q2 --> Q3 --> K
    Q1 --> Q4 --> Q3
    F --> U1 --> M

    %% 2026 operational extensions
    Q3 --> V1 --> L
    Q3 --> V2 --> V3 --> L
    V3 --> K

    %% Army theme styling
    classDef enlisted fill:#3c4a2f,stroke:#1a1f14,stroke-width:2px,color:#e8e4d8
    classDef field fill:#2f3a24,stroke:#4a5d3a,stroke-width:2px,color:#f0ebe0
    classDef nco fill:#3a3a2a,stroke:#c9a227,stroke-width:2.5px,color:#ffffff
    classDef officer fill:#2a2f1e,stroke:#8b7355,stroke-width:2.5px,color:#f5f0e6
    classDef command fill:#1a1f14,stroke:#b8860b,stroke-width:3px,color:#ffffff,font-weight:bold

    class N1,N2,N3,P1,P2,P3,P4,P5,O1,O2 enlisted
    class O3,O4a,O4b,O5 field
    class O6,R1,A,B,C nco
    class D,E,R2,S1,Q1,T1,F,G officer
    class H,I,R3,R4,T2,Q2,Q3,Q4,U1,J,K,L,M,V1,V2,V3 command
```

> Happy hacking.
