# `blood-emv` — Agent & Contributor Guide

Canonical EMV Book 3 BER-TLV (DE55) parser, 39-tag registry, and fail-closed PCI redaction (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_emv.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `tlv.blood` — Strict BER-TLV parser and canonical encoder with explicit depth/count DoS caps
- `emv.blood` — 39-tag EMV registry and ARQC/ARPC cryptogram field validation
- `redact.blood` — Fail-closed allowlist PCI redaction (zero raw PAN/Track leakage)
- `emv_tests.blood / bench_tests.blood` — Roundtrip, hostile TLV, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and fail-closed decoding on truncated, indefinite-length, or non-canonical BER-TLV frames.
- Redaction must default-mask unknown/sensitive tags (never leak PAN/Track/CVV).
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
