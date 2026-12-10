# SCI-Agent-Lab provenance commitments
This repository publishes **cryptographic commitments** for research protocols of SCI-Agent-Lab, an independent, founder-directed computational research project on chronic spinal cord injury. It does **not** publish the research itself.

## What a commitment shows
- Each row of `COMMITMENTS.csv` gives the SHA-256 of a document and an OpenTimestamps receipt (`.ots`).
- Once the receipt is confirmed in Bitcoin, it proves the document existed no later than that block's time.
- If we later disclose the document, anyone can check that it is byte-identical to the committed one.
- **It does not show** authorship, correctness, or that outcome data were unseen. Our outcome-access statements are in `PUBLIC_RECORDS.jsonl` and remain our own assertions.
- Records labelled *retrospective archive timestamp* prove only existence at the archive date, **not** that earlier work was prospectively registered.

## How to verify
1. Obtain the disclosed file. Run `shasum -a 256 <file>` and compare it with `COMMITMENTS.csv`.
2. Run `pip install opentimestamps-client`, then `ots verify <file>.ots`. Without a Bitcoin node, use `ots --no-bitcoin verify` and check the printed merkle root on a block explorer, or use https://opentimestamps.org.

A fully disclosed synthetic example is in `demo/`.

## Times: what is independent and what is not
- `recorded_freeze_utc_project_clock`, `recorded_utc` and `ots_submission_utc_local_clock` come from our own computer clock. **They are not independent evidence.**
- `bitcoin_block_height`, `bitcoin_block_hash` and `block_header_time_utc` are independent attestations. Bitcoin header times may differ from real time by up to about 2 hours.
- `TIMESTAMP_VERIFICATION_RECORD.md` lists each receipt and its block. **MR-02 is not a prospective registration**: its independent attestation is later than our first access to its outcome data.

## About this project
- The research is conducted with AI assistance (Claude Code agents) under founder direction.
- AI review is **not** human peer review.
- The research files themselves are private and are **not** in this repository.

## Level-2 commitments (from 2026-12-10)
- `L2_COMMITMENTS.jsonl` lists, for each confirmatory or predictive-validation experiment, the SHA-256 of every frozen artefact (protocol, analysis script, predictor inputs). The artefacts themselves stay private but are retained.
- Each entry has a matching public **issue** whose GitHub-generated `created_at` is the independent commitment time. Our project policy forbids outcome access before that time; that policy is our own assertion.
- Optional OpenTimestamps receipts may follow later. A Bitcoin attestation time is always reported separately from the GitHub commitment time.
- Corrections are added as new records. Earlier records are never edited, and the `main` branch is protected against force pushes.
