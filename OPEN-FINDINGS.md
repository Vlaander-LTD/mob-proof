# MOB open findings

Known bugs, open review findings and unmeasured claims, mirroring the "Scope and maturity" section of
https://www.vlaander.com/products/mob/#scope. Copied verbatim from the catalogue data of 2026-11-19.

## Maturity

No maturity notice is published for MOB.

## Pending (open)

- WAL-persisted margin records, a custodian reconciler for settlement-uncertain intents, and real fuzzy OFAC matching (v1.3).
- IVMS 101 Travel Rule protocol, NIBSS name-enquiry pre-step, speculative parallel rail dispatch, and hedge cancellation (v1.3).

## Claims not measured by Vlaander

None: every figure published for MOB is measured by Vlaander.

## Fuzzing per release

Fuzzing runs in the private source repository; only the summary is published here.

| Release | Date | Targets | Fuzz hours | Crashes | Notes |
|---|---|---|---|---|---|
| (none yet) | | | | | No release of this proof repository has been made. |

## How this list changes

A finding is removed only when the fix is in the archive buyers receive (new SHA-256 in `catalog.json`)
and, where it can be, a regression test is in `acceptance/`. Report a new one as described in `SECURITY.md`.
