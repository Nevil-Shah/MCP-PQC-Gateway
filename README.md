# PQC-Hardened MCP Gateway

A gateway for Model Context Protocol (MCP) tool calls that adds post-quantum protection and caller-based access control.

## Why

Data sent between AI agents and tools can be recorded today and decrypted later by a future quantum computer ("harvest now, decrypt later"). This project adds an extra layer of protection for that data.

## What it does

- **Hybrid key exchange:** ML-KEM-768 (FIPS 203) + X25519, signed with ML-DSA-65 (FIPS 204)
- **Encrypted tool calls:** AES-256-GCM, with replay protection
- **Authorization:** basic tool access control based on the caller's verified identity
- **Audit:** records each call's data sensitivity, protection used and authorization result

It works alongside TLS and does not replace it.

## Status

A reference implementation for a security portfolio, **not ready for production**. Identity trust, key management and authorization are still basic, and there is no rate limiting yet.

## Roadmap

- Rate limiting
- Stronger key management and key rotation
- Distributed state
- Integration with an AI agent

## Contributing

Contributions, testing and feedback are welcome. Please open an issue or a pull request.

## License

Licensed under the [Apache License 2.0](LICENSE).
Copyright 2026 Nevil Shah. See NOTICE.
