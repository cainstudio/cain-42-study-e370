# e370-superorganism-doctrine-v2-2026-11-26

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** Doctrine v2: independence at every layer, with a falsifier for each condition.

| | |
|---|---|
| OMEGA seal | OMEGA-000000397 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-26T15:09:36Z |
| Merkle root | `ebbe3ba5885dd7f0523cf4c64e6bf0d1829b4128d8e1da54c2918320e3265f69` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **DOCTRINE_V2_VERIFIED** |
| Files | 19 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e370-superorganism-doctrine-v2-2026-11-26/`.

## Contents

- `E370_ACCEPTANCE_REGISTRY.json`
- `E370_DEVIATIONS.json`
- `E370_EXTERNAL_REVIEW_STATUS.json`
- `E370_FINAL_REPORT.md`
- `E370_LIMITATIONS.md`
- `E370_MANIFEST.json`
- `E370_NEXT_PLAN.md`
- `E370_OMEGA_SEAL.json`
- `E370_PREREGISTRATION.json`
- `E370_PREREGISTRATION_FREEZE.json`
- `E370_PUBLIC_SUMMARY.md`
- `E370_RUN_REPORT.json`
- `E370_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/claim_chain.json`
- `checkpoints/claim_chain.jsonl`
- `verify_e370_offline.py`
