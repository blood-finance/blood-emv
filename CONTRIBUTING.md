# Contributing to `blood-emv`

`blood-emv` is a pure, deterministic, zero-capability (`caps: []`) EMV BER-TLV (ISO/IEC 7816-4 / EMV Book 3 Annex B) parser, canonical encoder, DE55 ICC tag registry, and PCI-safe redactor written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floating-point math:** All BER-TLV lengths, BCD amounts, dates, and tag operations use exact integer and byte arithmetic.
- **Strict canonical BER-TLV & anti-DoS bounds:** Reject >3-byte tags, indefinite length (`0x80`), non-minimal or leading-zero length encodings, truncated continuations/payloads, and trailing bytes; enforce bounded depth, node count, value length, and total payload limits via `ParseLimits`.
- **Fail-closed monotonic PCI redaction:** `redact_sensitive_tlvs` and `format_redacted_summary` recursively redact sensitive ICC tags (`5A`, `57`, `5F20`, `9F1F`, `56`, `9F20`) across top-level and constructed templates and never emit raw middle PAN digits, PANs of length `<= 10`, track data, or cardholder names.

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

*(Pass `--allow-empty` to `blood-mutants` on docs-only/test-only PRs.)* Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
