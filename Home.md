
Welcome to the official documentation wiki for **ARKANSYS SHA-256 Custody Seal**, engineered by **ARKANSYS Pty Ltd (ACN 701 650 795)** in Melbourne, Victoria, Australia.

**ARKANSYS SHA-256 Custody Seal** is a lightweight, zero-dependency cryptographic file-sealing and tamper-evident custody utility designed for air-gapped environments, build pipelines, legal/governance archives, and offline forensic verification.

---

## Core Capabilities
- **Detached `.sig` Receipt Generation**: Computes deterministic SHA-256 digests (`<64-char hex>  <filename>`) compatible with standard POSIX `sha256sum -c` verification workflows.
- **Directory & Manifest Sealing**: Recursively hashes directory trees while automatically excluding self-referential `.sig` files to guarantee zero false checksum mismatches.
- **Strict Permission Hardening**: Enforces owner-only read/write permissions (`0600` on sealed artifacts and `.sig` manifests; `0700` on custody directories) on POSIX systems.
- **100% Air-Gapped & Zero-Telemetry**: Operates completely offline using Python's standard library (`hashlib`, `os`, `json`) with zero network calls or external packages.

---

## Quick Start

### Seal a Single Artifact
```bash
python3 custody_seal.py seal path/to/artifact.bin
```

### Verify an Artifact or Directory Manifest
```bash
python3 custody_seal.py verify path/to/artifact.bin
sha256sum -c MASTER_CUSTODY.sig
```

---

## Wiki Contents
- **[[Architecture & Deterministic Design]]** — Streaming chunked hashing (`O(1)` memory ceiling), self-exclusion rules, and audit receipt schema.

---

## Attribution & Researcher Verification
- **Organization**: [ARKANSYS Pty Ltd](https://arkansys.dev) (ACN 701 650 795)
- **Principal Architect**: Jesse ([ORCID: 0009-0009-5156-4360](https://orcid.org))
- **License**: MIT License
