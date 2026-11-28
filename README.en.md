# Ferry · a verifiable AI result set

> **The Chinese documents are authoritative.** This English page is a summary; if anything here disagrees with `BOUNDARY.md` / `README.md` / `RELEASE-NOTES.md`, the Chinese version wins.

Ferry (渡口, "the crossing") is a public result set whose claims are meant to be **reproduced and inspected**, not trusted.

## What is in this repository

| File | What it is |
|---|---|
| `渡口-公开成果集-v0.6.zip` | The result set (227 files, ~367 KB) |
| `BOUNDARY.md` | What is **not** included, and how to check |
| `NOTICE.md` | Licensing and set closure |
| `README.md` | How to run the checks |
| `RELEASE-NOTES.md` | Version notes; the benchmark **design and pre-registered thresholds** (results intentionally absent — not run yet) |
| `docs/ARCHITECTURE-fei.md` | An **example** prompt architecture of an external critic seat (ER). **Not** our system architecture |
| `LICENSE` | MIT + a reservation clause |

## Verify it yourself

```powershell
# 1) checksum the archive
certutil -hashfile 渡口-公开成果集-v0.6.zip SHA256
# must equal the value in SHA256SUMS

# 2) unzip and run the gate
Expand-Archive 渡口-公开成果集-v0.6.zip -DestinationPath .\x
powershell -NoProfile -ExecutionPolicy Bypass -File .\x\verify.ps1
# expected last line: PASS=10 FAIL=0

powershell -NoProfile -ExecutionPolicy Bypass -File .\x\verify.ps1 -SelfTest
# expected: PASS=12 FAIL=0 (two falsification experiments must be detected)
```

## What is deliberately absent

- **Core, system architecture and internal rituals**: not public. What is public is limited to what can be verified;
- **Benchmark results**: the three-arm comparison (API vs small-model+process vs small-model alone) has **not been run**. `RELEASE-NOTES.md` publishes the design and pre-registered thresholds only. We do not publish a conclusion we cannot reproduce;
- **Secrets and identifying anchors**: no real IPs, SSIDs, customer names or local paths; the gate scans for these.

## How to cite

Always cite as `file:line + sha8 + date`. A citation missing any of the three is treated as stale.

## Contact

Open an issue in this repository.
