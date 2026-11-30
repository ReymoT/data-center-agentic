# Edison contribution statement — draft

Edison Perez Cash (epez7) owns the shared impact calculations, the greedy and
learned classical policies and their development metrics (P01-P07, R03). In the
focused rule-system study he owns RULE-04, the synthetic case generator and
evaluation summaries (#242), and shares RULE-07, the two-scenario demonstration,
with Ved (#246).

**Impact calculations (P01).** Wrote the shared impact ledger: slot, job,
background and site energy and modeled emissions, with savings refused for
unmatched work, horizons or inputs, missing carbon data or zero denominators
(#35, #36).

**Greedy policies (P02).** Implemented Greedy A, which starts jobs at their
earliest feasible slot while reserving background, running and proposed IT power
against capacity (#75), and Greedy B, which picks the lowest-forecast-emission
start and falls back to the Greedy A proposal when forecast coverage is missing,
partial, stale or beyond the horizon (#81, #59). Greedy A is also the checked
fallback used by the other systems.

**Learned policies (P03-P05).** Built the candidate feature rows on the agreed
Q07 formulas (#86), unlabeled decision collection from the simulator (#90), the
probability-to-schedule constructor (#77) and the blocked development folds with
train-only scaling (#97). Trained and selected decision tree C and random forest D
on certified development labels (#138), and added verified model reload with
checked Greedy A fallback (#155).

**Development metrics and report text (P06, R03).** Implemented candidate
precision, recall and F1 from confusion counts and published the development model
card (#162). Wrote the R03 report section on classical policies, impact rules and
C/D development metrics (#230). These are development fold scores, not scheduling
outcomes. Held-out scoring (P07) was not performed, because the original
source-dependent study was deferred (#164).

**Rule-study generator and evaluation (RULE-04, #242).** Reviewed and accepted the
generator, metric and unit definitions in the RULE-01 specification (#239). Wrote
the deterministic standard-library synthetic case generator, which keeps
policy-visible cases separate from evaluator-only artificial weights (#253).
Supplied the retained 120-case development set, its hashes and the first metric
records over the authored traces (#271). Wrote the read-only per-stratum summary
tables and matched turnaround-versus-impact plot (#281). Reviewed the
final-generation sampling, counts, units and conservative counters before the
freeze, and reviewed the 360-run development tables and plot.

**Demonstration (RULE-07, #246).** Built the offline two-scenario demo page, its
builder and the storyboard (#275). Ved built the executable wiring and replay;
Matty added the screenshots and walkthrough.

Matty reviewed each of these PRs and, where he found defects, fixed them directly
before merging, including the receiving corrections in #75, #77 and #81 and the
fixes in #253, #271, #275 and #281. Those fixes are his work. Edison did not run
the verification, development or final evaluation batches; Matty ran them and
Nisha received them.

Project-written policy, training, metric, generator and reporting code is distinct
from third-party components: scikit-learn and joblib for the classical models and
the pinned Python packages keep their own terms. AI coding assistants were used.
The cited merged PRs provide the available review and validation history; this
statement does not certify every individual change as independently reviewed or
tested. This is a contribution/evidence statement, not a license grant.
