

## 1. Streaming `O(1)` Memory Hashing
To seal multi-gigabyte disk images, scientific archives, or software bundles without exhausting system RAM, **ARKANSYS SHA-256 Custody Seal** streams files in fixed `64 KiB` (`65,536`-byte) chunks into `hashlib.sha256()`:
- **Constant Memory Ceiling**: Peak heap allocation remains under `1 MB` regardless of whether the target file is `4 KB` or `60 GB`.
- **Canonical POSIX Format**: Detached `.sig` files follow the exact `<sha256_hex><two spaces><relative_filename>\n` specification so artifacts remain verifiable using standard system tools (`sha256sum -c`, `shasum -a 256 -c`, or OpenSSL) even without Python installed.

---

## 2. Manifest Self-Exclusion & Deterministic Ordering
When generating directory-wide custody manifests (`MASTER_CUSTODY.sig`):
1. All target paths are sorted lexicographically (`sorted(...)`) in UTF-8 byte order so identical directory trees yield identical manifest hashes across Linux, macOS, and Windows.
2. Any existing `*.sig` manifest file is explicitly excluded during traversal (`! -name "*.sig"`), preventing self-referential checksum loops during verification.

---

## 3. Security & Air-Gap Guarantees
- **Zero External Dependencies**: Uses only Python's built-in `hashlib`, `os`, and `sys` modules—eliminating third-party supply-chain risk.
- **Zero Network Sockets**: Contains no HTTP, DNS, or telemetry imports, making it safe for classified, OT/ICS, and air-gapped custody vaults.
