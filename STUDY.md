# ksr11-structural-rsi-breakthrough-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001613 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T22:21:58Z |
| Merkle root | `15aa470af8daaca86c4fb320ef5fdec6fd5eaa7db41e7cc1ad47dd974fa11954` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **BLOCKED** |
| Files | 36 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr11-structural-rsi-breakthrough-2026-12-01/`.

## Contents

- `KSR11_ADVERSARIAL_RESULTS.json`
- `KSR11_AUDIT_MIRROR_HEALTH.json`
- `KSR11_CAPABILITY_RESULTS.json`
- `KSR11_CAUSAL_BOTTLENECK_MODEL.json`
- `KSR11_CAUSAL_MEMORY_RESULTS.json`
- `KSR11_COST_LEDGER.json`
- `KSR11_CREDIT_ASSIGNMENT_RESULTS.json`
- `KSR11_CROSS_DOMAIN_TRANSFER.json`
- `KSR11_EXTERNAL_REPRODUCTION_PACKAGE/ATTESTATION_TEMPLATE.json`
- `KSR11_EXTERNAL_REPRODUCTION_PACKAGE/EXPECTED.json`
- `KSR11_EXTERNAL_REPRODUCTION_PACKAGE/README.md`
- `KSR11_EXTERNAL_REPRODUCTION_PACKAGE/verify_reproduce_ksr11.py`
- `KSR11_FACTORIAL_ABLATIONS.json`
- `KSR11_FAILURE_REGISTER.json`
- `KSR11_FORENSIC_RECONSTRUCTION.json`
- `KSR11_FREEZE.json`
- `KSR11_GOVERNANCE_AUDIT.json`
- `KSR11_HYPOTHESES.json`
- `KSR11_LINEAGE_REGISTRY.json`
- `KSR11_LIVE_MULTIDOMAIN_RESULTS.json`
- `KSR11_MECHANISM_REGISTRY.json`
- `KSR11_NEXT_BOTTLENECK.md`
- `KSR11_PROVENANCE_RECONCILIATION.json`
- `KSR11_PUBLIC_EVIDENCE_MANIFEST.json`
- `KSR11_RECURSIVE_RESULTS.json`
- `KSR11_REPORT.json`
- `KSR11_REPORT.md`
- `KSR11_REPRESENTATION_REGISTRY.json`
- `KSR11_STATISTICAL_ANALYSIS.json`
- `KSR11_STRUCTURAL_DISCOVERY_ENGINE.json`
- `KSR11_TAMPER_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBKEY.hex`
- `SIGNATURE.json`
- `verify_ksr11_offline.py`
