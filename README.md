<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-emv — Canonical EMV BER-TLV (DE55) codec, 39-tag registry & fail-closed PCI redaction" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Canonical EMV BER-TLV (DE55) codec, 39-tag registry &amp; fail-closed PCI redaction.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-100.00%25-238636?style=flat-square" alt="Mutation kill rate 100.00%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · zero floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 12/12 VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (296 cases, 14 corpus, **1,084 edges** observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **100.00%** (240/240 viable killed, **0 survived**, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_parse_de55_arqc`: **378.4 ns/iter** (p95 383.1 ns) · `bench_redact_de55_arqc`: **496.2 ns/iter** (p95 514.8 ns) |

## Features (`v0.1.0`)

- **Strict Canonical EMV BER-TLV Codec (`tlv.blood`):**
  - Supports 1-byte (`b0 & 0x1F != 0x1F`), 2-byte, and 3-byte tags; strictly rejects >3-byte tags (`TagTooLong`), padding markers (`0x00`/`0xFF`), leading-zero multi-byte tags (`9F00`, `9F8002`), Universal/Application non-canonical tag numbers `< 31` (`1F05`, `5F1E`), truncated continuations, and primitive/constructed form mismatches (`TagFormMismatch`).
  - Defaults to EMV Book 3 Annex B1 rules (`ParseLimits.default()`) accepting EMV Context-Specific/Private 2-byte tags (`9F02`, `9F10`, `BF0C`, `DF01`), with opt-in `ParseLimits.strict_asn1()` enforcing strict X.690 `>= 31` across all tag classes.
  - Enforces minimal definite-form lengths (`0x00..0x7F` short form; `0x81..0x84` long form up to `max_value_len`), rejecting indefinite length (`0x80`), length-of-length `> 4`, non-minimal long lengths (`81 05`, `81 7F`), leading-zero length bytes (`82 00 80`), truncated payloads, and trailing garbage (`TrailingBytes`).
  - Anti-TLV-bomb resource caps (`ParseLimits`: `MAX_DEPTH = 8`, `MAX_NODES = 512`, `MAX_VALUE_LEN = 65_536`, `MAX_TOTAL_BYTES = 65_536`) enforced on both parse and encode.
  - Deterministic canonical encoder (`encode_tlv`, `encode_tlvs`, `encode_tag`, `encode_length`) and ISO 8583 DE55 hex helpers (`parse_hex`, `encode_hex`, `parse_tlv_hex`, `encode_tlv_hex`, `find_tag`).
- **Core EMV / DE55 Tag Registry & Typed Authorization Extractor (`emv.blood`):**
  - Static lookup registry (`lookup_tag`, `tag_sensitivity`) covering 39 core EMV/DE55 and constructed template tags (`4F`, `50`, `56`, `57`, `5A`, `5F20`, `5F24`, `5F2A`, `5F34`, `6F`, `70`, `77`, `82`, `84`, `95`, `99`, `9A`, `9C`, `9F02`, `9F03`, `9F09`, `9F0B`, `9F10`, `9F1A`, `9F1E`, `9F1F`, `9F20`, `9F26`, `9F27`, `9F33`, `9F34`, `9F35`, `9F36`, `9F37`, `9F41`, `9F6B`, `9F6E`, `A5`, `BF0C`).
  - Typed `extract_de55_summary` validating mandatory ARQC authorization tags (`9F26` 8-byte cryptogram, `9F27` 1-byte CID decoding `Aac`/`Tc`/`Arqc` while rejecting reserved `0xC0`, `9F36` 2-byte `u16` ATC, `82` 2-byte AIP, `95` 5-byte TVR, `9F02` 6-byte strict BCD `u64` amount, `5F2A` 2-byte strict BCD ISO 4217 currency code `1..=999`, `9F37` 4-byte Unpredictable Number, `9A` 3-byte strict BCD `YYMMDD` calendar date) and optional tags (`9C`, `9F1A`, `9F03`), rejecting missing mandatory tags and duplicate-tag smuggling.
  - Strict BCD, calendar date, compressed-numeric (`5A`), and Track 2 Equivalent (`57`) nibble validators (`decode_bcd_u64`, `decode_bcd_date`, `decode_compressed_numeric`, `is_valid_track2_equiv`).
- **PCI-Safe Fail-Closed Monotonic Redaction & Safe Logging (`redact.blood`):**
  - Monotonic sensitivity lattice (`TagSensitivity`: `Public < MaskedPan < Secret`) with join `strictest_sensitivity` and recursive `max_tree_sensitivity`.
  - **Fail-closed allowlist policy:** `tag_sensitivity` returns `TagSensitivity.Public` **only** for explicitly allowlisted non-sensitive EMV registry tags; **all** known secret tags (`56` Track 1, `57` Track 2 Equivalent, `5F20` Cardholder Name, `99` Transaction PIN Data, `9F0B` Cardholder Name Extended, `9F1F` Track 1 Discretionary, `9F20` Track 2 Discretionary, `9F6B` Mastercard Track 2 Data) and **every unregistered or proprietary tag** default to `TagSensitivity.Secret`.
  - Recursive, idempotent `redact_sensitive_tlvs` / `redact_sensitive_tlv` descending through top-level and constructed templates (both known templates `6F`/`70`/`77`/`A5`/`BF0C` and unknown constructed containers so nested unknown/sensitive primitives are still scrubbed):
    - `5A` (PAN): enforces **>= 6 masked middle digits** for valid `13..=19`-digit PANs by keeping `min(6, digits - 10)` leading digits (3 for 13-digit, 4 for 14-digit, 5 for 15-digit, 6 for 16..=19-digit) + last 4 digits and zeroing middle nibbles; **fails closed** to full redaction (`0xFF` pad bytes / zero digits leaked) for any PAN with `< 13` digits, `> 19` digits, or malformed bytes.
    - All `Secret` tags (`56`, `57`, `5F20`, `99`, `9F0B`, `9F1F`, `9F20`, `9F6B`, and all unregistered/proprietary primitive tags): scrubbed to fixed 8-byte `"********"` sentinel bytes.
  - Safe structured log formatter `format_redacted_summary` that **never** emits raw bytes for any non-allowlisted tag (emitting masked PANs / `"[REDACTED_PAN]"` for `5A`, typed labels for known secrets, and `"[REDACTED]"` for unknown primitive tags).

## Install

```sh
blood pkg add github:blood-finance/blood-emv@v0.1.0 --name blood_emv
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_emv"
        source: .Git {
            url: "https://github.com/blood-finance/blood-emv"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_emv
```

## Quick Example

```blood
namespace demo

pub fn inspect_de55(de55_hex: str) -> str fails { blood_emv.Error } {
    let nodes: Vec<blood_emv.TlvNode> = blood_emv.parse_hex(de55_hex)?
    let summary: blood_emv.De55Summary = blood_emv.extract_de55_summary(nodes)?
    let safe_nodes: Vec<blood_emv.TlvNode> = blood_emv.redact_sensitive_tlvs(nodes)
    let log_line: str = blood_emv.format_redacted_summary(safe_nodes)
    "type=${summary.cryptogram_type} amount=${summary.amount_authorized} ccy=${summary.currency_code} tlv=${log_line}"
}
```

> Star `blood-emv` to keep strict BER-TLV decoding, DE55 ARQC extraction, and fail-closed EMV tag redaction handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_emv.bench_parse_de55_arqc` | **378.4 ns/iter** | 383.1 ns/iter | 1.8 MiB | Full 22-tag ISO 8583 DE55 ARQC hex parse + strict typed `De55Summary` extraction (~2.64M DE55/sec) |
| `blood_emv.bench_redact_de55_arqc` | **496.2 ns/iter** | 514.8 ns/iter | 1.8 MiB | Recursive fail-closed PCI redaction across nested `70` Read Record template (`5A`/`57`/`5F20`/`9F1F`) + safe log format (~2.02M/sec) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
