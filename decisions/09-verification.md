# 09 Verification

Carried over from the previous setup on 2026-11-14. Extended on 2026-12-01.

**Decision.** Tests check behaviour a user can observe, through the interface they use. The
agent finishes a batch of related edits before running checks, and runs the checks for the
task at hand, not the full suite. Its report says what passed, what failed, and what was not
run. Checks and documentation do not repeat configuration values, and the health of running
services is left to monitoring.

**Why.** Assertions, verification scripts, and README tables that repeated the
configuration were the largest maintenance cost in an infrastructure repository. Each one
had to be edited for every ordinary change and caught nothing that monitoring missed.

**Carried by.** `instructions/CLAUDE.md` (Verification, Writing), book chapter 04.
