# November 28 manager decision: four fixed evaluation stages

Matty explicitly directed the assistant in this chat to proceed using the
majority response rather than wait for Edison. This is a specific manager
resolution of #242 staging, not a claim that Edison agreed and not a general
replacement of the affected-owner rule. Nisha agreed in #242 comment7233858376;
Ved agreed in comment7232586733. Edison's earlier reply covered the older plan.
Matty owns implementation and direct fixes; Edison retains evaluation credit and
is notified, not sent a correction job.

The adopted layout is four fixed balanced stages: indices00–09,10–19,20–29,30–39
of each stratum in its original order, with all three policies together per case.
Each stage has90 pairs,5,400 states AND5,400 transitions,600 wall seconds,
60seconds/pair,256MiB observed-output stop threshold and a separate3second cleanup.
Totals remain360pairs,21,600states AND transitions; wall ceilings sum to2,400s
plus at most12s separate cleanup. No retries, replacement stages or warmups.

Generation distribution, public fixed seed, full-case development/authored
exclusions, source-use boundaries, policies and metrics are unchanged. Actual
generation, independent isolation receiving, protocol freeze, and each stage's
fresh exact approval remain required. Later stages authenticate every preceding
stage's complete receipt, hash inventory, canonical host result and same frozen
inputs/source/receiving/limits. Failure or unknown partial work remains visible.
This decision is not permission to launch a batch or a positive research result.

The controller implements this layout and rejects missing/skipped/reordered or
tampered ancestors. Artificial fixture tests exercise four-stage publication and
the360-pair join without drawing the final RNG or executing scientific policies.
The older803e96dd request remains superseded, unchanged and unused. A corrected
source-pinned generation request follows green merged code; it is preparation
only and cannot serve as its own run approval.

Close the staging decision after publication; keep #242 open for actual remaining
generation/isolation/evaluation/receiving. Do not close the full evaluation issue
merely because its design decision is resolved.
