<div align="center">

<img src="https://raw.githubusercontent.com/invarcore/.github/main/assets/invarcore-logo-with-text.jpg" width="220" alt="Invarcore Logo" style="border-radius: 12px;" />

# Invarcore
### Open-Source Research Organization — Deterministic Verification & Agentic Security

[![License](https://img.shields.io/badge/License-Apache%202.0%20%7C%20MIT-blue.svg)](https://github.com/invarcore)
[![Website](https://img.shields.io/badge/Website-invarcore.com-0284C7?logo=googlechrome&logoColor=white)](https://invarcore.com)
[![Scope](https://img.shields.io/badge/Focus-Non--Commercial%20Research-0EA5E9.svg)](https://invarcore.com)

<p align="center">
  <b>Invarcore</b> is a non-commercial open-source research organization studying deterministic verification, empirical protocol measurements, and lightweight runtime invariants for AI coding and retrieval workflows.
</p>

</div>

---

### Open-Source Tools

| Repository | What It Does | Status | Tech Stack |
| :--- | :--- | :--- | :--- |
| **[`knowledge-fabric`](https://github.com/invarcore/knowledge-fabric)** | MCP-native hybrid evidence retrieval (`pgvector` + BM25 RRF) with RFC 8785 evidence-contract verification and AST/polyglot security reranking (`CaseGuard`). | Active OSS | Python, PostgreSQL, `pgvector`, FastMCP |
| **[`unloop`](https://github.com/invarcore/unloop)** | Local terminal flight recorder, anti-oscillation loop watchdog, and replayable `.unloop` cassettes for AI agent runs. | Active OSS | Python, SQLite WAL, TUI |
| **[`canary-fabric`](https://github.com/invarcore/canary-fabric)** | Lightweight zero-width steganographic and lexical egress tripwires for raw retrieved chunk and tool-call leakage (out of scope for abstract paraphrasing). | Utility Library | Python, HMAC-SHA256, FastMCP |
| **[`cachealign`](https://github.com/invarcore/cachealign)** | Prefix canonicalization middleware (`RFC 8785` tool sorting, volatile tail migration) and longitudinal prompt-cache diagnostics. | Diagnostic Toolkit | Python, OpenAI / Anthropic / Gemini / NIM |
| **[`git-antique`](https://github.com/invarcore/git-antique)** | Python AST normalizer and diff partitioner separating cosmetic/structural edits (`AST-identical after normalization`) from logic changes. | Research Utility | Python, AST, Git CLI, RFC 8785 |

---

### Supporting Packages & Research Prototypes

| Repository | Description | Scope |
| :--- | :--- | :--- |
| **[`knowledge-fabric-enterprise-adapters`](https://github.com/invarcore/knowledge-fabric-enterprise-adapters)** | Connector adapters with credential redaction and `v2` length-prefixed HMAC-SHA256 approval verification helpers. | Companion package |
| **[`intent-fabric`](https://github.com/invarcore/intent-fabric)** | Research prototype exploring policy-gated action contracts, AST tool-implementation locks, and HMAC-SHA256 approval envelopes (not asymmetric non-repudiation). | Research prototype |

---

### Engineering Principles

1. **Deterministic & Offline-First Verification:** Unit and regression suites run offline with deterministic fixtures and property-based tests (`Hypothesis`), keeping live network probes opt-in.
2. **Fail-Closed Defaults:** Missing signing keys, malformed policy configs, and invalid signatures reject explicitly rather than falling back to insecure defaults.
3. **Honest Security Boundaries:** HMAC-SHA256 is described strictly as shared-key integrity and authenticity (never asymmetric non-repudiation), and empirical measurements are separated from synthetic simulations and single-run traces.

---

### Security & Vulnerability Reporting

If you discover a security vulnerability in any Invarcore repository, please follow our [Security Policy](https://github.com/invarcore/.github/blob/main/SECURITY.md) to report it privately.

<div align="center">
  <sub>© 2026 Invarcore · Non-Commercial Open-Source Research · Apache-2.0 &amp; MIT Licenses</sub>
</div>
