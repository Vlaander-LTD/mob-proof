# Acceptance harness

A harness for black-box tests of MOB. `run.sh` runs every executable file in `cases/` and prints TAP; a
case exits 0 to pass, 77 to skip, anything else to fail.

Today it holds one placeholder case, `cases/000-target-reachable.sh`, which only checks that a target
exists. There are no behavioural cases yet, and there is no evaluation image or sandbox to run it against
before purchase.
