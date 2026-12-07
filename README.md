# No subscription data API for AI agents: what one query costs, whether you need a crypto wallet, and how far $0.10 stretches (with a per-byte cost table)

Yes, these APIs exist, and they bill per query instead of per month. The one worth opening first is **Microquery**: $0.15 per TB of data scanned, a $0.10 trial credit that requires no wallet, payment in USDC on Base, and SQL over 70+ tables that include NVD, PubMed, SEC EDGAR, ClinVar and Ethereum.

Two things decide whether that suits you. How the meter runs, since Microquery charges for bytes read rather than for calls or rows. And what stands between you and the first paid query, because "no subscription" covers five products with five different front doors: a $0.10 trial, a $1 phone-verified credit, a $5 top-up, a $10 top-up, and 1,000 free calls a month.

> **Most readers should start here:** register an agent, take the $0.10 credit, run one query of your own and read the exact charge in the response headers before any money moves. No card, no wallet, no subscription.
> 👉 [Claim the $0.10 trial credit and run a first query](https://go.treg.to/frvps)

## What one query actually costs

Microquery doesn't sell plans. There is one rate, $0.15 per TB scanned, measured on decompressed bytes, and every number on the pricing page is that rate converted into a scenario. So the "which tier" question doesn't apply. The useful question is how much data your SQL forces the engine to read.

| Query type | Data scanned | Typical time | Cost | Fits |
| --- | --- | --- | --- | --- |
| CVE lookup | 1 GB | under 0.1s | $0.0002 | Security triage on a single advisory |
| SEC filing query | 20 GB | ~0.5s | $0.003 | Pulling filings for one issuer or date range |
| Wallet profiling | 100 GB | ~1.5s | $0.015 | On-chain history for a single address |
| Deep on-chain scan | 1 TB | ~10s | $0.15 | Cross-chain sweeps and aggregations |
| The homepage sample query (5 CVEs with CVSS above 9.0) | ≈68 MB | not stated | $0.00001 | A filtered lookup with a tight WHERE clause |

Read the first and last rows together. Both hit the NVD/CVE table. The 1 GB lookup costs $0.0002; the sample query costs $0.00001, which back-calculates to roughly 68 MB at the same $0.15/TB rate. Same table, different filter, a 20x gap on the invoice. Anyone quoting "queries cost fractions of a cent" without saying which query is guessing.

Microquery's own range for typical work is $0.0001 to $0.01 per query.

**What $0.10 buys.** At typical rates, somewhere between 10 and 1,000 queries. At the homepage sample's rate, about 10,000. At the 1 GB CVE rate, about 500. The reference agent in Microquery's GitHub org puts the trial at roughly 1,600 typical queries. All of these are arithmetic on the published rate, not a guarantee, since the real number depends on what your SQL reads.

**One pricing detail that changes how you connect.** If you use the fully stateless x402 path, where the payment itself is the authentication, the minimum payment is $0.01. A typical query costs less than that, so you'd be overpaying by an order of magnitude on small lookups. Microquery's own FAQ recommends the pre-deposit Bearer-token route for small or frequent queries because it skips an extra round trip and dodges that $0.01 floor. Use x402 when your agent genuinely can't hold a balance.

## Register, query, cap: a working loop in three calls

**1. Register.** One call issues an agent identity and the $0.10 trial credit. No wallet needed at this point.


POST /v1/register   {"name":"my-agent"}
→ { "api_key": "a3f1b2c9..." }


**2. Query.** SQL goes in the request body against a named database. This is the homepage example verbatim:


GET /query?database=nvd
Authorization: Bearer $API_KEY

SELECT id, cvss_v3_score FROM cve WHERE cvss_v3_score > 9.0 LIMIT 5
→ {"id":"CVE-2024-3094","cvss_v3_score":10.0}    cost: $0.00001


The response carries the exact bytes scanned and the charge applied in its headers, along with your remaining balance. That's the part worth exploiting on day one: run your real query once, read the header, and you know your actual unit economics before committing anything.

**3. Cap the spend.** Each request can carry an EIP-712 signed spending cap, so an agent looping through hundreds of calls never stops for human approval and the server can't charge more than the agent authorised for that request. Bearer-token users get the transaction history endpoint plus the per-response headers to reconcile after the fact. Settlement is batched on-chain hourly.

Results come back in seconds according to the site, which quotes under 3 seconds against 64 GB scanned, with SQL aggregation, GROUP BY and regex matching handled server-side. Its own example: a research agent querying PubMed, FAERS and ClinVar in parallel returns in 2.5 seconds for under $0.01.

There's also a self-onboarding path for agents that read docs on their own, at `GET /v1/agent-quickstart`.

👉 [Register an agent identity and put a cap on the first query](https://go.treg.to/frvps)

## The 70+ tables, and the data that isn't there

Six categories, with the table counts as published:

- **Blockchain, 15 tables.** Ethereum, Base, Bitcoin, DeFi.
- **Genomics, 23 tables.** ClinVar, gnomAD, GWAS, ClinPGx pharmacogenomics, ClinGen.
- **Clinical and pharma, 10 tables.** PubMed, FAERS, ClinicalTrials, NIH Grants, NADAC.
- **Financial, 5 tables.** SEC EDGAR, FEC, FRED, World Bank, FHFA.
- **Security and dev, 6 tables.** NVD, OSV, MalwareBazaar, EOL, CISA KEV.
- **Research and tech, 3 tables.** arXiv with 3M papers, Hacker News with 4.6M items, Open Food Facts.

The genomics and clinical cluster is the unusual part. Twenty-three genomics tables plus PubMed, FAERS and ClinicalTrials in one schema is a combination you don't find on general-purpose data APIs, and the aggregation runs server-side instead of you paging through source APIs with their own rate limits.

The gap matters just as much. **There is no social platform data here.** No TikTok, YouTube, Instagram, X, Reddit, Xiaohongshu or Douyin, and no web scraping or search endpoint. If your agent needs to read what people posted, this is the wrong product, and no amount of per-byte efficiency fixes that.

For social content, okdata covers 29 platforms and 250+ endpoints at $0.0001 and up per call or item, with a $10 minimum top-up. apiforagents covers 26 sources at $0.000045 to $0.013 per record, with a $5 top-up.

## "No subscription" still has a front door: entry costs compared

This is where the category gets blurry. All five of these are pay-as-you-go, none of them charge a monthly fee, and the minimum commitment ranges from nothing to $10.

| Provider | Billing unit | What you need to start | Settlement | Free allowance |
| --- | --- | --- | --- | --- |
| Microquery | Byte scanned, $0.15/TB | $0.10 trial, no wallet | USDC on Base, batched hourly | $0.10 trial credit |
| okdata | Call or item, from $0.0001 | $10 top-up, balance never expires | Prepaid balance | None stated |
| apiforagents | Record, $0.000045–$0.013 | $5 top-up | Prepaid credit | $0.10 |
| Orthogonal | Call, priced four ways | $1 starter credit, email code plus phone check | Account credits or wallet | $1, one per phone number |
| RealtimeAPI | Call, from $0.001 | No account, no KYC | USDC | 1,000 calls per month |

Two rows deserve a second look.

**Microquery's real barrier is the payment rail, not the price.** Paid usage is USDC on Base. The trial credit needs no wallet, so you can evaluate the product for free, but the moment you want more you're dealing with a wallet and a stablecoin balance. Nothing in the published material mentions credit cards, invoices or enterprise billing. If your finance process requires either of those, this is a dead end regardless of how good $0.15/TB looks.

**Failure handling is documented unevenly.** Orthogonal states plainly that only successful calls are charged, with any non-2xx response or a body flagging failure treated as free and wallet payments refunded. apiforagents quotes each call before it runs and won't hold funds above a `maxUsd` cap. Microquery's FAQ covers charges, caps and headers but doesn't say what happens to a query that errors out. Don't assume it's free.

## When you should pick something else

**You don't want to touch a crypto wallet.** The trial is wallet-free; everything past it isn't. Look at Orthogonal, which takes prepaid credits and issues a $1 starter credit after a phone check, or apiforagents at a $5 top-up.

**You need social or e-commerce content.** okdata for TikTok, YouTube, X, Reddit, Douyin, Xiaohongshu, WeChat and 20-odd more platforms. apiforagents for LinkedIn profiles, Instagram followers, Google Maps places and product listings.

**You want a monthly free allowance as a floor.** RealtimeAPI runs 1,000 free calls a month across 231 endpoints of crypto, IoT, commodities, macro, news, prediction market and weather data, with no account or KYC.

**You need to click through data in a dashboard.** Microquery is built for agents, not for people browsing. There's no interface to explore, and the value only shows up once code is making the calls.

**You need a published SLA, a refund policy or per-account rate limits.** None of these appear in Microquery's documentation, so anyone promising them to you is inventing it.

## FAQ

**How far does $0.10 really go?**
Between 10 and 1,000 queries at typical costs, about 10,000 at the homepage sample's rate, about 500 at the 1 GB CVE rate. Run one query of your own and read the cost header; that number beats any estimate here.

**Do I need a wallet to start?**
No. Registration issues the trial credit and an API key with no wallet. Paid usage beyond the trial is USDC on Base, so you'll need one eventually.

**Are failed queries charged?**
Microquery's FAQ doesn't say. It documents cost headers, the spending cap and byte-based charging, but not an error policy. Ask before you run a large batch, or test with a deliberately broken query while the balance is still trial credit.

**Can I stop one query from overspending?**
Yes, with EIP-712 auth: the signed payload carries a per-query spending cap and the server can't exceed it. Bearer-token users reconcile afterwards through the transaction history endpoint and the per-response headers.

**Will a careless SQL query drain my balance?**
It can scale with what you scan. Microquery applies an automatic 1,000-row limit when your query has no `LIMIT` and flags it in the response headers. That limits rows returned, not necessarily bytes read, and there's no wall-clock timeout. The FAQ warns that unbounded full-table scans consume balance proportionally. Write your WHERE clause before you write your loop.

**Is there a subscription or minimum spend?**
No plans and no monthly fee, just the $0.15/TB rate plus the one-time $0.10 trial. A minimum deposit figure isn't published.

## How to decide

Fixed, structured public datasets plus a genuine per-query bill: Microquery, and the trial makes the evaluation free. Social platform content: okdata or apiforagents. A no-account, no-KYC start with a monthly free allowance: RealtimeAPI. Prepaid credits without a wallet: Orthogonal.

Before you deposit anything, build one query against the table you actually need and watch the cost header. That single number tells you more about your bill than any pricing table, including the one above, because it reflects your WHERE clause rather than a scenario someone else wrote.

👉 [Start with the $0.10 trial credit, no wallet required](https://go.treg.to/frvps)
