# e151-self-writing-research-2026-11-23

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000084 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-23T21:14:05Z |
| Merkle root | `13cdb17c44dbf9a3dfb185dbcfe379ea2d002178e8d61d1135e92133d36dd71e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **see the bundle report** |
| Files | 34 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e151-self-writing-research-2026-11-23/`.

## Contents

- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `analysis.json`
- `baseline/public_surface_audit.json`
- `baseline/recompute_e150.json`
- `confirm/arms.json`
- `confirm/confirmation_rows.jsonl`
- `confirm/confirmation_run.json`
- `confirm/confirmation_salt_commitment.json`
- `confirm/replication_rows.jsonl`
- `confirm/replication_run.json`
- `confirm/replication_salt_commitment.json`
- `development/api_ledger.jsonl`
- `development/candidates_public.jsonl`
- `development/development_log.txt`
- `development/lineage.json`
- `development/memory_chains.json`
- `development/rows.jsonl`
- `development/salt_commitments.json`
- `development/state.json`
- `docs/E151_BASELINE_AUDIT.md`
- `docs/E151_E150_FAILURE_ANALYSIS.md`
- `docs/E151_FINAL_REPORT.md`
- `docs/E151_PREREGISTRATION.md`
- `docs/E151_PUBLIC_SURFACE_AUDIT.md`
- `docs/E151_RESEARCH_PLAN.md`
- `e151-snapshot.json`
- `frozen_arms.json`
- `gates.json`
- `preregistration.json`
- `verification_tamper.json`
- `verifier_output.txt`
- `verify_e151_offline.py`
- `verify_tamper_e151.py`
