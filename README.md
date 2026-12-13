# Corporate Actions Registry

[![Validate](https://github.com/slimissa/corporate-actions/actions/workflows/validate.yml/badge.svg)](https://github.com/slimissa/corporate-actions/actions/workflows/validate.yml)
[![Check Sources](https://github.com/slimissa/corporate-actions/actions/workflows/check-sources.yml/badge.svg)](https://github.com/slimissa/corporate-actions/actions/workflows/check-sources.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Registry](https://img.shields.io/badge/registry-1.3.1-orange.svg)](./CHANGELOG.md)
[![Actions](https://img.shields.io/badge/actions-2062-green.svg)](./actions.json)
[![Languages](https://img.shields.io/badge/wrappers-4-purple.svg)](./wrappers/)
[![Tests](https://img.shields.io/badge/tests-1152-success.svg)](./tests/)

**A canonical, versioned, machine-readable registry of corporate actions.**
One JSON file is the source of truth. Four language wrappers read it. A
seven-layer validator guards it.

> Corporate actions are the causal history of the market. A strategy
> without them is a lookahead bias waiting to happen. Time, impact, and
> lineage are first-class facts.

> **Read this before you use the data.** This README describes
> `actions.json` as shipped in v1.3.1, including what is wrong with it.
> The data has verified defects: 108 rows (the ETF with ticker IWM) sit
> under another fund's ISIN, and 6 of the 10 hand-curated rows carry a
> wrong date or a retired ISIN. Every defect, with the row and the
> primary source, is in [section 20](#20-known-limitations). Treat the
> registry as research-grade, not production-grade, until that section is
> closed. Time and impact are first-class fields today. Lineage is not.

---

## Table of contents (v1.3.1)

1. [At a glance](#1-at-a-glance)
2. [Why this exists](#2-why-this-exists)
3. [Where to start](#3-where-to-start)
4. [Quick start](#4-quick-start)
5. [The data model: three layers](#5-the-data-model-three-layers)
6. [The registry file](#6-the-registry-file)
7. [The SEC corpus and extractor](#7-the-sec-corpus-and-extractor)
8. [Flat exports: JSON, CSV and SQL](#8-flat-exports-json-csv-and-sql)
9. [Temporal and arithmetic integrity](#9-temporal-and-arithmetic-integrity)
10. [Worked example: backtest adjustment](#10-worked-example-backtest-adjustment)
11. [Command-line interface](#11-command-line-interface)
12. [Language wrappers](#12-language-wrappers)
13. [Validation](#13-validation)
14. [Continuous integration](#14-continuous-integration)
15. [Release pipeline](#15-release-pipeline)
16. [Versioning](#16-versioning)
17. [Project structure](#17-project-structure)
18. [Documentation index](#18-documentation-index)
19. [Contributing](#19-contributing)
20. [Known limitations](#20-known-limitations)
21. [FAQ](#21-faq)
22. [Consumed by](#22-consumed-by)
23. [License and author](#23-license-and-author)
24. [What's next](#24-whats-next)

---

## 1. At a glance

Every number below comes from the repository at tag `v1.3.1` and can be
reproduced with the commands under the table.

| # | Metric | Value | Where it comes from |
|---|--------|-------|---------------------|
| 1 | Registry version | 1.3.1 (tag `v1.3.1`, commit `e66509b`) | `VERSION`, `git rev-parse --short HEAD` |
| 2 | Actions | 2062 | `len(actions.json["actions"])` |
| 3 | Action types populated | 8 of 8 | 2021 DIVIDEND, 35 SPLIT, 1 each of the other six |
| 4 | Instruments (distinct ISINs) | 29 | distinct `isin` values |
| 5 | Rows by source | 2052 Yahoo Finance, 6 company press releases, 4 SEC filings | the `redistribution` field, section 5 |
| 6 | SEC corpus | 32 positives, 17 negatives | `tests/corpus/sec_symbol_change/manifest.json` |
| 7 | Extractor patterns | 34 compiled regexes | 25 symbol-change, 3 delisting, 2 effective-date, 4 filing anchors |
| 8 | Root tests | 1152 | 1157 collected, 5 marked `network` |
| 9 | Wrapper tests | Python 141, JavaScript 125, Go 90, Rust 108 + 1 doctest | `docs/facts.json`, section 12 |
| 10 | Validator layers | 7, plus 3 sub-checks | `tools/validate.py`, section 13 |
| 11 | Release gate | 6 gated commands | `scripts/release.sh`, section 15 |
| 12 | CI jobs in `validate.yml` | 13 | section 14 |
| 13 | Version sites | 8, all at 1.3.1 | `tools/check_version_consistency.py` |
| 14 | Release claims | 16, all verified | `tools/check_release_claims.py` |

Things a reader might expect that are **not** in v1.3.1:

| Expectation | Reality |
|-------------|---------|
| A registry command-line tool with subcommands | None. The executable surface is the tools, scripts and examples in section 11. |
| Committed SQL, CSV, TSV or Parquet files | None are committed. `tools/build.py` writes JSON, CSV and SQL on demand. TSV and Parquet are not produced (section 8 shows a one-line recipe). |
| A separate data licence file | There is no `DATA_LICENSE.md`. The position is in `docs/redistribution.md` (section 23). |
| Data sourced only from the SEC | 2052 of 2062 rows come from Yahoo Finance. Only 4 rows come from the SEC. |

<details>
<summary>Reproduce rows 1 to 14</summary>

```bash
cat VERSION && git rev-parse --short HEAD
python3 -c "import json,collections; a=json.load(open('actions.json'))['actions']; print(len(a), len({x['isin'] for x in a}), collections.Counter(x['action_type'] for x in a), collections.Counter(x['redistribution'] for x in a))"
python3 -c "import json; m=json.load(open('tests/corpus/sec_symbol_change/manifest.json')); print(len(m['positive']), len(m['negative']))"
grep -c "re.compile" tools/fetch_sec_edgar_actions.py
python3 -m pytest tests/ -q -m "not network" | tail -1      # 1152 = passed + skipped
python3 -m pytest tests/ --collect-only -q | tail -1         # 1157 collected
grep -cE 'gate python3|gate bash|gate cargo' scripts/release.sh
python3 -c "import re; t=open('.github/workflows/validate.yml').read(); print(len(re.findall(r'^  ([a-z0-9-]+):\s*$', t.split('\njobs:\n',1)[1], re.M)))"
python3 tools/check_version_consistency.py
python3 tools/check_release_claims.py "$(cat VERSION)" | tail -1
```

`grep -c "name:" .github/workflows/validate.yml` prints 37, because it
counts steps as well as jobs. Count top-level keys under `jobs:` instead.

</details>

---

## 2. Why this exists

**Prices are one table. Corporate actions are the dimension you join to
it.** A price series that ignores splits, dividends and delistings does
not describe what an investor experienced.

NVIDIA split 10-for-1 on 2024-06-10. Using the two bars pinned in the
repository's own tests (section 10):

| | First bar (2024-01-02) | Last bar (2024-06-28) | Return |
|---|---:|---:|---:|
| As traded (no registry) | 481.68 | 123.54 | **-74.35%** |
| Restated with the registry | 48.168 | 123.54 | **+156.48%** |

For a 10-for-1 split the arithmetic is `raw_return = (1 + true_return) / 10 - 1`.
A true gain of +700% therefore shows up as a loss of 20%. The error is
not noise. It is a sign flip.

### The 8 action types

| Type | What happened | Rows in v1.3.1 | What `impact` says today |
|------|---------------|---------------:|--------------------------|
| `SPLIT` | One share becomes several | 35 | `price_multiplier` = old/new, `share_multiplier` = new/old |
| `REVERSE_SPLIT` | Several shares become one | 1 | same rule (GE 1:8 gives 8.0 and 0.125) |
| `DIVIDEND` | Regular cash distribution | 2021 | `cash_adjustment` = amount per share |
| `SPECIAL_DIVIDEND` | One-off cash distribution | 1 | `cash_adjustment` = amount per share |
| `SYMBOL_CHANGE` | Ticker changes | 1 | none (1.0, 1.0, 0.0); old and new symbol are not recorded |
| `SPINOFF` | A subsidiary is distributed to holders | 1 | none (1.0, 1.0, 0.0); the spun-off security is not recorded |
| `DELISTING` | Security leaves its exchange | 1 | none (1.0, 1.0, 0.0) |
| `MERGER` | One company acquires another | 1 | placeholder (1.0, 1.0, 0.0) until the v1.4.0 conversion model |

### The lookahead problem

A backtest leaks the future in three ways, and the registry addresses
them unevenly.

1. **Unadjusted prices.** The split above. Addressed for splits and
   dividends by `impact` and `adjust_prices` (section 10).
2. **Knowing the event too early.** Every row has an `announcement`
   date, and each wrapper has `known_as_of(isin, date)`. For 2052 rows
   (99.5%) the announcement date is set equal to the ex-date, so the
   filter is conservative but not informative. For rows that carry a
   real announcement date, `known_as_of` returns the finished record,
   including its outcome (section 20).
3. **Dead securities.** A `DELISTING` row exists for one instrument.
   Survivorship coverage is a function of which instruments are loaded:
   29 today, all US-listed.

### What "first-class" means here

| Fact | In the schema today? | Caveat |
|------|----------------------|--------|
| Time | Yes: `announcement`, `ex_date`, `record_date`, `effective_date` | Only 6 rows carry a `record_date` |
| Impact | Yes: `impact.price_multiplier`, `share_multiplier`, `cash_adjustment` | Placeholders for 4 of the 8 types |
| Lineage | No | No field links an old symbol to a new one, a parent to a spun-off child, an acquirer to a target, or a retired ISIN to its successor |

---

## 3. Where to start

| Role | You want to | Read | Run |
|------|-------------|------|-----|
| Quant | Restate a price series for splits and dividends | [section 10](#10-worked-example-backtest-adjustment), `docs/action_types.md` | `python3 examples/backtest_adjustment.py --help` |
| Quant | Ask what was knowable on a date | `known_as_of` in [section 12](#12-language-wrappers), then [section 20](#20-known-limitations) | `reg.known_as_of(isin, date)` |
| Backtest reviewer | Audit a strategy for lookahead | [section 2](#2-why-this-exists), [section 9](#9-temporal-and-arithmetic-integrity), [section 20](#20-known-limitations) | |
| DB engineer | Load the registry into a database | [section 8](#8-flat-exports-json-csv-and-sql), [section 6](#6-the-registry-file) | `python3 tools/build.py --actions actions.json --output-dir dist` |
| DB engineer | Get Parquet or TSV | [section 8](#8-flat-exports-json-csv-and-sql) (DuckDB recipe) | |
| Data engineer | Add or refresh rows | [section 7](#7-the-sec-corpus-and-extractor), [section 19](#19-contributing), `scripts/README.md` | `bash scripts/run_update.sh --help` |
| Data engineer | Understand the weekly update | [section 14](#14-continuous-integration) | `.github/workflows/update-actions.yml` |
| Auditor | Trace a row to its source and its licence position | [section 6](#6-the-registry-file), [section 23](#23-license-and-author), `docs/redistribution.md` | |
| Auditor | See how rows are validated | [section 13](#13-validation), `docs/validation_layers.md` | `python3 tools/validate.py --help` |
| Wrapper author | Add or change a language binding | `docs/wrapper_contract.md`, `tests/wrapper_contract.json` | `python3 -m pytest tests/test_wrappers.py` |
| Maintainer | Cut a release | [section 15](#15-release-pipeline), [section 16](#16-versioning) | `scripts/release.sh X.Y.Z` |
| Contributor | Send a data fix | [section 19](#19-contributing), `CONTRIBUTING.md` section 10 | |
| Reader of this README | Reproduce a number | [section 1](#1-at-a-glance) | the block under the table |

---

## 4. Quick start

Clone and check out the tagged release:

```bash
git clone https://github.com/slimissa/corporate-actions.git
cd corporate-actions
git checkout v1.3.1
```

Validate it. The command below is the one CI runs. It uses the synthetic
fixtures shipped in `tests/fixtures/`, so it passes without any licensed
data:

```bash
python3 tools/validate.py \
  --actions actions.json --schema schema.json \
  --identifiers tests/fixtures/identifiers.json \
  --iso4217 tests/fixtures/iso4217.json \
  --exchange-calendar tests/fixtures/exchange_calendar.json \
  --min-actions 100 --no-strict-isin
```

```text
Loading Asset Identifiers registry...
  Loaded 10 ISINs
Loading ISO 4217 registry...
  Loaded 166 active currencies
Loading Exchange Calendar registry...
  Loaded 74 exchange MICs

Validating 2062 actions...

Warnings (2062): all ISINs missing from the synthetic fixture (29 distinct). This is expected without $LAS_DATA_HOME. See docs/data_sources.md.

OK: 2062 actions validated successfully.
Cross-reference: 0 actions checked, 2062 with unknown ISIN
All layers passed: schema, temporal, arithmetic, cross-reference, uniqueness, provenance, coverage
```

Read the last-but-one line carefully: against the fixture, **no ISIN is
cross-checked**. Run without `--no-strict-isin` against a real Asset
Identifiers file to get the enforcement (section 13).

The same four lines of intent in each language. Each snippet was compiled
and run against v1.3.1 and prints the same output (`2062 62`, then the
split-only restatement `1200 -> 120`, `120 -> 120`).

<details open>
<summary>Python</summary>

```python
# pip install is not available: the package is not published (section 12).
# From the repository root:  PYTHONPATH=wrappers/python python3 snippet.py
from corporate_actions_registry import CorporateActionsRegistry

reg = CorporateActionsRegistry("actions.json")
print(reg.count(), len(reg.by_isin("US67066G1040")))          # 2062 62
print(reg.by_action_id("US67066G1040-SPLIT-2024-06-10-10-1").ratio)   # 10:1

bars = [{"date": "2024-06-07", "raw": 1200.0}, {"date": "2024-06-10", "raw": 120.0}]
for bar in reg.adjust_prices("US67066G1040", bars, adjust_for={"SPLIT", "REVERSE_SPLIT"}):
    print(bar["date"], bar["raw"], round(bar["adjusted"], 4))

# by_ticker needs YOUR identifiers file. The repository does not ship one.
aapl = reg.by_ticker("AAPL", "XNAS", identifiers_path="my_identifiers.json")
```

</details>

<details>
<summary>JavaScript (Node 20 or newer)</summary>

```javascript
const { CorporateActionsRegistry } = require("./wrappers/javascript/src");

const reg = new CorporateActionsRegistry("actions.json");
console.log(reg.count(), reg.byIsin("US67066G1040").length);
console.log(reg.byActionId("US67066G1040-SPLIT-2024-06-10-10-1").ratio);

const bars = [{ date: "2024-06-07", raw: 1200.0 }, { date: "2024-06-10", raw: 120.0 }];
for (const bar of reg.adjustPrices("US67066G1040", bars, ["SPLIT", "REVERSE_SPLIT"])) {
  console.log(bar.date, bar.raw, bar.adjusted);
}

// byTicker needs YOUR identifiers file. The repository does not ship one.
const aapl = reg.byTicker("AAPL", "XNAS", "my_identifiers.json");
```

</details>

<details>
<summary>Go (1.21 or newer)</summary>

```go
package main

import (
	"fmt"
	"log"

	"github.com/slimissa/corporate-actions/wrappers/go/registry"
)

func main() {
	reg, err := registry.LoadRegistry("actions.json")
	if err != nil {
		log.Fatal(err)
	}
	fmt.Println(reg.Count(), len(reg.ByISIN("US67066G1040")))

	bars := []registry.PriceBar{{Date: "2024-06-07", Raw: 1200.0}, {Date: "2024-06-10", Raw: 120.0}}
	adjusted, err := reg.AdjustPrices("US67066G1040", bars, "SPLIT", "REVERSE_SPLIT")
	if err != nil {
		log.Fatal(err)
	}
	for _, b := range adjusted {
		fmt.Println(b.Date, b.Raw, b.Adjusted)
	}

	// ByTicker needs YOUR identifiers file. The repository does not ship one.
	aapl, err := reg.ByTicker("AAPL", "XNAS", "my_identifiers.json")
	_ = aapl
	_ = err
}
```

Only the tag `wrappers/go/v1.0.0` exists for the Go module. To use the
v1.3.1 code, point a `replace` directive at your checkout:
`replace github.com/slimissa/corporate-actions/wrappers/go => /path/to/corporate-actions/wrappers/go`.

</details>

<details>
<summary>Rust (cargo 1.78 or newer)</summary>

```rust
use corporate_actions_registry::{PriceBar, Registry};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let reg = Registry::load_from_file("actions.json")?;
    println!("{} {}", reg.count(), reg.by_isin("US67066G1040").len());

    let bars = vec![
        PriceBar { date: "2024-06-07".into(), raw: 1200.0 },
        PriceBar { date: "2024-06-10".into(), raw: 120.0 },
    ];
    for b in reg.adjust_prices("US67066G1040", &bars, Some(&["SPLIT", "REVERSE_SPLIT"]))? {
        println!("{} {} {}", b.date, b.raw, b.adjusted);
    }

    // by_ticker needs YOUR identifiers file. The repository does not ship one.
    let _aapl = reg.by_ticker("AAPL", "XNAS", Some("my_identifiers.json"))?;
    Ok(())
}
```

In `Cargo.toml`: `corporate-actions = { path = "/path/to/corporate-actions/wrappers/rust" }`.
The crate's `Cargo.lock` is lockfile format 4, which needs cargo 1.78 or
newer, although `Cargo.toml` declares `rust-version = "1.70"`.

</details>

**`by_ticker` and the identifiers file.** Resolving `(ticker, exchange)`
to an ISIN needs an Asset Identifiers file, which lives outside this
repository for licensing reasons. Point `CORP_ACTIONS_IDENTIFIERS_PATH`
(or `LAS_DATA_HOME`) at it, or pass the path as above. The minimal
accepted shape is `{"instruments": [{"isin": "...", "ticker": "...", "exchange": "..."}]}`.
Without a file the call raises (Python: `RuntimeError`).

**Roadmap note on `adjustment_factor`.** `adjust_prices` exists today and
is documented in section 10. A precomputed `adjustment_factor` is **not
implemented**. `docs/action_types.md` schedules it for v1.4.0 together
with the `MERGER` conversion model, and tells consumers of `MERGER` rows
not to use their `impact` block for adjustment until then.

---

## 5. The data model: three layers

```
 RAW                         CURATED                        DERIVED
 ---------------------       ---------------------------    -------------------------------
 actions.json  (truth)  -->  tools/build.py output     -->  future: adjustment_factor and an
 schema.json                   actions.dist.json              Adjusted Price Cache (v1.4.0,
 _removed_actions.json         actions.min.json               no code yet)
                               actions.csv
 Written by humans and         actions.sql                  Today the derived values live
 fetchers, then guarded        actions.meta.json            inside the raw file: impact,
 by tools/validate.py          (not committed)              redistribution, action_id
```

**RAW.** `actions.json` is the only file a human edits. `schema.json`
defines it. `_removed_actions.json` is the reject list: actions that were
deliberately removed and must not be merged back by
`tools/merge_fetched.py`. The weekly workflow does not use that script
(section 14).

**CURATED.** Five build outputs, written to a directory you choose and
excluded from git: `actions.dist.json` (pretty), `actions.min.json`
(compact), `actions.csv`, `actions.sql`, `actions.meta.json`. Beside them
sit two vendored sibling snapshots (`tools/iso4217_snapshot.json`,
`tools/exchange_calendar_snapshot.json`) and three synthetic fixtures
(`tests/fixtures/*.json`). The wrappers do **not** keep their own copy of
the data. They read `actions.json` at run time.

**DERIVED.** Three values are derived by scripts yet stored in the raw
file, so the boundary between layers is blurred today:

| Field | Derived by | Rule |
|-------|------------|------|
| `impact` | `tools/derive_impacts.py` | from `ratio` or `amount` (section 9) |
| `redistribution` | `tools/derive_redistribution.py` | from `provenance.source`, below |
| `action_id` | `tools/rewrite_action_ids.py` (one-shot) | `{isin}-{action_type}-{effective_date}-{discriminator}` |

### The redistribution fail-safe

`redistribution_for(source)` maps a provenance string to one of four
categories, first match wins:

| Order | `provenance.source` | Category |
|------:|---------------------|----------|
| 1 | empty or missing | `restricted` |
| 2 | exactly `SEC EDGAR`, or names an SEC form (8-K, 10-K, 10-Q, S-4, 25-NSE, Form 25, Form 8, Form 10) | `public-domain` |
| 3 | starts with `Yahoo Finance` | `secondary-source` |
| 4 | contains "press release" | `facts-only` |
| 5 | contains "exchange" and "announcement" | `facts-only` |
| 6 | anything else | `restricted` |

`restricted` is the fail-safe: an unknown source is treated as
non-redistributable, and layer 5b of the validator rejects any row that
ends up `restricted`. So a new source cannot enter the registry until
someone writes a mapping rule for it on purpose. Counts in v1.3.1:
2052 `secondary-source`, 6 `facts-only`, 4 `public-domain`.

---

## 6. The registry file

`actions.json` has two top-level keys: `meta` (version, `generated_at`,
`updated_at`, `source`, `notes`) and `actions` (the array). The array is
in insertion order, not sorted.

The four records below are copied verbatim from v1.3.1 and trimmed of
nothing. Comments mark what to know before trusting them.

### SPLIT: NVIDIA 10:1

```json
{
  "isin": "US67066G1040",
  "action_id": "US67066G1040-SPLIT-2024-06-10-10-1",
  "action_type": "SPLIT",
  "ratio": "10:1",
  "dates": {
    "announcement": "2024-05-22",
    "ex_date": "2024-06-10",
    "record_date": "2024-06-07",
    "effective_date": "2024-06-10"
  },
  "status": "COMPLETED",
  "provenance": {
    "source": "NVIDIA Corp press release",
    "source_url": "https://nvidianews.nvidia.com/news/nvidia-announces-ten-for-one-forward-stock-split"
  },
  "impact": { "price_multiplier": 0.1, "share_multiplier": 10.0, "cash_adjustment": 0.0 },
  "redistribution": "facts-only"
}
```

Known defect: NVIDIA's 8-K of 2024-05-22 says holders of record **as of
the close on 2024-06-06** receive the extra shares. `record_date` here
says 2024-06-07 (section 20).

### DIVIDEND: Apple, May 2024

```json
{
  "isin": "US0378331005",
  "action_id": "US0378331005-DIVIDEND-2024-05-16-0.2500",
  "action_type": "DIVIDEND",
  "amount": 0.25,
  "currency": "USD",
  "dates": {
    "announcement": "2024-05-02",
    "ex_date": "2024-05-10",
    "record_date": "2024-05-13",
    "effective_date": "2024-05-16"
  },
  "status": "COMPLETED",
  "provenance": {
    "source": "Apple Inc. press release",
    "source_url": "https://www.apple.com/newsroom/2024/05/apple-reports-second-quarter-results/"
  },
  "impact": { "price_multiplier": 1.0, "share_multiplier": 1.0, "cash_adjustment": 0.25 },
  "redistribution": "facts-only"
}
```

Note that for this hand-curated row `effective_date` is the **payment
date** (and so is the date in the `action_id`). For the 2052 Yahoo rows
`effective_date` equals the ex-date. The same field means two things
(section 20).

### SYMBOL_CHANGE: Facebook to Meta

```json
{
  "isin": "US30303M1027",
  "action_id": "US30303M1027-SYMBOL_CHANGE-2022-06-09-SYMBOL",
  "action_type": "SYMBOL_CHANGE",
  "dates": { "announcement": "2022-06-09", "effective_date": "2022-06-09" },
  "status": "COMPLETED",
  "provenance": {
    "source": "Meta Platforms, Inc. press release",
    "source_url": "https://about.fb.com/news/2022/06/facebook-is-now-meta/"
  },
  "impact": { "price_multiplier": 1.0, "share_multiplier": 1.0, "cash_adjustment": 0.0 },
  "redistribution": "facts-only"
}
```

Two things to see. The record never says **FB** or **META**: the old and
new symbols are not fields of the schema, so the row proves that
something happened to this ISIN on 2022-06-09 and nothing more. And the
announcement date is wrong: the registry's own corpus file
`pos_01_meta_fb_to_meta_8k.html` is an 8-K whose report date is
2022-05-31.

### DELISTING: Twitter

```json
{
  "isin": "US90184L1026",
  "action_id": "US90184L1026-DELISTING-2022-10-28-DELISTED",
  "action_type": "DELISTING",
  "dates": { "announcement": "2022-10-27", "effective_date": "2022-10-28" },
  "status": "COMPLETED",
  "provenance": {
    "source": "Twitter, Inc. Form 25-NSE (notification of removal from listing)",
    "source_url": "https://www.sec.gov/Archives/edgar/data/1418091/000087666122000890/xslF25X02/primary_doc.xml"
  },
  "impact": { "price_multiplier": 1.0, "share_multiplier": 1.0, "cash_adjustment": 0.0 },
  "redistribution": "public-domain"
}
```

A `DELISTING` carries no `ex_date` and no `record_date` (the validator
rejects both). It does not say why the security left the exchange or what
holders received.

### Field reference

| Field | Type | Required | Meaning |
|-------|------|:--------:|---------|
| `isin` | string | yes | Instrument identifier; the join key to Asset Identifiers |
| `action_id` | string | yes | `{isin}-{action_type}-{effective_date}-{discriminator}`; unique |
| `action_type` | enum | yes | One of the 8 types in section 2 |
| `ratio` | string `^\d+:\d+$` | splits | `"10:1"` forward, `"1:8"` reverse |
| `amount` | number | dividends | Cash per share, positive |
| `currency` | string | dividends | ISO 4217 code; all 2022 dividend rows are `USD` |
| `dates.announcement` | date | yes | When the action became public |
| `dates.ex_date` | date or null | no | First day trading without the entitlement |
| `dates.record_date` | date or null | no | Holder-of-record date |
| `dates.effective_date` | date | yes | Execution date for splits; payment date for hand-curated dividends; ex-date for Yahoo rows |
| `status` | enum | yes | `COMPLETED`, `PENDING`, `CANCELLED` |
| `provenance.source` | string | yes | Human label; drives `redistribution` |
| `provenance.source_url` | URL | yes | `http(s)` link to the source |
| `provenance.verification_source` | string | no | Second source, when one was used |
| `impact.price_multiplier` | number | derived | Multiply earlier prices by this |
| `impact.share_multiplier` | number | derived | Multiply earlier share counts by this |
| `impact.cash_adjustment` | number | derived | Cash per share to subtract from earlier prices |
| `redistribution` | enum | validator | `public-domain`, `facts-only`, `secondary-source`; `restricted` is rejected |

The schema marks `isin`, `action_id`, `action_type`, `dates`, `status` and
`provenance` as required, and forbids unknown properties. `redistribution`
is optional in the schema but required by the validator (layer 5b). There
is no `exchange` field, which matters in section 13.

---

## 7. The SEC corpus and extractor

`tools/fetch_sec_edgar_actions.py` reads 8-K filings from SEC EDGAR and
proposes `SYMBOL_CHANGE` and `DELISTING` rows. It is a set of regular
expressions plus guards, and the corpus is how its behaviour is pinned.

### The extractor

It holds **34 compiled regular expressions**:

| Group | Count | Job |
|-------|------:|-----|
| Strong symbol-change triggers | 23 | Phrases such as "will begin trading under the ticker symbol" |
| Weak symbol-change triggers | 2 | Looser phrasing; only accepted next to a filing anchor and if the symbol is not a common English word |
| Delisting triggers | 3 | "will be delisted from", "delisted from [exchange]", "intends to delist" |
| Effective-date patterns | 2 | Pull the date out of the sentence |
| Filing anchors | 4 | Items 3.01, 5.03, 7.01 and 8.01 |

A 158-word blocklist rejects candidate symbols that are ordinary English
words. v1.3.1 added 8 patterns (HTML entities, missing spaces, "commenced
trading under the ticker symbol", "ticker symbol has changed from X to Y")
and a guard that rejects matches in cover-page context.

What it extracts is the **new** symbol only. The old symbol is used for a
comparison and then dropped, which is why a `SYMBOL_CHANGE` row has no
lineage (section 6).

### The corpus

`tests/corpus/sec_symbol_change/` holds 49 raw 8-K documents and a
`manifest.json` that labels them.

| Class | Count | What the manifest says they are |
|-------|------:|---------------------------------|
| Positives | 32 | Filings announcing a symbol change, each with the expected new symbol |
| Negatives | 17 | 8 earnings releases, and one each of: dividend declaration, split announcement, note issuance, debt delisting, executive departure, an OTC cross-listing, a units cover page; 2 still carry a placeholder reason |

The negatives exist to stop false positives: cover pages list a "Trading
Symbol(s)" table, earnings releases mention the ticker, notes trade under
symbols such as `FI27`. The manifest labels one cross-listing and one
units cover page. No negative is labelled as a warrant change, although
the changelog describes warrant traps.

Measured result: **32 of 32 positives extracted, 0 of 17 negatives
matched** (`test_corpus_extraction_accuracy`). Read that as a regression
guarantee, not an accuracy estimate. The corpus is the specification the
patterns were written against ("add it here before fixing the extractor"),
so there is no held-out set.

Housekeeping the corpus still needs, all visible in the manifest: three
files whose `pos_` or `neg_` prefix disagrees with their manifest class,
two negatives whose `reason` is the placeholder `<FILL IN>`, two
`pending` trap classes with no real filing yet, and `BASELINE.md` plus the
corpus `README.md` still describing an earlier 2-positive, 9-negative
corpus.

### `fetch_by_accession.py` and the XBRL fix

`scripts/corpus/fetch_by_accession.py <cik> <accession> <label>` downloads
one filing by accession number and adds a manifest entry. Until v1.3.0 it
could pick the inline-XBRL viewer page `R1.htm`, which has no prose. It
now prefers the main 8-K document (a filename containing `8k`), skips
viewer pages, and refuses to overwrite an existing corpus file unless
`CORPUS_FORCE=1` is set.

### The grep-first discipline

Before a filing is classified, read every sentence that contains
"symbol". The corpus guide asks for exactly that (step 3 of "Adding a
filing"), and it sets one rule above the others: **never change a
filing's class to make a failing test pass.** Either the extractor is
wrong, or the label is wrong, and you must find out which.

The extractor is not wired into the weekly update. The 4 SEC-sourced rows
in `actions.json` were added in v1.3.0 (see `CHANGELOG.md`).

---

## 8. Flat exports: JSON, CSV and SQL

Nothing flat is committed. Build the files when you need them:

```bash
python3 tools/build.py --actions actions.json --output-dir dist
python3 tools/build.py --actions actions.json --output-dir dist --check   # CI: outputs match the data
```

| File | Size (v1.3.1) | Contents |
|------|--------------:|----------|
| `actions.dist.json` | 1,434,018 bytes | Pretty-printed copy |
| `actions.min.json` | 1,018,455 bytes | Compact copy |
| `actions.csv` | 449,948 bytes | 2062 rows plus header, CRLF line endings |
| `actions.sql` | 594,775 bytes | `CREATE TABLE` plus one `INSERT` per row |
| `actions.meta.json` | 48 bytes | Build metadata |

### CSV

One row per action, nested objects flattened with an underscore prefix.
The 18 columns are `action_id, action_type, amount, currency,
dates_announcement, dates_effective_date, dates_ex_date, dates_record_date,
impact_cash_adjustment, impact_price_multiplier, impact_share_multiplier,
isin, provenance_source, provenance_source_url,
provenance_verification_source, ratio, redistribution, status`.
**The `redistribution` column is present**, so licence position travels
with the data.

### SQL

`actions.sql` creates a table `corporate_actions` with 17 columns
(`action_id, isin, action_type, announcement_date, ex_date, record_date,
effective_date, ratio, amount, currency, status, source, source_url,
verification_source, price_multiplier, share_multiplier,
cash_adjustment`). **It has no `redistribution` column.** Anyone who
loads only the SQL loses the licence category for every row. Loaded into
SQLite it holds 2062 rows.

### TSV and Parquet

Neither format is produced. DuckDB converts the CSV in one statement
each (run against v1.3.1: 2062 rows, 58,761-byte Parquet, 447,881-byte
TSV):

```sql
COPY (SELECT * FROM read_csv_auto('dist/actions.csv'))
  TO 'dist/actions.parquet' (FORMAT PARQUET);
COPY (SELECT * FROM read_csv_auto('dist/actions.csv'))
  TO 'dist/actions.tsv' (FORMAT CSV, DELIMITER '\t', HEADER);
```

`docs/redistribution.md` lists Parquet among the derived exports. It is
not one of them yet.

---

## 9. Temporal and arithmetic integrity

### What the validator enforces about time

| Rule | Applies to |
|------|-----------|
| `announcement <= effective_date` | all types |
| `announcement <= ex_date` when `ex_date` is set | splits, reverse splits, dividends, spin-offs |
| `ex_date == effective_date` | splits, reverse splits, spin-offs |
| `record_date <= ex_date` | splits, reverse splits |
| `ex_date < record_date` (strictly) and `record_date <= effective_date` | dividends, special dividends |
| no `ex_date`, no `record_date` | delistings |

### What it does not enforce

* **No weekend or trading-day check.** There is no weekend roll-forward
  and no status such as `ROLLED_TO_MONDAY` anywhere in the code. The
  registry currently contains 0 weekend ex-dates and 0 weekend effective
  dates, and no code enforces that. `docs/roadmap.md` lists an "ex-date trading-day check"
  as planned work. It needs an `exchange` field the schema does not have.
* **The dividend rule is stricter than the market.** Since US settlement
  moved to T+1 on 2024-05-28, the ex-date of a US dividend equals its
  record date. NVIDIA's 8-K of 2024-05-22 gives 2024-06-11 as the record
  date of its June 2024 dividend, and the registry's ex-date for that
  dividend is also 2024-06-11. Adding that correct record date makes the
  validator fail with `ex_date (2024-06-11) must be before record_date
  (2024-06-11)`. Only 6 rows carry a `record_date`, so the rule has not fired on real data yet.

### Arithmetic: what is checked, and where

The validator's arithmetic layer checks **form**: a split needs a ratio of
the shape `N:M` with positive integers, a dividend needs a positive
numeric `amount`. It does **not** check that `impact` agrees with `ratio`
or `amount`. That invariant is enforced by derivation, not by validation:

| Quantity | Rule | Violations in v1.3.1 |
|----------|------|---------------------:|
| `price_multiplier` of a split `N:M` | `M / N` | 0 |
| `share_multiplier` of a split `N:M` | `N / M` | 0 |
| `cash_adjustment` of a dividend | equals `amount` | 0 |

`tools/derive_impacts.py` writes `impact`, and `--check` compares it with
what is on disk. The CI and the release gate do not run that check; the
`impact` block is protected by `tests/test_derive_impacts.py` and by the
fact that nobody is meant to hand-edit it.

---
## 10. Worked example: backtest adjustment

The task: restate NVIDIA's price history across the 2024-06-10 split, so
that a return computed across it means something.

The inputs are two bars. The prices are the values pinned in
`tests/test_backtest_adjustment.py` (48.168 split-adjusted on the first
bar, 481.68 as traded, and 123.54 on the last), not live data. The
dates are the ends of the window the test uses (`--start 2024-01-02
--end 2024-07-01`, end exclusive, so the last bar is 2024-06-28). The
split comes from `actions.json`.

```sql
-- DuckDB 2.0.1, run from the repository root
CREATE VIEW splits AS
SELECT a.isin               AS isin,
       a.action_id          AS action_id,
       a.ratio              AS ratio,
       CAST(a.dates.ex_date AS DATE) AS ex_date,
       a.impact.price_multiplier     AS price_multiplier
FROM (SELECT unnest(actions) AS a FROM read_json_auto('actions.json'))
WHERE a.action_type IN ('SPLIT', 'REVERSE_SPLIT');

CREATE TABLE bars (isin VARCHAR, bar_date DATE, raw DOUBLE);
INSERT INTO bars VALUES
  ('US67066G1040', DATE '2024-01-02', 481.68),
  ('US67066G1040', DATE '2024-06-28', 123.54);

CREATE VIEW adjusted AS
SELECT b.bar_date,
       b.raw,
       COALESCE(exp(sum(ln(s.price_multiplier))), 1.0)         AS factor,
       b.raw * COALESCE(exp(sum(ln(s.price_multiplier))), 1.0) AS adjusted
FROM bars b
LEFT JOIN splits s ON s.isin = b.isin AND s.ex_date > b.bar_date
GROUP BY b.bar_date, b.raw;

SELECT bar_date, raw, round(factor, 4) AS factor, round(adjusted, 3) AS adjusted
FROM adjusted ORDER BY bar_date;

SELECT round((max(raw) FILTER (WHERE bar_date = DATE '2024-06-28')
            / max(raw) FILTER (WHERE bar_date = DATE '2024-01-02') - 1) * 100, 2) AS naive_return_pct,
       round((max(adjusted) FILTER (WHERE bar_date = DATE '2024-06-28')
            / max(adjusted) FILTER (WHERE bar_date = DATE '2024-01-02') - 1) * 100, 2) AS adjusted_return_pct
FROM adjusted;
```

Output, as printed by the run against v1.3.1:

```text
bar_date    raw     factor  adjusted
2024-01-02  481.68  0.1     48.168
2024-06-28  123.54  1.0     123.54

naive_return_pct  adjusted_return_pct
-74.35            156.48
```

The join condition is the whole idea: a bar is multiplied by the
`price_multiplier` of every split whose ex-date falls **after** the bar.
The first bar precedes the split, so it picks up the 0.1; the last bar
follows it, so it picks up nothing.

The Python wrapper gives the same answer when asked for splits only:

```python
reg.adjust_prices("US67066G1040",
                  [{"date": "2024-01-02", "raw": 481.68}, {"date": "2024-06-28", "raw": 123.54}],
                  adjust_for={"SPLIT", "REVERSE_SPLIT"})
# [{'date': '2024-01-02', 'raw': 481.68, 'adjusted': 48.168, 'applied_action_ids': ['US67066G1040-SPLIT-2024-06-10-10-1']},
#  {'date': '2024-06-28', 'raw': 123.54, 'adjusted': 123.54, 'applied_action_ids': []}]
```

Three cautions before you reuse this:

1. **Feed it as-traded prices.** Many price libraries already return
   split-adjusted closes. Adjusting those again applies the split twice.
2. **Calling `adjust_prices` without `adjust_for` also subtracts
   dividends.** The wrappers apply multipliers and cash amounts one
   after the other, in the order the registry stores them, and a
   subtraction does not commute with a multiplication (the contract,
   section 4.10, says the order does not matter). For the first bar above
   the default gives 47.5876. The contract's own formula, all multipliers
   first and then all cash, gives 47.584 (section 20).
3. **It uses every action after the bar, including ones announced after
   your backtest date.** The adjusted level of a past bar changes every
   time a new dividend is appended. Fine for returns; not point-in-time
   for price levels.

`examples/backtest_adjustment.py` does the same thing end to end for any
ticker, fetching prices with `yfinance`. It needs network access and an
identifiers file.

---

## 11. Command-line interface

**There is no registry CLI.** There are no subcommands and no output
modes to document at the registry level. What the repository ships is a
set of single-purpose programs, grouped below. All of them use the same
four exit codes.

| Code | Meaning |
|-----:|---------|
| 0 | Success |
| 1 | Data error: malformed input, validation failure, drift |
| 2 | Usage error: bad flag, missing argument |
| 3 | External failure: file not found, network, sibling registry |

### Tools (`tools/`, 17 programs)

| Program | Job | Notes |
|---------|-----|-------|
| `validate.py` | Run the validator | `--strict-isin` is the default; `--no-strict-isin`, `--min-actions`, `--identifiers`, `--iso4217`, `--exchange-calendar` |
| `build.py` | Write JSON, CSV and SQL exports | `--check` verifies outputs are current |
| `derive_impacts.py` | Compute `impact` from `ratio` and `amount` | `--check` compares with disk, writes nothing |
| `derive_redistribution.py` | Compute `redistribution` from `provenance.source` | |
| `rewrite_action_ids.py` | Rewrite every `action_id` to the canonical form | One-shot |
| `merge_fetched.py` | Merge fetched rows, rejecting duplicates and reject-list entries | Used by `run_update.sh` |
| `fetch_yahoo_actions.py` | Fetch splits and dividends from Yahoo Finance | Network; identifiers file |
| `fetch_sec_edgar_actions.py` | Propose `SYMBOL_CHANGE` and `DELISTING` rows from 8-Ks | Network; identifiers file |
| `update_facts.py` | Recompute `docs/facts.json` | `--check` for CI |
| `check_doc_facts.py` | Docs agree with `docs/facts.json` | |
| `check_sibling_versions.py` | Pinned sibling versions agree across files | |
| `check_version_consistency.py` | The 8 version sites agree | |
| `check_release_claims.py` | Every claim in `release_claims.json` holds | |
| `check_snapshot_freshness.py` | Vendored snapshots are inside their review window | Date based |
| `check_iso4217_current.py` | Snapshot against the live ISO 4217 registry | Network; `--strict` |
| `check_exchange_calendar_current.py` | Snapshot against the live Exchange Calendar | Network; `--strict` |
| `check_mojibake.py` | No encoding damage or unclosed fences in docs | |

`tools/` also holds three libraries that are not programs: `io_utils.py`,
`rate_limit.py` and `__init__.py`.

### Scripts (`scripts/`)

| Script | Job |
|--------|-----|
| `release.sh X.Y.Z` | The release pipeline (section 15) |
| `run_update.sh` | Fetch, merge, derive, validate; flags such as `--commit`, `--tag`, `--skip-*` |
| `sync_counts.sh` | Rewrite counts in docs from the data |
| `pre-commit-check.sh` | The checks the git hook runs |
| `notify_on_change.py` | Report when `actions.json` changed since last run |
| `fix_duplicates.py` | One-shot repair of two known duplicate pairs |
| `corpus/fetch_corpus.py`, `corpus/fetch_by_accession.py` | Add 8-K filings to the corpus |

### Examples (`examples/`)

`python_lookup.py`, `javascript_lookup.js`, `go_lookup.go` and
`rust_lookup.rs` are the same lookup program in four languages. They share
`--actions`, `--isin`, `--action-id`, `--action-type`, `--date-range`,
`--date-field` and `--summary`, and reject a flag-looking value with exit
code 2. `backtest_adjustment.py` is the price example from section 10.

```bash
python3 examples/python_lookup.py --actions actions.json --isin US0378331005 --summary
cd wrappers/rust && cargo run -q --example rust_lookup -- --actions ../../actions.json
```

The Rust example needs `--actions`; a bare positional path is rejected.
There are two copies of `rust_lookup.rs` (`examples/` and
`wrappers/rust/examples/`) and they differ.

---

## 12. Language wrappers

Four wrappers read `actions.json` and expose the same operations. None
of them is published to a package registry: the names
`corporate-actions-registry` (PyPI and npm) and `corporate-actions`
(crates.io) returned "not found" when checked, and the Go module has a
single tag, `wrappers/go/v1.0.0`.

| Language | Wrapper tests | Runtime dependencies | Entry point |
|----------|---------------|----------------------|-------------|
| Python | see below | none (`dependencies = []`) | `wrappers/python/corporate_actions_registry/` |
| JavaScript | see below | none; Node 20 or newer | `wrappers/javascript/src/index.js` |
| Go | see below | none; Go 1.21 or newer | `wrappers/go/registry/` |
| Rust | see below | `serde`, `serde_json`, `thiserror` | `wrappers/rust/src/lib.rs` |

| Wrapper | Tests | Counted with |
|---------|-------|--------------|
| Python wrapper | ✅ 141 tests | `python3 -m pytest wrappers/python/tests -q` |
| JavaScript wrapper | ✅ 125 tests | `npm test` in `wrappers/javascript` |
| Go wrapper | ✅ 90 tests | `go test ./registry -v` (90 top-level, plus 36 subtests) |
| Rust wrapper | ✅ 108 tests + 1 doctest | `cargo test` in `wrappers/rust` |

All four counts equal `docs/facts.json` and were re-run for this README.
The Python, JavaScript and Go wrappers have no dependencies; the Rust
crate does, so "zero runtime dependencies" is a claim about three of the
four.

### One API, four spellings

| Operation | Python | JavaScript | Go | Rust |
|-----------|--------|------------|----|------|
| Load | `CorporateActionsRegistry(path)` | `new CorporateActionsRegistry(path)` | `registry.LoadRegistry(path)` | `Registry::load_from_file(path)` |
| By ISIN | `by_isin` | `byIsin` | `ByISIN` | `by_isin` |
| By action id | `by_action_id` | `byActionId` | `ByActionID` | `by_action_id` |
| By type | `by_action_type` | `byActionType` | `ByActionType` | `by_action_type` |
| By date range | `by_date_range` | `byDateRange` | `ByDateRange` | `by_date_range` |
| By ticker | `by_ticker` | `byTicker` | `ByTicker` | `by_ticker` |
| What was known | `known_as_of` | `knownAsOf` | `KnownAsOf` | `known_as_of` |
| Restate prices | `adjust_prices` | `adjustPrices` | `AdjustPrices` | `adjust_prices` |
| All actions | `all_actions` | `allActions` | `AllActions` | `all_actions` |
| All types | `all_action_types` | `allActionTypes` | `AllActionTypes` | `all_action_types` |
| Count | `count` | `count` | `Count` | `count` |
| Serialize | `to_dict`, `save` | `toJSON`, `save` | `ToJSON`, `Save` | `to_json`, `save` |

The spelling is the only intended difference. The argument shapes differ
where the language forces them: the set of types to adjust for is a
keyword `adjust_for` (a set) in Python, a third positional array in
JavaScript, variadic strings in Go, and an `Option<&[&str]>` in Rust.

What keeps them aligned: `docs/wrapper_contract.md` states every
operation, `tests/wrapper_contract.json` holds shared fixtures that each
language's tests replay, and `tests/test_wrappers.py`,
`tests/test_contract_surface.py` and
`tests/test_cross_language_redistribution.py` exercise all four from one
test run.

---

## 13. Validation

`tools/validate.py` is the gatekeeper. It runs seven layers, and three
sub-checks that belong to layers, over every action and prints every
failure in one report. `docs/validation_layers.md` specifies each layer.

| # | Layer | Catches |
|--:|-------|---------|
| 1 | Schema | Wrong types, missing fields, unknown fields, bad enums, bad date formats (checked against `schema.json`) |
| 2 | Temporal | Date ordering rules (section 9) |
| 3 | Arithmetic | A split without a well-formed ratio, a dividend without a positive amount |
| 4 | Cross-reference | ISIN not in Asset Identifiers, currency not an active ISO 4217 code, exchange not in the Exchange Calendar |
| 5 | Uniqueness | Duplicate `action_id` |
| 6 | Provenance | Missing or non-HTTP(S) `source_url` |
| 7 | Coverage | Fewer actions than the floor (`--min-actions`) |
| 3b | Action id format | An `action_id` that does not match the canonical shape for its type |
| 5b | Redistribution | A missing value, or `restricted` |
| 6b | Semantic uniqueness | Near-duplicates: same instrument and type, close dates, same amount |

### Cross-registry checks

| Sibling | What is checked | State in v1.3.1 |
|---------|-----------------|-----------------|
| Asset Identifiers (schema 1.2.1) | `isin` exists | Enforced by default (`--strict-isin`). CI and the release gate pass `--no-strict-isin`, and CI uses a 10-ISIN synthetic fixture, so **0 of 2062 ISINs are actually verified in CI** |
| ISO 4217 (v1.9.4) | A dividend `currency` is an active code | Enforced against a vendored snapshot |
| Exchange Calendar (v2.27.0) | An action's `exchange` is a known MIC | **Inert.** The schema has no `exchange` field, so the check never runs on data |
| ISO 3166, ISO 10383 | | Not checked. This registry's data does not reference them |

**`--strict-isin` is the default** (ADR 0002, accepted 2026-10-24, in
`docs/decisions/`). Production runs error on any ISIN missing from the
real registry; CI validates against a synthetic fixture and therefore has
to pass `--no-strict-isin` on purpose. The cost is that a bare
`python3 tools/validate.py` fails unless it can find a real Asset
Identifiers file, through `$LAS_DATA_HOME` or a sibling checkout at
`../asset-identifiers/`. The release gate has the same dependency: on a
machine without one it exits 3.

An ISIN check digit is valid for all 29 instruments, and that is not
enough: a wrong-instrument error such as the one in section 20 carries a
perfectly valid check digit.

---

## 14. Continuous integration

`.github/workflows/validate.yml` runs on every push and pull request to
`main` and on manual dispatch. It has **13 jobs**, none of which depends
on another:

| Job | What it does |
|-----|--------------|
| `validator` | Validates `actions.json`, with several sanity assertions |
| `docs-facts` | `check_doc_facts.py`, `check_sibling_versions.py`, `update_facts.py --check` |
| `build-artifacts` | Builds the exports and verifies them with `build.py --check` |
| `lint` | `ruff check` on tests, tools, examples and scripts; `check_mojibake.py` |
| `python` | Root tests with `-m "not network"` (the 5 network tests never run in CI), the Python wrapper suite in `wrappers/python`, then `tests/test_run_update.sh` |
| `javascript` | `npm test` on Node 20 |
| `go` | `go test ./registry` on Go 1.21 |
| `rust` | `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test` |
| `validate-actions` | Runs `tools/validate.py` with the fixtures |
| `check-cross-registry` | **Live.** `check_iso4217_current.py --strict` and `check_exchange_calendar_current.py --strict` against the upstream registries |
| `check-release-claims` | `check_release_claims.py` for the current `VERSION` |
| `check-version-consistency` | The 8 version sites agree |
| `check-snapshot-freshness` | Snapshots are inside their review window |

**The live job is red whenever upstream moves.** It compares the vendored
snapshots with the sibling registries as they are today and fails on any
difference in version or code set. That is deliberate, and it means CI can
turn red on a pull request that touches neither registry. When it does,
refresh the snapshots (`tools/*_snapshot.json`) and the pinned versions in
`tools/sibling_versions.json`.

Two scheduled workflows sit beside it:

| Workflow | Schedule | What it does |
|----------|----------|--------------|
| `check-sources.yml` | weekly (Monday 06:00 UTC) | Probes Yahoo Finance, SEC EDGAR full-text search and a Nasdaq dividends API (the Nasdaq fetcher itself was removed in v1.0.1) |
| `update-actions.yml` | weekly (Monday 07:00 UTC) | Fetches Yahoo data, merges it with an inline fuzzy de-duplication, derives impacts, runs the tests and opens a pull request |

`update-actions.yml` does **not** call `tools/merge_fetched.py`, so it does
not consult `_removed_actions.json`. A row that was deliberately removed
can be proposed again. The validator job catches an exact `action_id`
match, but a merge that differs in key is not blocked at the source.

---

## 15. Release pipeline

`scripts/release.sh X.Y.Z` is the one way to cut a release. It is
deterministic: the same inputs give the same commits, and it stops on the
first failure.

1. **Preconditions.** Fetch `origin`, require branch `main`, a clean
   tree, and no existing tag `vX.Y.Z`.
2. **Version sites.** Refuse if `VERSION` already says `X.Y.Z`, then write
   the new version to `VERSION`, `actions.json`, the Python
   `pyproject.toml` and `__init__.py`, `package.json`, `Cargo.toml` and
   the README badge. `CHANGELOG.md` must already contain `## [X.Y.Z]`.
3. **Regenerate.** `tools/update_facts.py`, then `scripts/sync_counts.sh`.
4. **Gate** (6 commands; the script stops if any fails):

   ```text
   gate python3 tools/check_version_consistency.py
   gate python3 tools/check_release_claims.py "$VERSION"
   gate python3 tools/validate.py --actions actions.json --schema schema.json --no-strict-isin
   gate python3 tools/check_snapshot_freshness.py
   gate python3 tools/check_mojibake.py
   gate python3 -m pytest tests/ -q -m "not network"
   ```

5. **Commit and push** to `main`.
6. **Wait for CI** with the `gh` CLI; fail if the run fails.
7. **Tag and push** an annotated `vX.Y.Z`.

Things to know before you run it:

* The gate runs the root tests only. The Go, JavaScript and Rust wrapper
  suites run in CI after the push (step 6), and the Python wrapper suite
  in `wrappers/python/tests` runs in CI too. The gate does not run
  `check_doc_facts.py` directly; step 3 does, through `sync_counts.sh`.
* The validate step needs an Asset Identifiers file, as in section 13.
* `release_claims.json` needs a block for the new version or step 4 fails.
* Step 5 uses `git add -A` and pushes straight to `main`, whereas
  `CONTRIBUTING.md` describes feature branches and pull requests for
  everything else.
* If the live cross-registry job is red, step 6 will fail the release.

---

## 16. Versioning

The registry follows [Semantic Versioning](https://semver.org/). One
number covers the data, the schema and all four wrappers, and it is
written in **8 places** that must agree:

| # | Site | Form |
|--:|------|------|
| 1 | `VERSION` | `1.3.1` |
| 2 | `CHANGELOG.md` | top released heading `## [1.3.1] - 2026-11-16` |
| 3 | `actions.json` | `meta.version` |
| 4 | `wrappers/python/pyproject.toml` | `version = "1.3.1"` |
| 5 | `wrappers/python/corporate_actions_registry/__init__.py` | `__version__` |
| 6 | `wrappers/javascript/package.json` | `"version"` |
| 7 | `wrappers/rust/Cargo.toml` | `version = "1.3.1"` |
| 8 | `README.md` | badge `registry-1.3.1-orange` |

`python3 tools/check_version_consistency.py` prints `OK: all 8 version
sites say 1.3.1`. `schema.json` carries no version, and the Go module is
versioned only by git tags.

### Sibling versions

The registry depends on three siblings. Two of them are vendored as
snapshots and pinned in `tools/sibling_versions.json`; the third (Asset
Identifiers) is stated in the table below and in `docs/facts.json`.
`tools/check_sibling_versions.py` compares the pins with the table:

| Registry | Purpose | Pinned |
|----------|---------|--------|
| [ISO 4217](https://github.com/slimissa/iso4217) | Currency codes | v1.9.4 |
| [Exchange Calendar](https://github.com/slimissa/exchange-calendar) | Exchange MICs (inert today) | v2.27.0 |
| [Asset Identifiers](https://github.com/slimissa/asset-identifiers) | The `isin` join | schema 1.2.1 |
| **Corporate Actions** | This registry | v1.3.1 |

`tools/sibling_versions.json` has one object per vendored sibling:

```json
{
  "iso4217": {
    "source_version": "1.9.4",
    "vendored_at": "2026-11-15",
    "review_by": "2027-05-15",
    "refresh_cadence": "monthly"
  },
  "exchange_calendar": {
    "source_version": "2.27.0",
    "vendored_at": "2026-11-15",
    "review_by": "2027-05-15",
    "refresh_cadence": "monthly"
  }
}
```

Facts that docs quote live in `docs/facts.json`, and
`tools/update_facts.py` regenerates them.

Pinned does not mean current. The snapshots declare a monthly refresh
cadence but a six-month review date, and the date-based freshness check
only looks at the review date. The live check described in section 14 is
the one that notices when a sibling has moved.

---

## 17. Project structure

Every tracked file at v1.3.1 (183), one comment per line. The 49 corpus
filings are folded into the last block.

```text
.github/ISSUE_TEMPLATE/action_update.md                 # issue template: report a missing, incorrect or outdated action
.github/ISSUE_TEMPLATE/data_source.md                   # issue template: suggest a source, fetcher or coverage expansion
.github/PULL_REQUEST_TEMPLATE.md                        # pull request template; adapts to the type of change
.github/workflows/check-sources.yml                     # weekly probe of Yahoo Finance, SEC EDGAR and a Nasdaq API
.github/workflows/update-actions.yml                    # weekly fetch from Yahoo, merge, and open a pull request
.github/workflows/validate.yml                          # main CI, 13 jobs
.gitignore                                              # excludes build outputs, caches and local data
CHANGELOG.md                                            # release history, one section per version
CONTRIBUTING.md                                         # contribution rules, data rules, review and release process
LICENSE                                                 # Apache License 2.0
README.md                                               # this file
VERSION                                                 # the version number, one line
_removed_actions.json                                   # reject list: actions removed on purpose, never to be merged back
actions.json                                            # THE REGISTRY: 2062 actions, the single source of truth
docs/action_types.md                                    # reference for the 8 action types and their fields
docs/contributing.md                                    # short contributing guide
docs/data_sources.md                                    # source policy and the sibling registries
docs/decisions/0002-strict-isin-default.md              # ADR 0002: --strict-isin default and the CI waiver
docs/exit_codes.md                                      # the four exit codes every tool uses
docs/facts.json                                         # fact sheet that docs are checked against
docs/redistribution.md                                  # legal position, four categories, takedown procedure
docs/roadmap.md                                         # roadmap; some status lines predate v1.3.x
docs/validation_layers.md                               # specification of the 7 validator layers
docs/wrapper_contract.md                                # the cross-language API contract
examples/backtest_adjustment.py                         # price restatement for one ticker (needs yfinance and network)
examples/go_lookup.go                                   # lookup CLI in Go
examples/javascript_lookup.js                           # lookup CLI in JavaScript
examples/python_lookup.py                               # lookup CLI in Python
examples/rust_lookup.rs                                 # lookup CLI in Rust (a second copy lives in wrappers/rust/examples)
pyproject.toml                                          # root tooling config (ruff)
pytest.ini                                              # registers the `network` marker
requirements-dev.txt                                    # dev dependencies: pytest, pandas, root requirements
requirements.txt                                        # root dependencies: jsonschema, yfinance, requests, rfc3339-validator
schema.json                                             # JSON Schema for actions.json
scripts/README.md                                       # what each script does
scripts/corpus/fetch_by_accession.py                    # download one 8-K by accession number into the corpus
scripts/corpus/fetch_corpus.py                          # download the first 8-K in a date range into the corpus
scripts/fix_duplicates.py                               # one-shot repair of two known duplicate pairs
scripts/notify_on_change.py                             # report when actions.json changed since the last run
scripts/pre-commit-check.sh                             # full verification sequence, installable as a git hook
scripts/release.sh                                      # the release pipeline (section 15)
scripts/run_update.sh                                   # fetch, merge, derive and validate in one run
scripts/sync_counts.sh                                  # regenerate docs/facts.json and sync counts in docs
tests/conftest.py                                       # shared fixtures and action factories
tests/corpus/sec_symbol_change/.gitkeep                 # keeps the corpus folder in git
tests/corpus/sec_symbol_change/BASELINE.md              # recorded extractor baseline (stale, see section 7)
tests/corpus/sec_symbol_change/README.md                # corpus guide: how to add and classify a filing
tests/corpus/sec_symbol_change/manifest.json            # labels: 32 positives, 17 negatives, 2 pending classes
tests/fixtures/exchange_calendar.json                   # synthetic Exchange Calendar for tests
tests/fixtures/identifiers.json                         # synthetic Asset Identifiers, 10 ISINs
tests/fixtures/iso4217.json                             # synthetic ISO 4217 for tests
tests/scan_duplicates.py                                # report suspected semantic duplicates (a tool, not a test)
tests/test_action_id_format.py                          # canonical action_id format
tests/test_arithmetic.py                                # arithmetic layer
tests/test_backtest_adjustment.py                       # examples/backtest_adjustment.py, including the NVDA values
tests/test_build.py                                     # tools/build.py exports and two-phase commit
tests/test_ci_gates.py                                  # regression tests for the CI gates
tests/test_conftest_factories.py                        # factories produce schema-valid actions
tests/test_contract_surface.py                          # every contract method exists in every wrapper
tests/test_cross_language_redistribution.py             # redistribution mapping agrees across languages
tests/test_cross_reference.py                           # cross-reference layer
tests/test_derive_impacts.py                            # tools/derive_impacts.py
tests/test_doc_facts.py                                 # docs agree with docs/facts.json (also guards this README)
tests/test_examples.py                                  # the four example CLIs, end to end
tests/test_exit_codes.py                                # every tool uses the standard exit codes
tests/test_fetch_corpus.py                              # scripts/corpus/fetch_corpus.py
tests/test_fetch_sec_edgar_actions.py                   # SEC extractor and the corpus accuracy gate
tests/test_fetch_yahoo_actions.py                       # tools/fetch_yahoo_actions.py
tests/test_iso4217_real.py                              # loader against the real ISO 4217 registry (skips without it)
tests/test_merge_fetched.py                             # tools/merge_fetched.py
tests/test_notify_on_change.py                          # scripts/notify_on_change.py
tests/test_provenance.py                                # provenance layer
tests/test_rate_limit.py                                # token-bucket rate limiter
tests/test_redistribution_doc.py                        # docs/redistribution.md stays in step with the code
tests/test_roadmap_metrics.py                           # roadmap numbers match docs/facts.json
tests/test_run_update.sh                                # shell-level tests of scripts/run_update.sh
tests/test_schema.py                                    # per-field schema validation
tests/test_schema_full.py                               # full-document schema validation
tests/test_semantic_uniqueness.py                       # near-duplicate detection
tests/test_temporal.py                                  # temporal layer
tests/test_ticker_index.py                              # ticker to ISIN index
tests/test_uniqueness.py                                # duplicate action_id layer
tests/test_validator_integration.py                     # tools/validate.py end to end
tests/test_wrappers.py                                  # cross-language wrapper consistency
tests/wrapper_contract.json                             # shared fixtures replayed by all four wrappers
tools/__init__.py                                       # makes tools importable
tools/build.py                                          # write JSON, CSV and SQL exports
tools/check_doc_facts.py                                # docs agree with docs/facts.json
tools/check_exchange_calendar_current.py                # snapshot against the live Exchange Calendar
tools/check_iso4217_current.py                          # snapshot against the live ISO 4217 registry
tools/check_mojibake.py                                 # encoding damage and unclosed code fences in docs
tools/check_release_claims.py                           # verify tools/release_claims.json
tools/check_sibling_versions.py                         # pinned sibling versions agree across files
tools/check_snapshot_freshness.py                       # snapshots are inside their review window
tools/check_version_consistency.py                      # the 8 version sites agree
tools/derive_impacts.py                                 # compute impact from ratio and amount
tools/derive_redistribution.py                          # compute redistribution; holds redistribution_for()
tools/exchange_calendar_snapshot.json                   # vendored Exchange Calendar snapshot
tools/fetch_sec_edgar_actions.py                        # SEC 8-K extractor: 34 regexes
tools/fetch_yahoo_actions.py                            # Yahoo Finance fetcher
tools/io_utils.py                                       # shared I/O helpers
tools/iso4217_snapshot.json                             # vendored ISO 4217 snapshot
tools/merge_fetched.py                                  # merge fetched rows; rejects duplicates and reject-list entries
tools/rate_limit.py                                     # token-bucket rate limiter
tools/release_claims.json                               # per-version claims the release must satisfy
tools/rewrite_action_ids.py                             # one-shot rewrite to canonical action_ids
tools/sibling_versions.json                             # pinned sibling registry versions
tools/update_facts.py                                   # recompute docs/facts.json
tools/validate.py                                       # THE VALIDATOR: 7 layers, 3 sub-checks
wrappers/go/README.md                                   # Go wrapper guide
wrappers/go/go.mod                                      # Go module, Go 1.21, no dependencies
wrappers/go/registry/contract_test.go                   # replays tests/wrapper_contract.json
wrappers/go/registry/registry.go                        # Go wrapper
wrappers/go/registry/registry_test.go                   # Go unit tests
wrappers/go/registry/ticker_index.go                    # ticker to ISIN lookup
wrappers/javascript/LICENSE                             # licence copy for the npm package
wrappers/javascript/README.md                           # JavaScript wrapper guide
wrappers/javascript/package.json                        # npm manifest, Node 20 or newer
wrappers/javascript/src/index.js                        # JavaScript wrapper
wrappers/javascript/test/test_wrapper.js                # JavaScript tests
wrappers/python/README.md                               # Python wrapper guide
wrappers/python/corporate_actions_registry/__init__.py  # public exports and __version__
wrappers/python/corporate_actions_registry/models.py    # typed models for actions
wrappers/python/corporate_actions_registry/registry.py  # Python wrapper
wrappers/python/pyproject.toml                          # package metadata, no dependencies
wrappers/python/tests/test_wrapper.py                   # Python wrapper tests
wrappers/rust/Cargo.lock                                # lockfile (format 4)
wrappers/rust/Cargo.toml                                # crate manifest
wrappers/rust/README.md                                 # Rust wrapper guide
wrappers/rust/examples/rust_lookup.rs                   # lookup CLI in Rust
wrappers/rust/src/lib.rs                                # Rust wrapper
wrappers/rust/src/ticker_index.rs                       # ticker to ISIN lookup
wrappers/rust/tests/test_contract.rs                    # replays tests/wrapper_contract.json
wrappers/rust/tests/test_wrapper.rs                     # Rust unit tests
```

<details>
<summary>The 49 corpus filings in <code>tests/corpus/sec_symbol_change/</code></summary>

```text
neg_01_aapl_earnings_8k.html        # negative: quarterly earnings
neg_02_msft_dividend_8k.html        # negative: dividend declaration
neg_03_nvda_split_8k.html           # negative: split announcement
neg_04_jpm_earnings_8k.html         # negative: quarterly earnings
neg_05_amzn_earnings_8k.html        # negative: quarterly earnings
neg_06_googl_earnings_8k.html       # negative: quarterly earnings
neg_08_tsla_earnings_8k.html        # negative: quarterly earnings
neg_09_brk_earnings_8k.html         # negative: quarterly earnings
neg_10_fisv_notes_8k.html           # negative: note issuance
neg_11_pfe_debt_delisting_8k.html   # negative: Pfizer 8-K announcing delisting of debt securities. False positive for DELISTING extraction on common stock: PFE common stock was not delisted
neg_12_block_exec_8k.html           # negative: executive departure
neg_13_healthpeak_earnings_8k.html  # negative: quarterly earnings release
neg_15_pfe_earnings_8k.html         # negative: quarterly earnings release
neg_32_healthpeak_8k.html           # negative: reason not filled in
neg_33_braemar_8k.html              # negative: reason not filled in
neg_36_stran_8k.html                # filing -> new symbol SWAG
neg_37_elutia_8k.html               # filing -> new symbol ELUT
neg_38_biomx_8k.html                # negative: cover page mentions ticker symbol of units
pos_01_meta_fb_to_meta_8k.html      # filing -> new symbol META
pos_04_fisv_to_fi_8k.html           # filing -> new symbol FI
pos_05_azrx_to_ento_8k.html         # filing -> new symbol FWBI
pos_06_to_mics_8k.html              # filing -> new symbol RIME
pos_08_twmc_change_8k.html          # filing -> new symbol KSPN
pos_09_ncr_to_vyx_8k.html           # filing -> new symbol VYX
pos_11_cry_to_aort_8k.html          # filing -> new symbol AORT
pos_12_to_ball_8k.html              # filing -> new symbol BALL
pos_14_to_avrw_8k.html              # filing -> new symbol AVRW
pos_15_to_mlkn_8k.html              # filing -> new symbol MLKN
pos_16_natus_8k.html                # filing -> new symbol NTUS
pos_17_beachbody_8k.html            # filing -> new symbol BODI
pos_17_terrascend_8k.html           # negative: cross-listing OTC ticker change
pos_18_blucora_8k.html              # filing -> new symbol AVTA
pos_19_catasys_8k.html              # filing -> new symbol OTRK
pos_20_ramed_8k.html                # filing -> new symbol VTAK
pos_21_corpay_8k.html               # filing -> new symbol CPAY
pos_21_vinco_8k.html                # filing -> new symbol TYDE
pos_22_enviri_8k.html               # filing -> new symbol NVRI
pos_22_nuride_8k.html               # filing -> new symbol NRDE
pos_23_nextier_8k.html              # filing -> new symbol NEX
pos_23_ohr_8k.html                  # filing -> new symbol NBSE
pos_24_palisade_8k.html             # filing -> new symbol SNCA
pos_24_whiteriver_8k.html           # filing -> new symbol BANM
pos_25_essential_8k.html            # filing -> new symbol WTRG
pos_26_corvus_8k.html               # filing -> new symbol KOR
pos_26_mandiant_8k.html             # filing -> new symbol MNDT
pos_27_helios_8k.html               # filing -> new symbol HLIO
pos_29_vislink_8k.html              # filing -> new symbol VISL
pos_31_mbg_8k.html                  # filing -> new symbol MBGH
pos_32_ball_8k.html                 # filing -> new symbol BALL
```

</details>

---
## 18. Documentation index

One row per document. The last column says where a document is known to
disagree with the code, so you can weigh it.

| Document | What it is | Known drift |
|----------|------------|-------------|
| `README.md` | This file | |
| `CHANGELOG.md` | Release history in Keep a Changelog form | |
| `CONTRIBUTING.md` | Contribution rules: commits, branches, PRs, tests, data rules, releases | Section 10.3 gives a validator command without `--no-strict-isin`, which exits 1; section 14 release steps predate `scripts/release.sh` and mention a `schema.json` version that does not exist |
| `docs/action_types.md` | Reference for each of the 8 types: fields, dates, impact rules, edge cases | The `MERGER` section says both "v1.1.1" and "v1.4.0" for the conversion model |
| `docs/contributing.md` | Short guide for documentation contributions | |
| `docs/data_sources.md` | Source policy, licensing status, the sibling registries, yfinance quirks | |
| `docs/decisions/0002-strict-isin-default.md` | ADR: `--strict-isin` default and the CI waiver | Counts 26 ISINs; there are 29 |
| `docs/exit_codes.md` | The four exit codes and per-tool notes | |
| `docs/facts.json` | Fact sheet that docs are checked against | |
| `docs/redistribution.md` | Legal theory, four categories, per-source mapping, takedown procedure | Lists Parquet among derived exports (not produced); says commercial use needs no attribution (see section 23) |
| `docs/roadmap.md` | Milestones and dependencies | Status lines predate v1.3.x; its numbers match `docs/facts.json` |
| `docs/validation_layers.md` | Specification of the 7 layers | |
| `docs/wrapper_contract.md` | The cross-language API contract, with a signature appendix per language | Section 4.10 says order of application does not matter (section 20) |
| `scripts/README.md` | What each script does | |
| `tests/corpus/sec_symbol_change/README.md` | How to add and classify a filing | Describes a 2-positive, 9-negative corpus |
| `tests/corpus/sec_symbol_change/BASELINE.md` | Recorded extractor baseline | Header says 32/32 and 0/17; body says 2/2 and 0/9 |
| `wrappers/python/README.md`, `wrappers/javascript/README.md`, `wrappers/go/README.md`, `wrappers/rust/README.md` | One guide per wrapper | |
| `.github/ISSUE_TEMPLATE/*.md`, `.github/PULL_REQUEST_TEMPLATE.md` | Issue and PR templates | |
| `LICENSE` | Apache License 2.0 | |

---

## 19. Contributing

Read `CONTRIBUTING.md` first. The ten steps below are its rules in the
order you meet them. A data contribution uses all ten; a code or docs
contribution skips 4 to 6.

1. **Check it is the right repo and has been discussed.** Open an issue
   with the *Action update* or *Data source* template (section 2 of
   `CONTRIBUTING.md`).
2. **Branch from `main`** as `<type>/<short-description>`, for example
   `fix/rust-clippy-warnings` or `docs/validation-layers`. No usernames in
   branch names. `main` is protected.
3. **Set up.** `pip install -r requirements-dev.txt`. Optionally install
   the pre-commit hook: `cp scripts/pre-commit-check.sh .git/hooks/pre-commit`.
   The hook refuses commits on `main` unless `LAS_ALLOW_MAIN_COMMIT=1`.
   If you have a real Asset Identifiers file, point `LAS_DATA_HOME` at it.
4. **Find a primary source.** A company release, an SEC filing or an
   exchange notice. One URL per row, in `provenance.source_url`
   (`CONTRIBUTING.md` section 10.1).
5. **Open the URL and verify.** Fetch it, confirm it states the fact and
   every date you are about to write, and cross-check a second source for
   the dates (section 10.2). **Every source URL must point at the primary
   document, not at a page that merely mentions it, and it must resolve.**
   Dates are where this registry is weakest (section 20).
6. **Add or change the row without hand-editing derived fields.** Run
   `tools/derive_impacts.py` and `tools/derive_redistribution.py` (section
   10.4). Do not silently change an existing row (10.5); to remove one, add
   it to `_removed_actions.json` with a reason (10.9). Do not commit
   licensed identifier data (10.7).
7. **Validate** with the command in section 4 and put its output in the
   PR (10.6).
8. **Test.** `python3 -m pytest tests/ -q -m "not network"`, plus the
   suite of any wrapper you touched.
9. **Sync the numbers.** `bash scripts/sync_counts.sh` regenerates
   `docs/facts.json` and the counts quoted in docs. Commit as
   `<type>(<scope>): <subject>`.
10. **Open the PR** with the template filled in. All 13 CI jobs must be
    green (see the note on the live job in section 14). PRs are
    squash-merged; the PR title becomes the commit message.

---

## 20. Known limitations

Grouped by what they threaten. Group A is about the data and is the part
to read before relying on it. Rows and sources are given so each item can
be checked.

### A. Data defects

1. **108 rows are attached to the wrong fund.** All 108 rows under
   `US4642878049` (107 dividends and one 2:1 split, 2000-06-21 to
   2026-09-15) have a `source_url` for ticker **IWM**, the iShares Russell
   2000 ETF. An ISIN embeds the CUSIP: `US4642878049` contains CUSIP
   464287804, which BlackRock lists for the iShares Core S&P Small-Cap ETF
   (**IJR**), while IWM's CUSIP is 464287655. A join on IJR's ISIN returns
   the Russell 2000 fund's history, and a lookup of IWM's ISIN returns
   nothing. The check digit is valid, so no checksum can catch it.
   Reproduce: group `isin` by the ticker in `source_url`.
2. **6 of the 10 hand-curated rows carry a verified error.** Compared with
   the primary source:

   | Row | Field | Registry | Primary source | Source |
   |-----|-------|----------|----------------|--------|
   | `US67066G1040-SPLIT-2024-06-10-10-1` | `record_date` | 2024-06-07 | 2024-06-06 | NVIDIA 8-K, filed 2024-05-22 |
   | `US5949181045-SPECIAL_DIVIDEND-2004-12-02-3.0000` | `announcement` | 2004-11-15 | 2004-07-20 | Microsoft press release, 2004-07-20 |
   | same | `ex_date` | 2004-11-17 | 2004-11-15 | Microsoft investor relations, dividends page |
   | same | `record_date` | 2004-11-19 | 2004-11-17 | same page; Microsoft 10-Q for the December 2004 quarter |
   | `US5949181045-DIVIDEND-2004-12-09-0.0800` | `announcement` | 2004-11-15 | 2004-09-15 | Microsoft 10-Q, December 2004 quarter |
   | same | `effective_date` (payment) | 2004-12-09 | 2004-12-02 | same 10-Q |
   | `US30303M1027-SYMBOL_CHANGE-2022-06-09-SYMBOL` | `announcement` | 2022-06-09 | 2022-05-31 | Meta 8-K (the repository's own corpus file `pos_01_meta_fb_to_meta_8k.html`) |
   | `US3696041033-REVERSE_SPLIT-2021-08-02-1-8` | `announcement` | 2021-07-30 | on or before 2021-06-18 | GE 8-K for 2021-06-18 |
   | `US3696041033-SPINOFF-2023-01-04-1-3` | `isin` | `US3696041033` | retired 2021-08-02; successor `US3696043013` | GE 8-K, filed 2021-07-30 |

   The two Microsoft rows cite a URL dated 2004-11-15; the announcements
   were made on 2004-07-20 and 2004-09-15. The other four hand-curated
   rows (Apple split, Apple dividend, Twitter delisting, Monsanto merger)
   were not verified. Sources used:

   * NVIDIA 8-K: `https://www.sec.gov/Archives/edgar/data/1045810/000104581024000113/nvda-20240522.htm`
   * Microsoft dividends page: `https://www.microsoft.com/en-us/investor/dividends-and-stock-history`
   * Microsoft press release: `https://news.microsoft.com/source/2004/07/20/microsoft-outlines-quarterly-dividend-four-year-stock-buyback-plan-and-special-dividend-to-shareholders/`
   * Microsoft 10-Q: `https://www.sec.gov/Archives/edgar/data/789019/000119312505013133/d10q.htm`
   * Meta 8-K: `https://www.sec.gov/Archives/edgar/data/1326801/000132680122000070/fb-20220531.htm`
   * GE 8-K of 2021-06-18: `https://www.sec.gov/Archives/edgar/data/40545/000004054521000040/ge-20210618.htm`
   * GE 8-K of 2021-07-30: `https://www.sec.gov/Archives/edgar/data/40545/000120677421001925/ge3936671-8k.htm`
   * IJR and IWM fund pages (CUSIPs): `https://www.blackrock.com/uk/intermediaries/products/239774/ishares-core-sp-smallcap-etf` and `https://www.blackrock.com/fi/professionals/products/239710/ishares-russell-2000-etf`
3. **99.5% of rows have no real announcement date.** For all 2052 Yahoo
   rows `announcement`, `ex_date` and `effective_date` are the same day,
   and 2056 rows have no `record_date`. `known_as_of` is therefore
   conservative for them, and uninformative.
4. **Mixed conventions in one field.** `effective_date` is the ex-date for
   Yahoo rows and the payment date for hand-curated dividends. Yahoo
   dividend amounts are split-adjusted (`docs/data_sources.md`); the
   hand-curated Apple amount is as declared.
5. **The Alphabet Class C series is a copy of the Class A fetch.** The 12
   rows under `US02079K1079` have a `source_url` for ticker GOOGL and are
   identical, row for row, to the 12 under `US02079K3059`.
6. **`MERGER` is a placeholder.** The Monsanto row records that the
   merger completed on 2018-06-07 and nothing about what holders
   received: `cash_adjustment` is 0.0. A backtest holding Monsanto sees
   no payout.
7. **`SPINOFF` does nothing to prices.** The GE HealthCare row has
   `price_multiplier` 1.0, no spun-off ISIN, and `adjust_prices` ignores
   the type by default. A strategy holding GE across 2023-01-04 sees a
   price drop with no matching cash or share event.
8. **No lineage.** The schema has no field for an old or new symbol, a
   parent or child security, an acquirer, or a successor ISIN. The
   `SYMBOL_CHANGE` row does not contain the symbols; the extractor keeps
   only the new one and does not store it.
9. **`meta` is stale.** `meta.source` says "Curated (5 actions)" (there
   are 10) and `meta.notes` describes a "minimal valid v1.0.0 dataset".

### B. Behaviour that surprises

10. **`known_as_of` returns the finished record.** For Monsanto and a date
    of 2016-10-01 it returns the `MERGER` row with `status` COMPLETED and
    `effective_date` 2018-06-07: an outcome nobody knew in 2016. Filtering
    on `announcement` hides the row until it is public; it does not hide
    what the row says.
11. **`adjust_prices` does not follow its contract.** Section 4.10 says
    order does not matter. The wrappers apply multipliers and cash one
    after the other, and a subtraction does not commute with a
    multiplication. For the NVIDIA bar of 2024-01-02 the default gives
    47.5876 and the contract's formula gives 47.584, because the 0.004
    March 2024 dividend is subtracted before the split scales it. It also
    back-adjusts to the latest action in the registry, so past levels
    shift whenever a dividend is appended.
12. **The validator rejects a correct record date.** Since 2024-05-28 a US
    dividend's ex-date equals its record date, and layer 2 requires
    `ex_date` strictly before `record_date` (section 9).
13. **No weekend or trading-day check, and a dead exchange check.**
    Nothing validates that an ex-date is a trading day, and the Exchange
    Calendar cross-check cannot fire because the schema has no `exchange`
    field.
14. **ISIN verification is off in CI.** 0 of 2062 ISINs are checked in CI
    or by the release gate (section 13).
15. **Coverage is narrow.** 29 instruments, all with US ISINs, all
    dividends in USD, with effective dates from 2000-01-04 to 2026-10-09.
    No non-US instruments. Survivorship coverage depends on which
    instruments are loaded.

### C. Process and documentation

16. **The live cross-registry job goes red when a sibling publishes.**
    When this README was prepared, running both live checks locally
    failed: each upstream registry was newer than its vendored snapshot,
    so the CI job fails the same way (section 14).
17. **The weekly update bypasses the reject list** (section 14).
18. **The release gate needs a real identifiers file**, pushes with
    `git add -A` straight to `main`, and does not run the wrapper suites
    (section 15).
19. **Nothing is published.** No PyPI, npm or crates.io package exists
    under the project's names, and the Go module has only a `v1.0.0` tag.
20. **The corpus result is a regression guarantee.** 32/32 and 0/17 are
    measured on the filings the patterns were written against
    (section 7).
21. **Documents disagree** in the places listed in section 18.
22. **The redistribution position for 99.5% of rows is the contestable
    one.** `docs/redistribution.md` itself says Yahoo's terms prohibit
    redistribution of its data and that the registry relies on the
    position that it copies facts, not Yahoo's compilation (section 23).

---

## 21. FAQ

**1. Why is `adjustment_factor` not implemented yet?**
Because the cases that need it are not modelled. `adjust_prices` handles
splits and dividends. A single precomputed factor per instrument needs a
conversion model for mergers (cash plus stock, exchange ratios), which
`docs/action_types.md` schedules for v1.4.0. Until then a `MERGER` row's
`impact` is a placeholder and should not be used for adjustment.

**2. Is the data SEC-only?**
No. 2052 of 2062 rows are sourced from Yahoo Finance, 6 from company press
releases and 4 from SEC filings. The SEC extractor exists and a corpus
pins it, but it feeds no scheduled job.

**3. How does `redistribution` work?**
Every row declares a category derived from its `provenance.source` by
`redistribution_for()` (section 5): `public-domain`, `facts-only`,
`secondary-source`, or the fail-safe `restricted`, which the validator
rejects. The CSV carries the column; the SQL export does not.

**4. Why is `impact` stored in the data instead of computed on read?**
Each row carries a precomputed `impact` block, so a consumer can apply it
without re-deriving anything from `ratio` or `amount`. The cost is that a
derived value lives in the raw file; `derive_impacts.py --check` verifies
it against the rule.

**5. Why does `by_ticker` need a file I do not have?**
Resolving a ticker to an ISIN needs the Asset Identifiers registry, which
is a separate project and holds identifier data with its own licensing.
Pass the path or set `CORP_ACTIONS_IDENTIFIERS_PATH` or `LAS_DATA_HOME`.

**6. Why does the validation command in my copy of `CONTRIBUTING.md` fail?**
It omits `--no-strict-isin`. With the synthetic fixtures every ISIN is
unknown, and strict mode treats that as an error. Use the command in
section 4.

**7. Why are `announcement`, `ex_date` and `effective_date` the same for most rows?**
Yahoo reports one date per event, and for all 2052 Yahoo rows the three
fields hold that same date. Only the 10 hand-curated rows carry
separately sourced dates.

**8. Can I use this for a backtest?**
For split-adjusting prices of the instruments you have checked, yes. Read
section 20 first: verify any row you depend on against its source, avoid
the 108 IWM rows, and do not rely on `known_as_of` or on `adjust_prices`
dividend handling for point-in-time work.

**9. Should I run `adjust_prices` on prices from a library that adjusts for me?**
No. Pass as-traded prices, or you apply the split twice (section 10).

**10. Why is CI red on `check-cross-registry` when I only changed a doc?**
That job compares the vendored snapshots with the live upstream registries
and fails when they differ. It does not look at your change. Refresh the
snapshots and `tools/sibling_versions.json` (section 14).

**11. Why are there 8 action types when six of them have one row?**
The types are the schema. Populating each with at least one real row
proves the validator, the wrappers and the build handle all eight. It is
not a statement of coverage.

**12. Where is the Parquet export?**
There is none. Use the DuckDB statement in section 8.

**13. How do I report or fix a wrong row?**
Open an *Action update* issue with the primary source, or send a pull
request following section 19. Do not edit a row silently; a removal goes
in `_removed_actions.json` with a reason.

**14. Why are there two `rust_lookup.rs` files?**
One lives in `examples/` and one in `wrappers/rust/examples/`, where
`cargo run --example` can find it. They have drifted apart. Use the one
under `wrappers/rust/`.

---

## 22. Consumed by

The registry sits in a graph of foreign keys. Arrows point from the
referencing field to what it references.

```text
 actions.json
   isin ------------> Asset Identifiers   (schema 1.2.1)  strict check, off in CI
   currency --------> ISO 4217            (pinned v1.9.4) checked against a snapshot
   exchange --------> Exchange Calendar   (pinned v2.27.0) reserved; no such field yet
   (no references to ISO 3166 or ISO 10383)
```

### What reads `actions.json` inside this repository

| Consumer | Reads it for |
|----------|--------------|
| Python wrapper | Lookups, `known_as_of`, `adjust_prices` |
| JavaScript wrapper | Same operations |
| Go wrapper | Same operations |
| Rust wrapper | Same operations |
| `tools/validate.py` | The 7 layers |
| `tools/build.py` | JSON, CSV and SQL exports |
| `examples/backtest_adjustment.py` | Price restatement |
| `scripts/notify_on_change.py` | Change detection |

### Downstream projects

| Project | Relationship | Evidence in this repository |
|---------|--------------|------------------------------|
| Tempus | Named by the maintainer as a consumer | None: no reference in code or docs |
| LAS_shell | Named by the maintainer as a consumer | None. The `LAS_DATA_HOME` variable shares the prefix, and nothing more |
| DeBou | Named by the maintainer as a consumer | None |
| QLF Sentinel | Named by the maintainer as a consumer | None |
| QLF Orchestrator | Planned integration for v2.0.0 | `docs/roadmap.md`: "design not started" |
| Asset Identifiers, ISO 4217, Exchange Calendar | Upstream, not downstream: the registry consumes them | `tools/sibling_versions.json` |

"Evidence: None" means there is no integration code, no pin and no mention
in this repository. It does not mean the project does not use the
registry.

---

## 23. License and author

**Code: Apache License 2.0** (`LICENSE`, and the `license` field of each
wrapper's package metadata). The wrappers, tools, scripts, tests and docs
are covered.

**Data: no separate licence file.** There is no `DATA_LICENSE.md`. The
data position is `docs/redistribution.md`, which says three things:

* Individual facts (a split on a date, a dividend of an amount) are not
  protected by copyright in the United States. The registry's
  *compilation*, meaning schema, ordering, enrichment, validation and
  documentation, is licensed under Apache 2.0.
* Each row names its source in `provenance.source_url` and declares a
  `redistribution` category. The source documents themselves are not
  copied.
* **The Yahoo position is the contestable one.** Yahoo's terms prohibit
  redistribution of its data, and the registry relies on the position that
  it records facts and links back, copying no substantial part of Yahoo's
  compilation. That covers 2052 of 2062 rows. If a rights holder objects,
  the takedown procedure in that document applies.

`docs/redistribution.md` says commercial use needs no attribution, while
Apache 2.0 section 4 attaches notice obligations to redistributing the
licensed work. If it matters to you, read both.

**Author.** The package metadata names the QuantOS Project
(`contact@quantos.org`). The repository is `github.com/slimissa/corporate-actions`.

---

## 24. What's next

Deferred work, each with the event that should start it. Rows 1 to 3 are
proposed here from the defects in section 20; the other items come from
`docs/roadmap.md` and `docs/action_types.md`. Every trigger is a proposal
unless the last column says a document states it.

| # | Item | Trigger | Where it is written |
|--:|------|---------|---------------------|
| 1 | A patch release that repairs section 20, group A: re-key the 108 IWM rows, correct the 6 curated rows, add the GE successor ISIN | Before any further data is added | Proposed |
| 2 | A T+1-aware dividend date rule (`ex_date <= record_date` from 2024-05-28) | The first dividend whose record date falls on or after 2024-05-28 is added | Proposed |
| 3 | Refresh the vendored snapshots and pins | The live cross-registry job is red | `tools/sibling_versions.json` |
| 4 | v1.4.0: `MERGER` conversion model and `adjustment_factor` | The first stock or cash-and-stock deal is added, or a consumer needs merger adjustment | Scope in `docs/action_types.md`; trigger proposed |
| 5 | An ex-date trading-day check | The schema gains an `exchange` field and the Exchange Calendar becomes load-bearing | Item in `docs/roadmap.md` ("Ex-date trading-day check"); trigger proposed |
| 6 | Publish the wrappers (PyPI, npm, crates.io) and tag the Go module per release | Publishing accounts exist ("not set up" today) | `docs/roadmap.md` dependencies table states the blocker |
| 7 | International coverage (EU data from ESMA FIRDS) | The ESMA FIRDS files are integrated ("available, not integrated" today) | `docs/roadmap.md` dependencies table states the blocker |
| 8 | v2.0.0: daily updates, notifications, QLF Orchestrator integration | The QLF Orchestrator design exists ("not started" today) | `docs/roadmap.md` dependencies table states the blocker |
| 9 | v3.0.0: comprehensive coverage, 50,000+ actions | Planned for 2028 or later; no trigger defined | `docs/roadmap.md` |

Until row 1 is done, the numbers in section 1 describe a registry whose
shape is solid and whose contents need a second pair of eyes.
