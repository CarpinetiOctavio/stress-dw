# Scope and proportion

Format: [lessons index](README.md#format).

The repository's axis is transparency: where its method held is shown by its records, and where it overreached is recorded here as plainly. LSN-014 and LSN-015 concern effort out of proportion to what it could change; LSN-016, documentation structured so that one change had to reach several documents, at a cost in effort and in correctness.

## LSN-014 — A rule outgrew its weight

* **What happened.** The documentary verdict of Q2 and Q7.1 changed no correspondence verdict, yet its rule was fixed after each audit reading: it grew from 344 to 886 words, and each reading still found new gaps, one of them on a sentence a fix had added. It was removed in the end.
* **How it was detected.** By a stopping rule set before the third audit reading; the fourth reading found a gap, which ended the process.
* **Rule.** See [LOG-051](../../decisions/log/LOG-051-stopping-rule-documentary-audit-readings.md).
* **Pointers.** LOG-051; the addenda to LOG-016, LOG-045 and ADR-0004; [criteria document, section 0](../correspondence-criteria.md#0-scope); [overfitting](../../concept-transfers/overfitting.md).

## LSN-015 — The process outgrew the object

* **What happened.** From the first log entry of the criteria work (LOG-039, 2026-10-06) to the criteria commit (2026-10-26), ten pull requests (#66 to #75) and thirteen log entries (LOG-039 to LOG-051) went into fixing one document of 662 lines, including the rewrites of a rule whose verdict changed no correspondence verdict (LSN-014).
* **How it was detected.** By LSN-014, and by counting the pull requests and log entries of the phase when it closed.
* **Rule.** Before a rule, check or document is added, the verdict or result it can change is named; one that changes none is not added.
* **Pointers.** [ADR-0011](../../decisions/0011-preregister-correspondence-criteria-before-exposing-indicator-values.md); LOG-051; [parsimony](../../concept-transfers/parsimony.md).

## LSN-016 — The documentation was coupled

* **What happened.** When the [ADR-0001 addendum of 2026-10-29](../../decisions/0001-position-as-portfolio-project.md#addendum-2026-10-29) recorded that H1 holds, four living documents that argued from its open status (`dataset-provenance.md`, `specification/patterns.md`, `audit/phase4-closure.md`, `conceptual-framework.md`) were not updated until #90: the list of the places that depended on H1 was frozen with the documentation-currency register (section 7, row 26), and the living list of concept homes names homes only (LOG-010). Separately, #64 changed 40 files to add pointer addenda and status lines (LOG-037, LOG-038) without changing a decision. In ADR-0013, Decision Outcome, the statement that the second source depends on checks A5, A6 and A10 is kept as written, as accepted records are.
* **How it was detected.** Recognized on starting a later project; confirmed when the statements on H1 were found stale while the `v1.0.0` tag was prepared (2026-11-30).
* **Rule.** A document that argues from a status held elsewhere is listed beside that status in the living list of concept homes, and a change to that status is closed only after every listed document has been rechecked, for work after this lesson.
* **Pointers.** [Writing conventions, rule 4](../../writing-conventions.md#4-introduce-before-use-one-home-per-concept); [`concept-homes.md`](../../concept-homes.md); LOG-010; LOG-037, LOG-038, LOG-043; [documentation-currency register, sections 7](../documentation-currency.md#7-probe-8-concept-to-home-map-confirmed-in-stage-2-2026-10-03-log-010) and [16](../documentation-currency.md#16-post-closure-audit-and-corrections); LSN-015.
