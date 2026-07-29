# PQC-Hardened MCP Gateway

A Model Context Protocol (MCP) tool-call gateway that adds a **hybrid post-quantum key exchange** (NIST FIPS 203 / ML-KEM-768 + classical X25519, signed with FIPS 204 / ML-DSA-65) in front of tool calls, plus an **HNDL (Harvest-Now-Decrypt-Later) audit layer** that classifies and flags every tool call by data sensitivity and the crypto actually protecting it, and a minimal **authorization layer** that scopes tool access to the caller's verified identity key.

## Why this exists

Agentic AI systems built on MCP move sensitive data (customer records, IP, internal docs) between an LLM agent and tools/servers. Most MCP deployments today inherit whatever TLS termination sits in front of them — usually classical RSA/ECC. Under a "harvest now, decrypt later" (HNDL) attack model, an adversary can record that encrypted traffic today and decrypt it once a cryptographically-relevant quantum computer exists. NIST finalized ML-KEM (FIPS 203) and ML-DSA (FIPS 204) in 2024, and 2026 is broadly treated as the hard migration deadline by NIST/CISA guidance.

**This is a reference implementation for a security portfolio, not a production service.** It's built to prove the protocol design is correct under adversarial testing, and to be honest and explicit about exactly what it does and doesn't cover — see "Known Limitations & Scope" below.

This project does three things a real MCP security team would actually need:

1. **Closes the confidentiality gap** — an application-layer hybrid PQC channel that protects tool-call payloads even if the underlying transport is classical-only, without requiring a custom TLS stack. **This runs on top of real TLS in any real deployment, as defense-in-depth — it is not a substitute for TLS.** It protects application-layer payloads; it does nothing for metadata (timing, packet sizes, endpoints) that only the transport/IP layer sees.
2. **Closes the "who's allowed to do what" gap** — the handshake proves *who* is calling (their ML-DSA-65 identity was signature-verified); a separate authorization check decides *what* that identity may call.
3. **Makes the residual risk visible** — most orgs' actual failure point isn't algorithm choice, it's not knowing which data flows are exposed at all. The audit layer produces a call-by-call cryptographic bill of materials, including denied authorization attempts.

## Architecture

client/pqc_client.py          server/mcp_server.py
|                              |
| GET /identity  -----------> | (server's ML-DSA-65 pubkey,
|                              |  persisted to server_identity.json)
| POST /handshake ----------> | ServerSession.respond()
|                              |   - replay-nonce check (NonceCache)
|                              |   - ML-DSA-65 signature verify
|   <---- {session_id, HandshakeResponse}  (session_id is
|          SERVER-generated, not client-supplied)
|
| [derive identical 32-byte session key via HKDF-SHA384]
|
| POST /mcp/call (AES-GCM sealed) -----> decrypt, check authz
|                                        (server/authz.py),
|                                        dispatch tool if allowed,
|                                        log HNDL + authz audit
|                                        record, reseal response
|   <----------- AES-GCM sealed response


- `server/hybrid_crypto.py` — the hybrid KEM handshake, ML-DSA signing, AES-256-GCM secure channel, replay-defense nonce cache, and identity persistence.
- `server/session_store.py` — server-issued, TTL-expiring, size-capped session store.
- `server/authz.py` — minimal identity-scoped authorization stub.
- `server/mcp_server.py` — FastAPI/HTTP gateway wiring all of the above together, with Pydantic-validated request bodies.
- `audit/hndl_audit.py` — sensitivity classification + HNDL risk scoring + authorization outcome + append-only JSONL audit log.
- `client/pqc_client.py` — demo client: full handshake, several tool calls (including a denied-then-registered-and-allowed authz demo), and one deliberately-broken call showing what happens without PQC.
- `tests/test_security.py` — adversarial tests: tampered handshake, wrong identity key, replay (both age-based and nonce-based), cross-session key confusion, identity persistence. All must fail safely.

## Run it

```bash
pip install -r requirements.txt

# terminal 1
python3 server/mcp_server.py

# terminal 2
python3 client/pqc_client.py

# adversarial test suite
python3 tests/test_security.py
First run generates server_identity.json (the server's persisted ML-DSA-65 identity, mode 0600) and, once the client demo registers itself, authorized_scopes.json. Both are gitignored — the identity file contains secret key material and must never be committed.

Security posture: ASVS
Target is OWASP ASVS Level 2, which is the level ASVS itself scopes for "most applications that handle sensitive data" — the honest description of what this gateway protects (PII, IP, internal docs flowing through MCP tool calls). Not claiming Level 3: L3 is an organizational assurance level (independent architecture review, dedicated pentest engagements, formal threat-model docs, dual-control review) that a solo reference implementation can't credibly claim regardless of code quality.

A handful of controls here go beyond a typical L2 baseline into L3-flavored territory without claiming the whole standard:

Hybrid PQC + classical key exchange (defense-in-depth beyond a single algorithm family — the spirit of ASVS V11's crypto-agility guidance).

Explicit HNDL risk scoring per call, not just "is TLS present."

Identity-scoped authorization with a deny-leaning default for unregistered callers, rather than allow-by-default.

A full control-to-requirement mapping lives in ASVS_MAPPING.md (wave 2).

Design decisions — advantages / disadvantages
Hybrid (ML-KEM + X25519) instead of pure PQC

Adv: security = the stronger of the two legs. If ML-KEM (a newer, less battle-tested primitive) has an undiscovered flaw, X25519 still protects the session. If X25519 falls to a future quantum computer, ML-KEM covers it.

Disadv: larger handshake payload (ML-KEM-768 public key is 1184 bytes vs. 32 bytes for X25519 alone) and slightly more compute per handshake.

Application-layer channel instead of patching TLS

Adv: works regardless of what's terminating TLS in front of it (a proxy, load balancer, CDN you don't control) — this matches how real MCP gateway vendors describe the problem today.

Disadv: doesn't protect metadata visible at the TLS/IP layer (timing, packet sizes, endpoints) — only payload confidentiality/integrity. This is meant to run on top of real TLS, not instead of it.

pqcrypto (PQClean bindings) instead of liboqs

Adv: pure pip install, no native library compilation step, ships pre-built wheels — much faster to set up and reproduce.

Disadv: liboqs is the more widely-cited reference implementation in industry writeups; pqcrypto/PQClean is respected but a notch less ubiquitous as a citation. Worth naming both if asked in an interview. (Also worth naming: pyca/cryptography shipped native ML-KEM/ML-DSA support in mid-2026 — since cryptography is already a dependency here, that's the alternative that would drop pqcrypto entirely. Not switched to yet; noted as a live option.)

HTTP/SSE transport instead of stdio

Adv: matches production MCP deployments (network-facing, where the HNDL threat model actually applies) rather than a local pipe.

Disadv: more moving parts (FastAPI, uvicorn) than the minimal stdio tutorial pattern — slightly more surface area to secure correctly.

Identity persisted to a local file instead of a KMS/secrets manager

Adv: proves "identity must survive restarts" without a cloud dependency that would make the demo non-portable.

Disadv: not what a production deployment should do — see below.

In-memory nonce cache / session store / (wave 2) rate limiter instead of Redis

Adv: zero new infrastructure, correct for the single-process deployment this demo actually runs as.

Disadv: doesn't survive a restart and doesn't work across replicas — the moment this gateway runs as more than one process behind a load balancer, replay defense, sessions, and rate limits all need to move to a shared backend. Documented as a scale-out item, not hidden.

A bug this project's own tests caught
The first version of Identity.verify() called the underlying ML-DSA-65 verify() function but returned True unconditionally as long as no exception was raised — because the library signals an invalid signature by returning False, not by raising. That silently accepted a tampered handshake. tests/test_security.py::test_mitm_tampered_handshake_rejected caught it immediately. Left in the code as a comment — it's a realistic example of exactly the kind of subtle logic bug that makes adversarial testing non-optional in security code, not just a nice-to-have.

Wave 1 hardening pass (this revision)
Fixed after a self-review pass before any of this shipped:

Server identity persistence. The identity keypair used to be regenerated on every process start, silently invalidating trust with every client that had pinned the old public key. Now persisted to server_identity.json, written with mode 0600 from creation (not chmod'd after the fact, which would leave a brief world-readable window).

Handshake replay within the age window. The original replay guard only rejected handshakes older than 30 seconds; a captured handshake could still be replayed any number of times within that window. Added NonceCache — a TTL-bounded in-memory store of nonces already seen — checked before the (more expensive) signature verification so a replay flood is rejected cheaply.

Server-issued session_id. Previously client-supplied, which is a session-fixation-shaped smell for a value used as a trust-boundary lookup key. Now generated by the server at handshake completion.

Session expiry + cap. Sessions used to live forever in an unbounded dict. Now TTL-expiring (sliding window on activity) and capped, with oldest-expiring eviction under load.

Pydantic request validation. Endpoints used to index raw JSON dicts directly (body["init"]), so a malformed request threw an uncaught KeyError/TypeError and surfaced as a bare 500. Now validated against explicit models, returning a clean 422 on bad input.

Minimal authorization layer. The handshake only ever proved who was calling; any authenticated identity could call any tool, including permanent-sensitivity ones. server/authz.py now scopes access per identity, deny-leaning by default for unregistered callers on anything above short-term sensitivity, with denials recorded in the audit trail (previously the audit log only distinguished crypto posture, not whether the call should have been allowed at all).

Known Limitations & Scope
Trust Model & PKI: GET /identity fetches public keys directly without an out-of-band PKI or Certificate Authority chain. Production deployments require explicit key pinning, a CA hierarchy, or signed identity bundles.

Secrets Management: Server identity is persisted locally (server_identity.json). Production implementations should integrate with an enterprise KMS/secrets manager (e.g., HashiCorp Vault, AWS KMS, or GCP KMS).

Authorization Engine: The current authorization module is a lightweight identity-scoped stub. It does not implement full RBAC/ABAC policy engines, dynamic role management, or policy-driven key rotation.

Rate Limiting & DoS Protection: PQC handshakes entail higher compute overhead than classical ECDHE. Handshake-flood rate limiting is required in production to defend against Denial-of-Service attacks.

Distributed State & Scaling: Replay nonce tracking and session stores rely on single-process, in-memory structures. Horizontal scaling across multiple replicas requires offloading state to a shared backend like Redis.

Agent Integration: Hardens the application-layer transport protocol for MCP tool calls independently of specific LLM agent frameworks or client implementations.

Algorithm Scope: Focuses strictly on finalized standards (FIPS 203 ML-KEM and FIPS 204 ML-DSA); draft algorithms like FIPS 206 are not included.
