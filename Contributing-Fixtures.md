# Contributing Fixtures

Contributions expanding file-format coverage and parser edge cases are welcome provided they follow clean-room synthetic fixture standards.

## Clean-Room & Safety Rules

1. **Synthesize from Specifications:** Prefer deterministic Python generators (`build_corpus.py`) using mathematical formulas or synthetic strings rather than real user files.
2. **Zero PII or Live Credentials:** Never commit personal emails, private keys, real patient data, production certificates, or copyrighted proprietary documents. Any cryptographic fixtures (X.509, Authenticode, CMS, minisign, signify) must use explicitly labeled **TEST-only keys** derived from public deterministic seeds.
3. **Negative & Unsafe-Path Fixtures:** Malformed or path-traversal test cases (e.g., `../` archive entries, truncated headers, corrupt GPT tables) must be explicitly tagged as negative/edge fixtures in the domain's intent manifest so automated consumers handle them safely.
4. **Third-Party Provenance:** If an existing public-domain or permissively licensed external sample is included (such as under `medical-imaging/imaging-edge/third-party/`), document its exact source URL, license, retrieval date, and SHA-256 digest in `SOURCES.md`.
5. **Reproducible Verification:** Update the directory's manifest and confirm `verify_corpus.py` passes cleanly before opening a pull request.
