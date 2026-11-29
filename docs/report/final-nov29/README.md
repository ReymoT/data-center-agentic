# Final synthetic findings and report - November 29, 2026

All 120 final synthetic cases / 360 policy runs and the separate four-stage
combined accounting are accepted within the saved-evidence scope. Nisha's actual
independent combined check found zero numeric differences. This is distinct from
independent policy re-execution, which remains **NOT_PERFORMED**.

The [eight-page IEEE report](final-report.pdf) is
the downloaded, compiled shared report: 0 errors, 0 warnings (underfull typesetting
notices only). All eight pages were rendered and visually checked. The live
source was backed up and verified identical to the reviewed November 28 base
before integration; a fresh source download matches the updated active TeX.
Only `rule_study_report.tex` and the new final plot were uploaded. Teammate work,
the old source/PDF and all scientific records were preserved.

## Findings

- Three policies: Rules-v1, Greedy A, Greedy B; 40 cases in each of three strata.
- No recorded execution violations across 360 final runs. This is finite-sample
  observation; final evaluation P1/S4 are NOT_RUN, not universal safety/progress.
- Normal: Rules-v1 and Greedy B each complete 111/114 jobs; Greedy A 114/114.
  Cases 00 and 39 expose three unfinished jobs and stay in the reported results.
- Overload: all policies complete 51/142 jobs. Missing forecast: all complete
  124/124 with identical impact; this is a control, not a ranking.
- Matched normal comparisons: 38/40 eligible per policy. Rules-v1 has 11 lower,
  27 equal, 0 higher; Greedy B 10 lower, 28 equal, 0 higher. Median 0%, maximum
  37.5%; matched mean turnaround shift +0.1206 slots versus Greedy A.
- Matched overload: 37/40 eligible per policy; 8 lower, 29 equal, 0 higher;
  median 0%, maximum 66.67%, turnaround shift +0.1892 slots.
- Outcome-set differences and nonpositive baselines remain unavailable, never
  imputed as zero. Impact totals over unequal completed work are not savings.
- Selected Rules-v1/Greedy B metrics differ on 2/120 final cases (28, 32).
  Case 32 has equal aggregate timing vectors but different J2/J4 starts. There
  was no retuning, removal, regeneration or additional scientific run.

The [accepted summary](ACCEPTED_REPORTING_SUMMARY.json),
[nine policy/stratum rows](PER_STRATUM_POLICY_CANDIDATE.csv),
[readable handoff](FINAL_RESULTS_FOR_REPORT.txt) and
[150 plotted matched-case coordinates](FINAL_PLOT_COORDINATES.json) are reporting
artifacts. The accepted summary's dated limits describe its original creation
time; this report/audit update supersedes its pending-report wording, never its
numeric fields. Original private traces/cases/weights and receiving ZIPs are not
published here. Original legacy comparison-role labels were preserved privately;
the accepted external projection identifies the final synthetic scope.

## Interpretation and feedback

This supports inspectable, sample-safe rules with mixed progress/impact results,
zero median improvements and explicit latency costs. It does not establish
real-site emissions savings, broad generalization or an answer to the original
grounded-agent versus plain-LLM research question. Scores are artificial
score-kWh, not g/kWh; time slots are one hour. Isolation uses a public fixed seed
and procedural frozen-source separation, not cryptographic secrecy. Full cases
are excluded against development/authored examples; there are 119 unique final
workloads, three shared development workloads with different profiles, and no
claim of exclusion from all earlier verification inputs.

All four professor feedback items remain in the final report: grouped 10-fold
CV and ML warm-start are disclosed future work; exact rule/arithmetic evidence
does not claim an unperformed LLM repair ablation; matched timing/impact figures
are three-policy descriptive comparisons, not a six-system Pareto frontier.

## Build, attribution and delivery

Active source: `rule_study_report.tex`. Compile from this folder with a normal
IEEE-capable LaTeX installation (for example `tectonic rule_study_report.tex`).
Both included plots are vector PDFs, and the saved demo screenshot is retained.
`IEEEtran.cls` is the unmodified IEEEtran 1.8b class supplied in the shared source;
its copyright, LPPL 1.3 terms and full embedded notices remain intact. It is not
relicensed under the team's Apache-2.0 code license. Dependencies retain their
own terms; see repository LICENSE_SCOPE.md and THIRD_PARTY_NOTICES.md.

Matty integrated/checked the report and final evidence. Nisha owns report
assembly and supplied independent input/stage/combined receiving. All five
contribution statements remain, with equal formatting and Matty/Nisha adjacent.
Edison and Ved remain demo owners; no demo task is reassigned to Matty.

Scientific source: a0d2c9d3c642b0a7156dec195fbecc0dc7a8edf4. This documentation
update changes no scientific source, input, evaluation rule or existing evidence.
See [the final artifact audit](../NOV29_FINAL_ARTIFACT_AUDIT.json) for hashes.

The PDF/package is prepared for delivery, **not submitted to Canvas**. As received
from Nisha's course record: one PDF/group; 5-10 IEEE pages; filename Group15-Project21-F26-Final Project Report.PDF; Canvas Assignments / Final Project Report; December 9, 2026, 23:59 Arizona
(internal conservative target December 7). Preserve the actual upload receipt
before marking course submission complete. No further scientific run is needed
or authorized by this handoff.
