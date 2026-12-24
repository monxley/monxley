# Davyd Borisov

**AI Engineer & Systems Builder** · Rust security, MCP infrastructure, post-quantum cryptography, and production AI automation.

Remote (UTC+5) · [Website](https://borisoff.moscow) · [LinkedIn](https://www.linkedin.com/in/davyd-borisov/) · [X](https://x.com/DavydBorisovA)

---

### Selected Open Source

| Project | What it is | Stack / Highlights | Status |
| --- | --- | --- | --- |
| **[wardgate](https://github.com/monxley/wardgate)** | Single-binary security gateway and rootless Linux sandbox for AI agents and MCP servers | Rust · Landlock + seccomp-bpf · YAML policy · RFC 6962 `BLAKE3` Merkle audit · `Ed25519` checkpoints · skill-gate preflight · `24.676 µs` pipeline overhead (Criterion, `p50 21.980 µs`, `p99 33.141 µs`) | [v0.4.1](https://github.com/monxley/wardgate/releases/tag/v0.4.1) · CI green (138/138 tests) |
| **[skill-gate](https://github.com/monxley/skill-gate)** | Static security scanner for third-party AI agent skills | Python 3.11+ stdlib · no runtime deps · `SKILL.md` prompt injection · droppers · AST taint · SARIF · Wardgate preflight | [v0.2.0](https://github.com/monxley/skill-gate/releases/tag/v0.2.0) · CI green (57/57 tests) |
| **[Ciphra](https://github.com/monxley/Ciphra)** | Encrypted-by-default SQL database written from scratch with zero third-party dependencies | Rust · ChaCha20-Poly1305 · Argon2id · `X25519` + `ML-KEM-768` blind server · `ML-DSA-65` signed audit chain · `VECTOR(dim)` search · Python/Go/JS FFI | v0 pre-alpha (unaudited) |
| **[shoal](https://github.com/monxley/shoal)** | Anonymous, E2E-encrypted post-quantum messenger built on Ciphra's blind relay | Rust + Flutter · PQXDH · Double Ratchet · `ML-KEM-768` / `ML-DSA-65` · Monero-style stealth addressing · Sphinx onion + LIONESS + Loopix mixnet · [Site](https://monxley.github.io/shoal/) | [v1.1.0](https://github.com/monxley/shoal/releases/tag/v1.1.0) APK / F-Droid (unaudited) |
| **[CiphraTun](https://github.com/monxley/CiphraTun)** | Android V2RayTun-class client sealing all config, keys, and history inside Ciphra | Kotlin + Rust JNI · Android Keystore / StrongBox · tamper-evident audit log · atomic subscription refresh | v0 scaffold |
| **[quanav](https://github.com/monxley/quanav)** | GPS-free navigation simulator for drones & light aircraft using low-cost sensors and open magnetic maps | Python · EMAG2v3 · EKF & tensor-train grid filter · ArduPilot/PX4 log readers · ground-side Qiskit benchmark | Research prototype (simulation only) |
| **[taktview](https://github.com/monxley/taktview)** | Local-first shopfloor workstation analytics and safety monitor | Python · OpenCV · Apache-2.0 ONNX · privacy-by-design · no face recognition · video not stored by default | v0.3.0 on `main` · no release tag · CI green (79 passed, 1 skipped) |
| **[archivum](https://github.com/monxley/archivum)** | Interactive static map of myths, esotericism, sacred texts, and archaeological claims with consensus statuses | Vanilla JS · static site · Google Fonts · [Live](https://monxley.github.io/archivum/) | Active |

All projects are open source under Apache-2.0.

---

### Focus & Stack

- **AI & Automation:** LLM pipelines, RAG, multi-agent systems (15 specialized agents), `n8n` (2+ yrs commercial), Python, JavaScript, SQL, Ollama, TensorFlow
- **Systems & Security:** Rust, Linux hardening, `Landlock` / `seccomp-bpf`, MCP gateways, post-quantum cryptography (`ML-KEM`, `ML-DSA`), Merkle audit logs
- **Mobile & Web:** Flutter (Android), Kotlin/JNI, static web tooling, Telegram Bots & Mini Apps

---

### Credentials

- **IBM — Using a Quantum Computer** (exam 20/20, Dec 2026) · [Verify on Credly](https://www.credly.com/badges/2fe8aa0b-32a2-4f7e-9dc8-752efb6291a6)
- **IBM Z Quantum-Safe Cryptography** · [Verify on Credly](https://www.credly.com/badges/381abfbb-ebf3-4d71-a9d8-3ec25ec76dae)
