# PQC-Hardened MCP Gateway

A Model Context Protocol (MCP) tool-call gateway that adds a **hybrid post-quantum key exchange** (NIST FIPS 203 / ML-KEM-768 + classical X25519,
signed with FIPS 204 / ML-DSA-65) in front of tool calls, plus an **HNDL (Harvest-Now-Decrypt-Later) audit layer** that classifies and flags every tool call by data sensitivity and the crypto actually protecting it,
and a minimal **authorization layer** that scopes tool access to the
caller's verified identity key.

## What is the purpose

Agentic AI systems built on MCP move sensitive data (customer records, IP,
internal docs) between an LLM agent and tools/servers. Most MCP deployments
today inherit whatever TLS termination sits in front of them — usually
classical RSA/ECC. Under a "harvest now, decrypt later" (HNDL) attack model,
an adversary can record that encrypted traffic today and decrypt it once a
cryptographically-relevant quantum computer exists. NIST finalized ML-KEM
(FIPS 203) and ML-DSA (FIPS 204) in 2024, and 2026 is broadly treated as the
hard migration deadline by NIST/CISA guidance.

**This is a reference implementation for a security portfolio, not a
production service.**

This project does three things a real MCP security team would actually need:

1. **Closes the confidentiality gap** — an application-layer hybrid PQC
   channel that protects tool-call payloads even if the underlying
   transport is classical-only, without requiring a custom TLS stack.
   **This runs on top of real TLS in any real deployment, as
   defense-in-depth — it is not a substitute for TLS.** It protects
   application-layer payloads; it does nothing for metadata (timing,
   packet sizes, endpoints) that only the transport/IP layer sees.
2. **Closes the "who's allowed to do what" gap** — the handshake proves
   *who* is calling (their ML-DSA-65 identity was signature-verified);
   a separate authorization check decides *what* that identity may call.
3. **Makes the residual risk visible** — most orgs' actual failure point
   isn't algorithm choice, it's not knowing which data flows are exposed
   at all. The audit layer produces a call-by-call cryptographic bill of
   materials, including denied authorization attempts.

## Architecture

```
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
```

- `server/hybrid_crypto.py` — the hybrid KEM handshake, ML-DSA signing,
  AES-256-GCM secure channel, replay-defense nonce cache, and identity
  persistence.
- `server/session_store.py` — server-issued, TTL-expiring, size-capped
  session store.
- `server/authz.py` — minimal identity-scoped authorization stub.
- `server/mcp_server.py` — FastAPI/HTTP gateway wiring all of the above
  together, with Pydantic-validated request bodies.
- `audit/hndl_audit.py` — sensitivity classification + HNDL risk scoring
  + authorization outcome + append-only JSONL audit log.
- `client/pqc_client.py` — demo client: full handshake, several tool
  calls (including a denied-then-registered-and-allowed authz demo),
  and one deliberately-broken call showing what happens without PQC.
- `tests/test_security.py` — adversarial tests: tampered handshake, wrong
  identity key, replay (both age-based and nonce-based), cross-session
  key confusion, identity persistence. All must fail safely.

## Run it

```bash
pip install -r requirements.txt

# terminal 1
python3 server/mcp_server.py

# terminal 2
python3 client/pqc_client.py

# adversarial test suite
python3 tests/test_security.py
```

First run generates `server_identity.json` (the server's persisted
ML-DSA-65 identity, mode 0600) and, once the client demo registers itself,
`authorized_scopes.json`. Both are gitignored — the identity file contains
secret key material and must never be committed.

## Security posture

Target is **OWASP ASVS Level 2** — the level ASVS itself scopes for
"most applications that handle sensitive data" (PII, IP, internal docs
flowing through MCP tool calls).

## Current Limitations

- No real PKI / certificate chain for identity keys — `GET /identity` is
  fetched "blind" in the demo. A production version needs out-of-band
  trust establishment (pinning, CA, or a signed bundle).
- No production key management — identity is a local file here;
  production should use Vault/AWS KMS/GCP KMS.
- Authorization is a stub, not a policy engine — no roles, no revocation,
  no key rotation tied to policy changes.
- No rate limiting yet (wave 2) — a PQC handshake is more compute-expensive
  than classical ECDHE, so a handshake-flood DoS is a sharper risk here
  than against a classical gateway. This is the next thing being built,
  not an oversight.
- No integration with an actual LLM agent — this hardens the transport
  layer MCP tool calls travel over, independent of what's calling them.
- FIPS 206 (the bandwidth-optimized backup algorithm) is still in draft at
  NIST as of mid-2026 and isn't included.
- Single-process only — nonce cache, session store, and (wave 2) rate
  limiter all need a shared backend (Redis) the moment this runs as
  multiple replicas.

## Technical Stack

- **Cryptography:** pqcrypto (PQClean bindings), cryptography (pyca), bcrypt
- **Web Framework:** FastAPI, uvicorn
- **Validation:** Pydantic v2
- **Testing:** pytest
- **Deployment:** Single-process HTTP/SSE (Wave 2: Redis for distributed state)

## Next Steps (Wave 2+)

1. **Rate limiting** — Handshake-flood DoS defense, per-identity and global caps.
2. **ASVS L3 mapping** — Full control documentation and additional hardening.
3. **Distributed state** — Move nonce cache, sessions, rate limit state to Redis.
4. **Key rotation policy** — Tie identity key rotation to policy changes.
5. **Integration tests** — Wire into an actual MCP agent (Anthropic SDK).
