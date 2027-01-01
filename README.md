# Davyd Borisov

**AI Engineer & Systems Builder** · Rust security, MCP infrastructure, post-quantum cryptography, and production AI automation.

Remote (UTC+5) · [Website](https://borisoff.moscow) · [LinkedIn](https://www.linkedin.com/in/davyd-borisov/) · [X](https://x.com/DavydBorisovA) · [Credly](https://www.credly.com/users/davyd-borisov)

---

### Selected Open Source

| Project | What it is | Stack / Highlights | Status |
| --- | --- | --- | --- |
| **[wardgate](https://github.com/monxley/wardgate)** | Single-binary security gateway and rootless Linux sandbox for AI agents and MCP servers | Rust · Landlock + seccomp-bpf · YAML policy · RFC 6962 `BLAKE3` Merkle audit · `Ed25519` checkpoints (`ed25519-dalek` 3.0.0) · non-loopback auth guard + `Host`/`Origin` · skill-gate preflight · EN/RU README · `24.676 µs` pipeline overhead (Criterion, `p50 21.980 µs`, `p99 33.141 µs`) | [v0.7.0](https://github.com/monxley/wardgate/releases/tag/v0.7.0) · [crates.io](https://crates.io/crates/wardgate/0.7.0) · [![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/monxley/wardgate) · 239/239 tests · HTTP sessions only via `initialize` with the upstream `mcp-session-id`; unknown or expired ids get 404 and create no state; expired tainted sessions stay tombstoned until the client's own DELETE; per-client and anonymous caps (breaking for clients) |
| **[skill-gate](https://github.com/monxley/skill-gate)** | Static security scanner for third-party AI agent skills | Python 3.11+ stdlib · zero runtime deps · `SKILL.md` prompt injection · droppers · AST taint · SARIF · Wardgate preflight | [v0.5.0](https://github.com/monxley/skill-gate/releases/tag/v0.5.0) · CI green (172/172 tests) · Fail-closed lockfile signatures, pinned Ed25519 trust anchors, RFC 6962 Merkle hashing, hardened sandbox, and labeled TPR/FPR metrics |
| **[wardmem](https://github.com/monxley/wardmem)** | Local-first memory engine and MCP server for AI agents | Rust · `rmcp 3.17.0` · SQLite FTS5 · `jiff` timestamps · `import-obsidian` · HTTPS reverse-proxy allowlists · namespace ACL · RFC 6962 `BLAKE3` Merkle audit · search `p95 0.097 ms` (1k) / `0.093 ms` (10k) | [v0.7.1](https://github.com/monxley/wardmem/releases/tag/v0.7.1) · [crates.io](https://crates.io/crates/wardmem/0.7.1) · [![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/monxley/wardmem) · Every MCP tool result is capped at 24,000 bytes of the serialized JSON-RPC response (configurable 2,048–200,000); list tools page via `next_cursor`, so MCP hosts no longer silently drop large results |
| **[taktview](https://github.com/monxley/taktview)** | Local-first shopfloor workstation analytics and safety monitor | Python · OpenCV · Apache-2.0 ONNX · privacy-by-design · default `127.0.0.1` bind · Pro OEE helpers · JSON Schema webhooks · no face recognition · video not stored by default | [v0.6.0](https://github.com/monxley/taktview/releases/tag/v0.6.0) · CI green (`209 passed, 1 skipped`) · Per-camera capture with watchdog, systemd edge ops, Analytic Gaussian differential privacy, `TKTVENC2` recording encryption, and shopfloor UI |
| **[Ciphra](https://github.com/monxley/Ciphra)** | Encrypted-by-default SQL database written from scratch with zero third-party dependencies | Rust · ChaCha20-Poly1305 · Argon2id · `X25519` + `ML-KEM-768` blind server · `ML-DSA-65` signed audit chain · `VECTOR(dim)` search · Python/Go/JS FFI | v0 pre-alpha (unaudited) |
| **[shoal](https://github.com/monxley/shoal)** | Anonymous, E2E-encrypted post-quantum messenger built on Ciphra's blind relay | Rust + Flutter · PQXDH · Double Ratchet · `ML-KEM-768` / `ML-DSA-65` · Monero-style stealth addressing · Sphinx onion + LIONESS + Loopix mixnet · [Site](https://monxley.github.io/shoal/) | [v1.1.0](https://github.com/monxley/shoal/releases/tag/v1.1.0) APK / F-Droid (unaudited) |
| **[CiphraTun](https://github.com/monxley/CiphraTun)** | Android V2RayTun-class client sealing all config, keys, and history inside Ciphra | Kotlin + Rust JNI · Android Keystore / StrongBox · tamper-evident audit log · atomic subscription refresh | v0 scaffold |
| **[quanav](https://github.com/monxley/quanav)** | GPS-free navigation simulator for drones & light aircraft using low-cost sensors and open magnetic maps | Python · EMAG2v3 · EKF & tensor-train grid filter · ArduPilot/PX4 log readers · ground-side Qiskit benchmark | Research prototype (simulation only) |
| **[archivum](https://github.com/monxley/archivum)** | Interactive static map of myths, esotericism, sacred texts, and archaeological claims with consensus statuses | Vanilla JS · static site · Google Fonts · [Live](https://monxley.github.io/archivum/) | Active |

All projects are open source under Apache-2.0.

---

### Focus & Stack

- **AI & Automation:** LLM pipelines, RAG, multi-agent systems (15 specialized agents), `n8n` (2+ yrs commercial), Python, JavaScript, SQL, Ollama, TensorFlow
- **Systems & Security:** Rust, Linux hardening, `Landlock` / `seccomp-bpf`, MCP gateways, post-quantum cryptography (`ML-KEM`, `ML-DSA`), Merkle audit logs
- **Mobile & Web:** Flutter (Android), Kotlin/JNI, static web tooling, Telegram Bots & Mini Apps

---

### Credentials & Certificates

Verified badges on [Credly](https://www.credly.com/users/davyd-borisov):

- **IBM Quantum Learning — General Formulation of Quantum Information** (exam 18/20, Dec 2026) · [Verify on Credly](https://www.credly.com/badges/f76c3d91-631d-45dd-9936-4305ce3fc157)
- **IBM — Using a Quantum Computer** (exam 20/20, Dec 2026) · [Verify on Credly](https://www.credly.com/badges/2fe8aa0b-32a2-4f7e-9dc8-752efb6291a6)
- **IBM SkillsBuild — Quantum Enigmas** (with Université de Sherbrooke, Dec 2026) · [Verify on Credly](https://www.credly.com/badges/6d4ebe25-6d27-46c2-8124-cfae7016db8b)
- **IBM — Transitioning to Quantum-Safe Cryptography on IBM Z** (Foundational, Jun 2026) · [Verify on Credly](https://www.credly.com/badges/381abfbb-ebf3-4d71-a9d8-3ec25ec76dae)
- **IBM SkillsBuild — Digital Marketing** (final test 87%, Nov 2026) · [Verify on Credly](https://www.credly.com/badges/4792db2a-6e0c-4f3a-96d5-e944fd24c7c0)
- **IBM SkillsBuild — Working in a Digital World: Professional Skills** (Nov 2026) · [Verify on Credly](https://www.credly.com/badges/190b44ef-e311-4d00-98ed-8fff66e40270)
- **IBM SkillsBuild — Make Agentic AI Work for You** (Nov 2026) · [Verify on Credly](https://www.credly.com/badges/4528a3e8-cbdf-4178-8e02-61f4f11f472a)
- **IBM SkillsBuild — Project Management Fundamentals** (Nov 2026) · [Verify on Credly](https://www.credly.com/badges/e6b6bf66-e80e-497c-af26-a56f49137a4f)

Additional certificates:

- **Life in AI World — QTM-121: Quantum Sensing and Metrology** (certificate of completion, test 5/5, Dec 2026 · ID `LAIW-2026-F7AAD91CAA7F42BFAA6EC8E87B35208C`) · [Verify](https://lifeinaiworld.com/certificate/LAIW-2026-F7AAD91CAA7F42BFAA6EC8E87B35208C)
- **OpenAI — Applied AI Foundations** (Jun 2026, no public verification link)
- **OpenAI — AI Foundations** (Jun 2026, no public verification link)
