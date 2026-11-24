# MOB: Mobile Origin Transaction Router

A stablecoin payments router that acknowledges an intent only once it is on disk, is designed to refuse overload with an explicit 503 rather than drop it silently, and attributes the last-mile margin of every settled intent.

**Status:** Available
**Licence and price:** https://www.vlaander.com/products/mob/ ("License this")
**Source archive SHA-256 (what a licensee receives):** `188029a388eb1641127368ae5edfe30ef091d249c37aaa68ac1460022793d2c0`

## What this engine is

The engine's description on vlaander.com, copied verbatim (catalogue data of 2026-11-19):

MOTR addresses a failure mode that becomes structural as stablecoin payments scale into retail distribution: payment aggregators receive bursts of simultaneous webhook calls from chat-bots and dynamic QR scanners, and an ingest stack that sheds load without telling the sender loses payment intents with no operator-visible signal.

Its central design property is that an intent is acknowledged only after it is durable in a write-ahead log, and that overload is refused explicitly (503 with Retry-After) rather than dropped. A TLA+ specification of the ingest design, model-checked with TLC on bounded instances, shows that no acknowledged intent is lost and none is recorded twice; Vlaander's kill -9 audits found every acknowledged intent after restart. A second specification covers routing and establishes at-most-one-success, so that a timed-out settlement is never re-sent to another rail; a third covers hedging (one order per currency per epoch, exposure conserved).

Commercially, MOTR gives the operator an instrumented view of where basis points are created across the settlement chain. Every settled intent produces a five-line basis-point margin record — interchange, FX spread, crypto spread, float value and payout FX — computed in exact arithmetic.

## What is public here, and what is not

| Public in this repository (Apache-2.0, see `LICENSE`) | Not public |
|---|---|
| Interfaces: declarations only (`interfaces/`) | The engine's source code |
| The black-box acceptance suite (`acceptance/`) | Build logs from the sealed source |
| The benchmark harness, workloads and result schema (`bench/`) | Debug symbols |
| Attested benchmark results, one file per run (`results/`) | |
| The workflows that build, test, benchmark and scan (`.github/`) | |
| Every claim, labelled measured or stated (`CLAIMS.md`) | |
| Known bugs and unmeasured claims (`OPEN-FINDINGS.md`) | |

The source code is delivered under a commercial Licence Agreement, after payment and business
verification, as an archive whose SHA-256 is pinned above, in [catalog.json](https://www.vlaander.com/catalog.json) and in
Schedule 1 of the Licence Agreement. The Apache-2.0 licence covers only the files in this repository.

## How to verify before you buy

Each release publishes a capped evaluation image built inside CI from the sealed source (the source
itself never enters this repository, its logs or its artifacts). The image stops working 30 days after
it is built and is capped as described in `eval/README.md`; symbols are stripped. Every image and every
benchmark result is attested by GitHub Actions, so you can check where it was built and from which
commit of this repository.

```bash
gh attestation verify results/<date>-bench.json -R Vlaander-LTD/mob-proof
gh attestation verify oci://ghcr.io/vlaander-ltd/mob-eval:<version> -R Vlaander-LTD/mob-proof
docker run --rm ghcr.io/vlaander-ltd/mob-eval:<version> ./acceptance/run.sh
```

Each release also carries a diligence pack as release assets: the SPDX SBOM of the evaluation image,
the latest attested results, `OPEN-FINDINGS.md`, and a link to the current Licence Agreement.

After purchase, check the archive you receive:

```bash
sha256sum MOB.tar.gz   # must equal source_sha256 in catalog.json and in the attested run
```

## Claims and findings

- [`CLAIMS.md`](CLAIMS.md): every published figure, labelled "Measured by Vlaander" or "Stated, not measured".
- [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md): known bugs, open review findings and unmeasured claims, dated.
- The product page is the reference: https://www.vlaander.com/products/mob/. If this repository and the product page disagree, the product page is newer; please report the difference.

## Security

See [`SECURITY.md`](SECURITY.md). Do not report vulnerabilities in public issues.

---

Vlaander LTD, RC 8298878, Federal Republic of Nigeria. Rendered from the Vlaander catalogue by `apps/web/scripts/new-proof-repo.ts` in Vlaander-Shop; edit the catalogue there, not this file.
