# Security Policy (`blood-emv`)

> **Pre-Alpha / Unaudited:** `blood-emv` is experimental and has not undergone an independent security, EMVCo, or PCI-DSS audit. Parsing and redaction helpers do **not** constitute PCI-DSS certification, EMV L2/L3 kernel certification, HSM cryptogram verification, or full cardholder data environment (CDE) controls.

## Security Scope

High-priority issues for `blood-emv` include:
- Any bypass where `redact_sensitive_tlvs`, `mask_pan_bcd_bytes`, `mask_pan_tlv_value`, or `format_redacted_summary` leaks raw PAN middle digits, PANs `<= 10` digits, Track 2 (`57`), Cardholder Name (`5F20`), or Track 1/2 discretionary data (`9F1F`, `56`, `9F20`) — including inside nested constructed templates (`6F`, `70`, `77`, `A5`, `BF0C`)
- Any BER-TLV canonicality bypass accepting indefinite lengths, non-minimal lengths, leading-zero multi-byte tags/lengths, >3-byte tags, or trailing garbage
- Any resource-exhaustion (TLV depth/node/size bomb) bypass exceeding configured `ParseLimits`
- Any BCD validation bypass accepting non-decimal nibbles (`0xA..0xF`) in `9F02`, `5F2A`, `9A`, `9C`, `9F1A`, or `9F03`, or duplicate-tag smuggling in `extract_de55_summary`
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
