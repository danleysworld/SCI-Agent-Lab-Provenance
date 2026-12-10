# OpenTimestamps verification record (checked 2026-12-10T00:55Z, local clock)
**Method:**
1. `ots upgrade` (client 0.7.2).
2. `ots --no-bitcoin verify`, which gives the merkle root each proof commits to.
3. Compare that root with the block header from blockstream.info.
4. Cross-check the block hash on mempool.space.

**Block 979483:**
- hash 00000000000000000001238a2011e80ef1bd55278d308b284eb8b994956111f3
- merkle root 8de4716b…e31c, **matches**
- header time **2026-12-10T00:08:18Z** (median-time-past 23:08:59Z)
- 7 confirmations at the check

| File | SHA-256 (first 12) | OTS submitted (local clock) | Independent attestation | Result |
|---|---|---|---|---|
| DEMO-001 synthetic protocol | 3c29f4ab3420 | 2026-12-09 23:51:20Z | Block 979483, ~00:08:18Z | **Confirmed** |
| MR-02 protocol | 235ac643bc64 | 23:53:41Z (freeze) | Block 979483, ~00:08:18Z | **Confirmed**. See the caveat below. |
| R001–R034 archive manifest | 0b1c4378f708 | ~23:52Z | Block 979483, ~00:08:18Z | **Confirmed** (retrospective archive) |
| R001–R034 protocol check | 312cfad901d5 | ~23:52Z | Block 979483, ~00:08:18Z | **Confirmed** (retrospective archive) |
| R035 register snapshot | 89b2d30f310e | ~00:06Z | none yet | **Pending.** Not an independent proof yet. |

## How to read these times
- **Submission time:** our local clock. It is not independent evidence.
- **Attestation time:** the Bitcoin block header time, which is independent. Header times can be off by up to about 2 hours, so read the proof as "existed by about 00:08Z on 10 December (±2 h)".

## Caveat on MR-02
- The count matrix was downloaded at 23:53:52Z (local clock), **before** the independent attestation.
- The protocol was frozen and submitted before the download, but **only our local clock shows that**.
- **MR-02 is therefore not "prospective registration verified".** It is classified as "OTS submitted before outcome access (self-attested); independently attested after outcome access".
- From now on, confirmatory analyses wait for a confirmed timestamp before outcome access (PROTOCOL_TIMESTAMPING_GUIDE.md).

**Pre-upgrade receipts** are kept in provenance/snapshots/pre-upgrade-receipts/.
