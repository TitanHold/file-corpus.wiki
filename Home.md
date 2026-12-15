# file-corpus Wiki

> [!WARNING]
> **Status: Alpha — Active Development, Not Ready for Public Use.** `file-corpus` is in an early Alpha stage and under active development; fixture layouts, manifests, and verifier scripts may change without notice and it is not yet ready for production or public use. Beta builds are planned for Q1 2027.

**`file-corpus`** is a public collection of clean-room synthetic binary files, edge-case container fixtures, and reproducible test datasets covering 10 major file domains. Every category ships with its own deterministic `build_corpus.py` generator, intent-based manifest, and `verify_corpus.py` integrity checker.

## Repository Format Requirement (SHA-256 Git)

This repository uses Git's **SHA-256 object format**. Cloning requires **Git `>= 2.41`** (and GitHub Actions workflows must use `actions/checkout@v7` or newer).

## Corpus Domains (10)

| Folder | Summary | Scripts |
| :--- | :--- | :--- |
| [`email/enron-mini/`](https://github.com/TitanHold/file-corpus/tree/main/email/enron-mini) | 1,041 real Enron messages across EML, Maildir, MH, mbox, MMDF, Babyl, simulated Gmail Takeout, spec-built Apple `.emlx`, and compressed variants. | `build_corpus.py`, `verify_corpus.py`, `smoke_mail2mail.py` |
| [`email/mime-edge/`](https://github.com/TitanHold/file-corpus/tree/main/email/mime-edge) | 26 hand-specified MIME edge cases (multipart, attachments, RFC 2047/2231 encodings, non-ASCII charsets) across mailbox formats. | `build_corpus.py`, `verify_corpus.py` |
| [`documents/office-edge/`](https://github.com/TitanHold/file-corpus/tree/main/documents/office-edge) | Spec-built DOCX, ODT, PDF (plus 5 structural-twist PDFs), XLSX, ODS, and CSV fixtures. | `build_corpus.py`, `verify_corpus.py` |
| [`archives/archive-edge/`](https://github.com/TitanHold/file-corpus/tree/main/archives/archive-edge) | 58 spec-built archives & compressed streams (ZIP/Zip64/ZipCrypto, tar V7/ustar/GNU/pax/sparse, cpio, 7z, gzip, bzip2, xz, LZMA, Zstandard, unsafe-path cases). | `build_corpus.py`, `verify_corpus.py` |
| [`medical-imaging/imaging-edge/`](https://github.com/TitanHold/file-corpus/tree/main/medical-imaging/imaging-edge) | 60 formula-phantom medical images (DICOM CT series + DICOMDIR, NIfTI-1/2, Analyze 7.5, MetaImage, NRRD, MGH/MGZ) plus 9 attributed public samples in `third-party/SOURCES.md`. | `build_corpus.py`, `verify_corpus.py` |
| [`ml-data/model-edge/`](https://github.com/TitanHold/file-corpus/tree/main/ml-data/model-edge) | 53 hand-specified ML/dataset fixtures (GGUF, safetensors, NumPy `.npy`/`.npz`, PyTorch checkpoints, Parquet, SQLite FTS5, JSONL, HF folder) plus negative fixtures. | `build_corpus.py`, `verify_corpus.py`, `crosscheck_reference_libs.py` |
| [`disk-images/disk-edge/`](https://github.com/TitanHold/file-corpus/tree/main/disk-images/disk-edge) | 18 spec-built disk/filesystem images (ext2/ext4, squashfs, FAT12/16/32, ChromiumOS 12-partition GPT, 4Kn/corrupt GPT, MBR, VHD/VHDX, qcow2 v3, dm-verity, hybrid ISO 9660). | `build_corpus.py`, `verify_corpus.py` |
| [`executables/binary-edge/`](https://github.com/TitanHold/file-corpus/tree/main/executables/binary-edge) | 16 spec-built ELF, PE/COFF, X.509/CMS/PKCS#12, minisign, and signify fixtures signed with public-seed TEST keys. | `build_corpus.py`, `verify_corpus.py`, `crosscheck_tools.py` |
| [`images/ui-edge/`](https://github.com/TitanHold/file-corpus/tree/main/images/ui-edge) | 15 formula-pixel UI/font/resource fixtures (PNG, APNG, ICO, SVG/SVGZ, WebP, Chromium DataPack `.pak` v4/v5, TrueType, WOFF). | `build_corpus.py`, `verify_corpus.py`, `crosscheck_tools.py` |
| [`text/config-edge/`](https://github.com/TitanHold/file-corpus/tree/main/text/config-edge) | 59 spec-built text, markup, config, patch, ebuild, firewall, and log fixtures with parsed ground-truth expectations. | `build_corpus.py`, `verify_corpus.py`, `crosscheck_tools.py` |

## Wiki Index

1. **[Verification & Rebuilding](Verification-and-Rebuilding)** — Running `verify_corpus.py`, reference cross-checks, and CI rebuild-reproducibility verification (`compare_rebuild.py`).
2. **[Contributing Fixtures](Contributing-Fixtures)** — Clean-room synthetic construction standards, zero-PII policy, TEST-only cryptographic seeds, and third-party provenance rules.

## Security Disclosures

Report vulnerabilities or unsafe fixture issues privately via GitHub Private Vulnerability Reporting on [`TitanHold/file-corpus`](https://github.com/TitanHold/file-corpus/security/advisories/new), email `security@titanhold.ca`, or `+1 (437) 332-1211` (**Telegram `TitanHoldCA`** / **Signal**). Initial acknowledgement target: **72 hours**. See [SECURITY.md](https://github.com/TitanHold/file-corpus/blob/main/SECURITY.md).
