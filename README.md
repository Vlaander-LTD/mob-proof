# MOB: Mobile Origin Transaction Router

A stablecoin payments router that acknowledges an intent only once it is on disk, is designed to refuse overload with an explicit 503 rather than drop it silently, and attributes the last-mile margin of every settled intent.

**Status:** Available
**Licence and price:** **2,700 USDC**, paid once. **[License the full MOB engine — 2,700 USDC →](https://www.vlaander.com/products/mob/)**

One-time payment in USDC on Polygon PoS. Perpetual, non-exclusive source-code licence for one company: source archive, tests and audit artefacts. Vlaander keeps ownership. No updates, support or hosted service. The invoice adds 1–99 cents to make its amount unique.

**Built for:** Payment aggregators, PSPs, wallets and stablecoin orchestrators receiving bursts of payment webhooks.

| At a glance | Details |
|---|---|
| Durability | 0 of 45,557 acknowledged intents lost in two kill -9 audits. |
| Throughput | About 3,000–3,100 intents/s end to end. |
| Integration | The operator supplies its own rail, quote, hedging and compliance adapters. Margin records are currently held in memory. |

Read the [measured claims](CLAIMS.md), [open findings](OPEN-FINDINGS.md) and [Licence Agreement](https://www.vlaander.com/checkout/licence/) before buying. The engine cannot be run before purchase. Prefer to buy through an agent? Use MCP `https://api.vlaander.com/mcp` or the [A2A agent card](https://www.vlaander.com/.well-known/agent-card.json).

**Source archive SHA-256 (what a licensee receives):** `188029a388eb1641127368ae5edfe30ef091d249c37aaa68ac1460022793d2c0`

## What this engine is

The engine's description on vlaander.com, copied verbatim (catalogue data of 2026-11-19):

MOTR addresses a failure mode that becomes structural as stablecoin payments scale into retail distribution: payment aggregators receive bursts of simultaneous webhook calls from chat-bots and dynamic QR scanners, and an ingest stack that sheds load without telling the sender loses payment intents with no operator-visible signal.

Its central design property is that an intent is acknowledged only after it is durable in a write-ahead log, and that overload is refused explicitly (503 with Retry-After) rather than dropped. A TLA+ specification of the ingest design, model-checked with TLC on bounded instances, shows that no acknowledged intent is lost and none is recorded twice; Vlaander's kill -9 audits found every acknowledged intent after restart. A second specification covers routing and establishes at-most-one-success, so that a timed-out settlement is never re-sent to another rail; a third covers hedging (one order per currency per epoch, exposure conserved).

Commercially, MOTR gives the operator an instrumented view of where basis points are created across the settlement chain. Every settled intent produces a five-line basis-point margin record — interchange, FX spread, crypto spread, float value and payout FX — computed in exact arithmetic.

## Data path and integration boundary

```text
Payment webhook
  -> Rust NIF: constant-time HMAC-SHA256, simd-json parsing, BLAKE3
  -> C++ MPSC ring with lock-free producers
  -> group-commit write-ahead log; fsync before the 2xx acknowledgement
       (router overload: 503 with Retry-After)
  -> fail-closed pre-dispatch compliance gate
  -> multi-rail routing: retry a timeout on the same rail with the same intent id;
       change rails only after a definitive decline
  -> five-line margin record for each settled intent
```

Supplied by the operator: settlement adapters, quote sources, hedge venues and production compliance screens. The delivered adapters are mock and reference implementations.
Source: [MOB product page](https://www.vlaander.com/products/mob/).

## What is public here, and what is not

| Public in this repository (Apache-2.0, see `LICENSE`) | Not public |
|---|---|
| An acceptance-test harness with one placeholder case (`acceptance/`) | The engine's source code |
| The benchmark harness, workloads and result schema (`bench/`) | Build logs from the sealed source |
| The workflows that lint and scan this repository (`.github/`); the benchmark and release workflows are kept for later and do not run today | Debug symbols |
| Every claim, labelled measured or stated (`CLAIMS.md`) | |
| Known bugs and unmeasured claims (`OPEN-FINDINGS.md`) | |

The source code is delivered under a commercial Licence Agreement, after payment and business
verification, as an archive whose SHA-256 is pinned above, in [catalog.json](https://www.vlaander.com/catalog.json) and in
Schedule 1 of the Licence Agreement. The Apache-2.0 licence covers only the files in this repository.

## How to verify before you buy

What you can check today, before paying:

- **Measured figures.** Every figure Vlaander measured is on the product page, with the date, hardware and
  method, each labelled "Measured by Vlaander" or "Stated, not measured":
  https://www.vlaander.com/products/mob/. A write-up of how it was measured, what the numbers do not show, and the open findings:
  https://www.vlaander.com/benchmarks/mob/.
- **Claims and open findings** in this repository: [`CLAIMS.md`](CLAIMS.md) and [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md).
- **The archive you would receive** is pinned by the SHA-256 above, which is also published in
  [catalog.json](https://www.vlaander.com/catalog.json) and in Schedule 1 of the Licence Agreement.

Not available today: this repository has no releases, no evaluation image, no hosted sandbox and no
attested benchmark results. The benchmark and release workflows in `.github/` are kept for later and do
not run (`bench.yml` is disabled). Nothing can be run against the engine before purchase.

After purchase, check the archive you receive. The benchmark tools named on the product page ship with
the source, so you can rerun the measurements on your own hardware.

```bash
# Replace MOB.tar.gz with the file name of the archive you downloaded.
echo "188029a388eb1641127368ae5edfe30ef091d249c37aaa68ac1460022793d2c0  MOB.tar.gz" | sha256sum -c -
```

## Claims and findings

- [`CLAIMS.md`](CLAIMS.md): every published figure, labelled "Measured by Vlaander" or "Stated, not measured".
- [`OPEN-FINDINGS.md`](OPEN-FINDINGS.md): known bugs, open review findings and unmeasured claims, dated.
- The product page is the reference: https://www.vlaander.com/products/mob/. If this repository and the product page disagree, the product page is newer; please report the difference.

## Security

See [`SECURITY.md`](SECURITY.md). Do not report vulnerabilities in public issues.

## License the full MOB engine

**[MOB: review the engine and license the source — 2,700 USDC →](https://www.vlaander.com/products/mob/)**

1. Read the scope and open findings on the [MOB product page](https://www.vlaander.com/products/mob/).
2. Sign in, give the buying company's details and accept the Licence Agreement. An authorised agent can instead order through `https://api.vlaander.com/mcp`.
3. Pay the exact amount on the invoice in USDC on Polygon PoS, then verify the delivered archive against its SHA-256.

Separate engines for adjacent problems (not pre-integrated): [CNG — clearing and settlement](https://www.vlaander.com/products/cng/) · [SOV — payment-data residency](https://www.vlaander.com/products/sov/) · [HSM — FROST threshold signing](https://www.vlaander.com/products/hsm/).

Questions before buying: [sales@vlaander.com](mailto:sales@vlaander.com).

---

Vlaander LTD, RC 8298878, Federal Republic of Nigeria.
