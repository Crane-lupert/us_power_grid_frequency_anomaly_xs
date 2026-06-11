# SPEC — us_power_grid_frequency_anomaly_xs (U76)

**Status**: Phase 0 entry
**Bootstrapped**: 2026-06-07
**Source-of-truth review**: `<internal>/meta-harness/audits/2026-06-07-U76-power-grid-bootstrap-review.md` (THE SoT — full 4-section review + 9-step probe design)
**Autopilot prompt SoT**: `<internal>/meta-harness/audits/2026-06-07-U76-autopilot-prompt.txt`

본 SPEC 는 pointer 역할. 실제 4-section research design + 9-step probe + Lock 숫자 등 모든 항목은 위 SoT review audit 에 lock 되어 있음 (`launch-bootstrap-protocol.md` Rule 1 SoT principle).

## §0.3 Lock 숫자 (P1 anti-pattern only — 2026-06-07)

### Strict 3 binary anti-pattern (KILL)
1. **Lock F US-data deterministic pattern violation** → KILL
2. **Lock C pre-reg sign post-hoc flip** → KILL
3. **Data-validity HARD KILL**:
   - U76-11(a): DOE-417 event count <100 over 2014-2025 → ABANDONED-pre-Phase0
   - U76-11(b): FNET/GridEye + DOE-417 BOTH inaccessible academically → ABANDONED
   - U76-11(c): Layer A pre-check 0/15 cells |t|>2.78 Bonferroni-15 → ABANDONED

### Advisory floor (NOT strict KILL — 자유도 보존)
- Universe < 20 firms (mechanism revision 가능)
- Bonferroni-K threshold (K 조정 가능, Lock C sign 유지)
- Coverage ratio < 80% (vendor recovery retry)

## §0.4 Risks + Y1 anomaly caveat
- **Y1 anomaly caveat** (per `monitor-list.md` §3): Y1 success = rare anomaly, NOT generalizable. Y16 sister mechanical-kill + iter 5/6 0/24 actionable. U76 PROCEED via §1.D 4 조건 ALL PASS.
- FNET/GridEye Day-0 verify single uncertainty point (fallback DOE-417 + NERC EOP-004)
- Mechanism = utility NEG / IPP POS spread (Layer A pre-check 통과 의무)

## §1 Prior art
**See review §4 — 6 paper enumerated** (Texas Uri arXiv 2210.16905 + Zhu-MacMathuna 2025 SSRN 5358576 + 4 engineering side + AInvest practitioner).

## §1.X Anchor faithfulness verdict
**anchor-free Y1-style + Texas Uri arXiv 2210.16905 single-paper bridge** → §1.D 4 조건 ALL PASS (review §2).

## §2 9-step probe
**See review §6.1** for full 9-step design with methodology origin per step. Summary:
1. Sample-shape sub-gate (DOE-417 ≥100 + universe ≥20 + coverage ≥80%)
2. Signal: DOE-417 event-day flag + severity tier
3. Optional: FNET/GridEye `|Δfreq|>0.05Hz` Day-1 verify
4. Cheap-kill CAR — Texas Uri 4-benchmark event-study inheritance
5. Lock C SHA-256 pre-reg sign commit (utility NEG / IPP POS / spread SHORT-utility + LONG-IPP)
6. Bonferroni-15 cluster-bootstrap B=1000 seed=20260607
7. Robustness 4 axes (sub-period + LOO + placebo + Layer D residual FF3+Carhart+XLU+SKYY)
8. Tradability gate (net Sharpe ≥0.30 post-10bps)
9. Verdict + HARD KILL triggers

## §3 Trading rule
**See review §5** (universe 15 utility + 5 IPP, direction utility NEG / IPP POS / spread, hold 5/10/20d, sector pre-strat + XLU hedge).

## §4 Robustness program
**See review §6.2** (4 axes mandatory).

## §5 Lock F US-data check
- `scripts/audit-pipeline-determinism.sh` 3 anti-pattern grep Day-1 obligatory
- `pipeline_determinism_test.py` Day-1
- DOE-417 + CRSP merge sort-before-drop_duplicates

## §6 Cross-reference
- Review SoT: `meta-harness/audits/2026-06-07-U76-power-grid-bootstrap-review.md`
- Stage B: `meta-harness/audits/2026-06-06-iter6-stage-B-deep-verify-U75-U77.md` §3
- Y1 LOCKED precedent: `meta-harness/audits/2026-05-31-Y1-ais-maritime-LAYER-A-LOCKED-close-report.md`
- Verify framework redesign: `meta-harness/audits/2026-06-07-verify-framework-redesign-implementation.md`

**End of SPEC pointer.**
