# Verification & Rebuilding

Every corpus directory in `TitanHold/file-corpus` pairs committed fixtures with deterministic generator and verification scripts so consumers can audit exact SHA-256 digests and structural invariants before running parser tests.

## 1. Per-Domain Verification (`verify_corpus.py`)

Run `verify_corpus.py` inside any corpus directory to validate file presence, SHA-256 checksums, and manifest expectations:

```bash
python3 email/mime-edge/verify_corpus.py
python3 documents/office-edge/verify_corpus.py
python3 archives/archive-edge/verify_corpus.py
python3 medical-imaging/imaging-edge/verify_corpus.py
python3 ml-data/model-edge/verify_corpus.py
python3 disk-images/disk-edge/verify_corpus.py
python3 executables/binary-edge/verify_corpus.py
python3 images/ui-edge/verify_corpus.py
python3 text/config-edge/verify_corpus.py
```

## 2. Reference Tool Cross-Checks

Selected domains also provide optional cross-checks against independent reference libraries or system utilities:

- `executables/binary-edge/crosscheck_tools.py`
- `images/ui-edge/crosscheck_tools.py`
- `ml-data/model-edge/crosscheck_reference_libs.py`
- `text/config-edge/crosscheck_tools.py`
- `email/enron-mini/smoke_mail2mail.py`

## 3. Deterministic Rebuild Verification (CI)

`.github/scripts/compare_rebuild.py` verifies that running `build_corpus.py` reproduces the committed synthetic artifacts cleanly without unintended drift.
