# MOB claims

Every figure published for MOB on https://www.vlaander.com/products/mob/, copied verbatim from the catalogue data of 2026-12-16.
Each one is labelled:

- **Measured by Vlaander**: produced by Vlaander from the source archive buyers receive, on the hardware recorded below. A licensee can rerun it after delivery; from the first attested run on, the result file is in `results/`.
- **Stated, not measured**: as given in the catalogue, not measured by Vlaander, and not a guarantee. Third-party or catalogue information is provided for general identification only and has not been independently verified by Vlaander. It is not a promise, warranty, representation or guarantee of present or future performance.

## Performance

- **Webhook acknowledgement latency (fsync before 2xx)**: p99 7.4–38.9 ms at 2,000 intents/s and 2.7–8.5 ms at 1,000/s across two sweeps on the hardware below (p50 0.5–0.8 ms) (*Measured by Vlaander*)
- **End-to-end saturation**: About 3,000–3,100 intents/s (each intent screened, routed, settled and margin-attributed; 4 durable WAL records per intent) (*Measured by Vlaander*)
- **Verify-parse-hash throughput**: About 238,000 operations/s on one BEAM scheduler; 463,000/s on two (1.94×, one per physical core) (*Measured by Vlaander*)
- **Acknowledged intents lost after kill -9**: 0 of 45,557 across two audits on the delivered archive (23,084 and 22,473 acknowledged before the kill) (*Measured by Vlaander*)
- **Burst of 20,000 webhooks over 1,000 connections**: 20,000 of 20,000 acknowledged, 0 errors, drained in 9.5–12.8 s; all found on audit (three runs) (*Measured by Vlaander*)

## Value

- **Acknowledged intents lost**: None found: an intent is acknowledged only once WAL-durable and replays after a crash (TLC-checked design; 0 of 45,557 lost across two kill -9 audits; 0 of 60,000 across three 20,000-request bursts). Requests that are not acknowledged — refused with 503 + Retry-After, or failed at the connection — are for the sender to retry. (*Measured by Vlaander*)
- **Webhook acknowledgement latency**: p99 7.4–38.9 ms at 2,000 intents/s and about 238,000 verify-parse-hash operations per second on one scheduler, measured by Vlaander on the hardware above. (*Measured by Vlaander*)

## Assurance

- **Build**: mix · Credo (strict) · Dialyzer · clippy::pedantic · sanitizers, all run by scripts/ci.sh — passing (a GitHub Actions workflow is included; it has not yet run on hosted CI) (*Measured by Vlaander*)
- **Formal verification**: 3 TLA+ specifications (ingest · routing · hedging), TLC model-checked on bounded instances, each with negative controls that fail as intended — passing (*Measured by Vlaander*)
- **Concurrency**: MPSC ring with lock-free producers (no mutexes or system calls) under TSan · treasury invariants property-tested and model-checked — passing (*Measured by Vlaander*)
- **Memory safety**: Rust NIF and C++ ring under ASan/UBSan · about 8.2 million fuzz executions across 4 targets (60 s each), 0 crashes · HMAC signatures compared with a constant-time comparison (subtle crate), and a dudect-style timing test with a deliberately leaky control shows no detectable leak — passing (*Measured by Vlaander*)
- **Durability**: Group-commit WAL with pre-zeroed segments · no acknowledged intent lost in two kill -9 audits on the delivered archive — passing (*Measured by Vlaander*)
- **Test coverage**: Lines by component: Rust 95.5% (functions 96.1%), C++ ring 97.1% (functions 100%, branches 86.5%), Elixir 68.5% (functions 74.1%); 80.7% for all three together, indicative only because the three tools count lines differently. No branch figure for Rust (stable toolchain) or Elixir (Erlang cover has no branch measure). From the project's own tests (cargo, mix test and the ring test); one property test failed in that run. cargo-llvm-cov 0.9.1, Erlang cover (OTP 26), g++ 13.3 and gcovr 8.8, measured by Vlaander on 16 November 2026 on the previous archive (SHA-256 75de34a9…7eb9); the archive delivered since 17 November 2026 changes only mix.exs and that property test's bound (*Measured by Vlaander*)
- **Dependency surface**: 33 runtime Rust crates, all permissive (MIT/Apache-2.0/BSD/ISC/Zlib/CC0/BSL) · no runtime Hex packages · SBOM included (*Measured by Vlaander*)

Rows on the product page that carry no figure are descriptions and are not repeated here.

## How the measured figures were produced

- **Date**: 2026-10-09
- **Hardware**: AMD EPYC 7763, GitHub Codespace (shared Azure VM), 4 vCPU (2 cores), 15 GiB
- **Toolchain**: Elixir 1.16.3 / OTP 26 (official elixir:1.16-slim image), Rust 1.99.0 and nightly-2026-10-01 installed with rustup, the versions docker/Dockerfile pins
- **Source archive measured (SHA-256)**: `2f42c204401116549b9faf3251fdf69d30161f1b779ff0924b79601e0d90f4b8`
- **Method**: bench/vph.exs (verify-parse-hash through the NIF, 1/2/4 schedulers); bench/ack_sweep.sh (open-loop mob-load at fixed rates, 128 keep-alive connections, 30 s each, latency from each request's scheduled send time); mob-load burst; bench/crash_audit.sh (kill -9 of the BEAM mid-load, restart, GET every acknowledged id). Load generator on the same machine; WAL on a local ext4 disk.

Notes:

- Measured on the archive above. The archive delivered since 21 October 2026 (SHA-256 75de34a9866237f2184e11991ab1321c775f17838fe504e756684c4f961d7eb9) was rebuilt from it with only its LICENSE file rewritten for licensing; the code, tests and benchmark tools are byte-identical. The archive delivered since 17 November 2026 (SHA-256 188029a388eb1641127368ae5edfe30ef091d249c37aaa68ac1460022793d2c0) changes only two files: mix.exs, so that a fresh checkout's first `mix test` loads the native library (it previously failed 29 of 47 tests until a second run), and the bound of one margin property test, which was too tight for very small payout rates (test-only; the engine code is unchanged).
- The machine was shared with other workloads (1-minute load average 0.6–6.7 during the runs), and the load generator ran on the same machine. Latency varied between runs: the two sweeps gave p99 7.4 ms and 38.9 ms at 2,000 intents/s.
- Burst: three runs on 2026-10-10 against fresh servers acknowledged all 20,000 requests with no errors, under a host load average of 8–10. A first run on 2026-10-09 acknowledged only 10,200: the load generator, which uses two file descriptors per connection, hit the container's default limit of 1,024 open files, so about 490 of its 1,000 connections never opened. Re-running with that limit reproduced the 10,200 exactly; raising it for the load generator alone removed every error. The router was not the cause.
- Acknowledgement latency is bounded below by the WAL disk's fsync latency; measure your disk first (bench/fsync_probe.c).
- Scaling beyond two physical cores could not be measured on this machine; schedulers 3–4 run on SMT siblings and added 23%.
- At 3,000 intents/s the system is at its knee (p99 108 ms in one sweep; in the other it reached only 2,836/s with p99 2.4 s); above about 3,100/s an open-loop client sees unbounded queueing, but nothing acknowledged is lost.
- The catalogue's earlier statements (p99 under 50 ms; ≈210,000 operations/s per core, scaling linearly; zero dropped intents under burst, TLA+-proven) were not measured; the figures above replace them. TLC checks a bounded model of the design, not the code.
