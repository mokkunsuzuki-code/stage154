# QSP Stage154 – Rekey Formalization
MIT License © 2025 Motohiro Suzuki

## Overview
Stage154 introduces **automatic rekeying with epoch continuity** to QSP
(Quantum-Safe Protocol).

This stage ensures that:
- Sessions remain alive
- Keys rotate safely
- Epoch desynchronization is detected and rejected

It forms the **operational core of QSP v1.0**.

---

## Features

- Server-led automatic rekey
- Epoch-based nonce derivation
- AEAD-protected rekey control frames
- Fail-closed on inconsistency
- Benchmarked and fuzz-tested

---

## How to Run

### Secure Echo with Rekey
```bash
python3 run_server154.py
python3 run_client154.py
You will observe:

Epoch increments

Rekey acknowledgements

Continuous encrypted communication

Benchmark
bash
コードをコピーする
python3 -m diagnostics.bench_runner | tee bench_stage154.txt
Results include:

AEAD encrypt/decrypt throughput

MessageFrame encode/decode performance

Fuzz Testing
bash
コードをコピーする
python3 -m diagnostics.fuzz_tester | tee fuzz_stage154.txt
Validated properties:

Malformed frames rejected

No unexpected decrypt success

No crashes or hangs

Design Notes
Rekey logic is independent of handshake

Handshake can be replaced (Stage155)

Epoch/nonce design remains unchanged