# us_power_grid_frequency_anomaly_xs — U76

**ID**: U76 — Power grid 60Hz frequency anomaly × utility/IPP equity cross-section
**Status**: Phase 0 entry (bootstrapped 2026-06-07)
**Anchor classification**: anchor-free Y1-style + Texas Uri arXiv 2210.16905 single-paper bridge
**Bayesian prior LAYER A LOCKED**: ~25-35% (event-study class default per `docs/portfolio-research-rules.md` §1.8.1)
**Phase 0 duration**: 2-3 days, $0 LLM

## Source-of-truth pointers

- **Pre-bootstrap review (THE SoT)**: `<internal>/meta-harness/audits/2026-06-07-U76-power-grid-bootstrap-review.md`
- **Stage B deep verify**: `<internal>/meta-harness/audits/2026-06-06-iter6-stage-B-deep-verify-U75-U77.md` §3
- **Autopilot prompt SoT** (per `launch-bootstrap-protocol.md` Rule 1): `<internal>/meta-harness/audits/2026-06-07-U76-autopilot-prompt.txt`
- **Phase 1 autopilot prompt SoT**: `<internal>/meta-harness/audits/2026-06-07-U76-phase1-autopilot-prompt.txt`

## Operational guardrails (P1 anti-pattern only framing 2026-06-07)

### Strict anti-pattern (binary, mandatory KILL)
1. **Lock F US-data deterministic pattern violation** — `scripts/audit-pipeline-determinism.sh` 3 anti-pattern (A: SQL `ANY_VALUE` / B: `drop_duplicates` 무-sort / C: `groupby.agg first/last/nth` 무-sort) → KILL
2. **Lock C pre-reg sign post-hoc flip** — SHA-256 lookahead lock 후 sign 변경 → KILL
3. **Data-validity HARD KILL**:
   - U76-11(a): DOE-417 event count < 100 over 2014-2025 → ABANDONED-pre-Phase0
   - U76-11(b): FNET/GridEye + DOE-417 BOTH inaccessible academically → ABANDONED
   - U76-11(c): Layer A pre-check 0/15 cells |t| > 2.78 Bonferroni-15 → ABANDONED

### Advisory floor (자유도 보존, NOT strict KILL)
- Universe < 20 firms: mechanism revision 가능
- Bonferroni-K critical t threshold: post-hoc K 조정 가능 (Lock C sign 유지 의무)
- Coverage ratio < 80%: vendor recovery 가능 시 retry

## 4-layer governance (mandatory)

### (a) WRDS access — local dump path only (Rule 6)
- `<wrds-dump>/output/dump/<schema>.<table>.csv.gz` 파일만 read
- `wrds.Connection()` / `.pgpass` / `WRDS_USER` / `WRDS_PASS` lookup 금지
- 데이터 가용성 = `<internal>/meta-harness/data/wrds-dump-usability-snapshot.md` §B fully-real schemas 만 자유 cite
- 사용 schemas (§B PASS verified):
  - `crsp_a_stock.dsf_v2` 4.42 GB REAL (utility + IPP 주가)
  - `comp_na_daily_all.funda` 295 MB REAL (firm fundamentals)

### (b) LLM call — portfolio-coordination only (Rule 6)
- `OPENROUTER_API_KEY` / `ANTHROPIC_API_KEY` / `OPENAI_API_KEY` direct lookup 금지
- 모든 LLM call: `from shared_utils.openrouter_client import OpenRouterClient` (`<internal>/portfolio-coordination/shared-utils/`)
- Cross-LLM ensemble: `from shared_utils.llm_ensemble import dispatch_ensemble`
- **본 candidate Phase 0 = $0 LLM** (numerical time-series signal, no LLM needed)

### (c) External-API reachability (Rule 7 CDP corroboration)
- urllib non-200 (403/503) → Playwright + Chrome via CDP corroboration 의무 BEFORE HARD KILL fire
- `<internal>/meta-harness/templates/external-api-reachability-corroboration.py`
- 본 candidate Day-0 verify 대상: FNET/GridEye `fnetpublic.utk.edu` academic-tier access (urllib + CDP)
- DOE-417 / NERC / OpenEI = FREE public, anomaly catalog 미포함

### (d) As-of date semantics (Rule 8 vendored asof)
- `from _vendored.asof import load_panel_with_asof, asof_shift, assert_no_lookahead, check_drift`
- 모든 vendor data load = `load_panel_with_asof(path, vendor=...)`
- Compustat `funda` Pattern A: `rdq` SAFE, `datadate` UNSAFE (per `data/wrds-dump-usability-snapshot.md` §B.5)
- Panel build 끝나면 `assert_no_lookahead(panel, value_cols=[...])` 호출

## Skills imported (@import meta-harness)

@<internal>/meta-harness/skills/karpathy-guidelines/SKILL.md
@<internal>/meta-harness/skills/abandon-criteria/SKILL.md
@<internal>/meta-harness/skills/drift-watchdog/SKILL.md
@<internal>/meta-harness/skills/protected-long-task/SKILL.md
@<internal>/meta-harness/skills/inter-repo-autonomy/SKILL.md
@<internal>/meta-harness/skills/repo-autonomy-overnight/SKILL.md

## §0.4 Risks (mandatory caveat per `monitor-list.md` §3)

### Y1 anomaly caveat (사용자 명시 2026-06-07)
**Y1 success = rare anomaly, NOT generalizable alt-data direction**. 9 paper-practical 중 alt-data 영역 = Y1 1건만 success. Y16 viirs sister mechanical-kill (`reports/postmortems/2026-05-24-Y16-viirs-nightlights-xs-postmortem.md`) + iter 5/6 alt-data 0/24 actionable. U76 PROCEED via `templates/anchor-methodology-faithfulness-gate.md` §1.D 4 조건 ALL PASS — anchor-free precedent (Y1 LOCKED) + 5-item substitute (Texas Uri arXiv 2210.16905 bridge) + structural cheap-kill design + L9 portfolio-internal incident grep PASS.

### U76-specific risks
1. **FNET/GridEye academic-tier access Day-0 verify**: ORNL/UTK Liu Yilu group academic-tier 접근 사전 ping. 실패 시 DOE-417 + NERC EOP-004 quarterly cadence event-study fallback (sub-second resolution 만 손실).
2. **Mechanism direction = utility NEG / IPP POS spread**: Layer A pre-check 통과 의무 (0/15 cells fire = HARD KILL)
3. **Event count 2014-2025 ≥ 100 floor**: DOE-417 historically reports ≥200/yr per OE-417 annual summary

## Probe-repo-local-only lock (CRITICAL)
- Probe (Phase 0 9-step) 실행 = 본 repo session 안에서만
- meta-harness session 에서 본 repo probe 직접 실행 금지 (사용자 2026-05-30 명시)
- Bootstrap = meta-harness governance hub, probe = repo-local

## Public push gate
- `gh push` / `git push` 금지 (settings.json deny)
- 공개 push 는 meta-harness governance review 후 사용자 explicit approve only

## Cross-reference

- `<internal>/meta-harness/CLAUDE.md` — meta-harness governance hub
- `<internal>/meta-harness/docs/portfolio-research-rules.md` §1.5 alpha-primary + §1.5.7 Y1 anomaly + §1.7 anchor faithfulness + §1.8 design family
- `<internal>/meta-harness/templates/launch-bootstrap-protocol.md` Rules 1-11
- `<internal>/meta-harness/templates/reference-validation-checklist.md`
- `<internal>/meta-harness/audits/2026-05-31-Y1-ais-maritime-LAYER-A-LOCKED-close-report.md` (Y1 precedent)

**End of CLAUDE.md (≤200 lines).**
