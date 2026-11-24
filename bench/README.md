# Benchmark harness

How the "Measured by Vlaander" figures in `CLAIMS.md` are reproduced, in public, without publishing the source.

| File | What it does |
|---|---|
| `fetch-sealed.sh` | Downloads the sealed source archive from a private location (secret URL); output discarded. |
| `check-sha.sh` | Fails unless the archive's SHA-256 equals `source_sha256` for MOB in https://www.vlaander.com/catalog.json. |
| `build.sh` | Extracts and builds through `harness/engine.sh`; its log goes to a file that is deleted. |
| `run.sh` | Runs the workloads and writes one result file matching `bench.schema.json`. |
| `fingerprint.sh` | Describes the machine (CPU, memory, kernel, governor) for the `host` field. |
| `harness/engine.sh` | The engine-specific build and run hooks. |
| `workloads/` | What is measured, with every parameter. |

`.github/workflows/bench.yml` runs these on a tag `bench-*` only, never on a pull request, on an ephemeral
self-hosted runner labelled `vultr-bench` (registered with `--ephemeral`, so each job gets a fresh
machine). The job has read-only access to the repository. It attests the result file with
`actions/attest-build-provenance` and uploads only that file; a maintainer then adds it to `results/`
by pull request. The sealed archive, the extracted source, the build directory and the build log are
deleted in an `always()` step.
