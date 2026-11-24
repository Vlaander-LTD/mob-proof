# Results

One JSON file per benchmark run, named `<YYYY-MM-DD>-bench.json`, matching `bench/bench.schema.json`.
Each file is produced by `.github/workflows/bench.yml` on an ephemeral runner and attested by GitHub
Actions; a maintainer adds it here by pull request. Verify one with:

```bash
gh attestation verify results/<date>-bench.json -R Vlaander-LTD/mob-proof
```

The `source_sha256` in each file must equal `source_sha256` for MOB in https://www.vlaander.com/catalog.json at the
time of the run. A result measured on an earlier archive keeps that archive's hash.
