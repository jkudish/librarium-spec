# Librarium simplified surface: specification

Status: **approved** by Joey Kudish on 2026-10-12 (PlanMode epic #4954).
Package version 1.4.0, distributed as npm `librarium-spec` and Composer `jkudish/librarium-spec`.
1.1.0 adds optional result `search_results` and the `collector` option on
`openai`, `claude`, `perplexity` and `gemini` (approved by Joey Kudish on
2026-11-03, PlanMode #5820).
1.2.0 adds the `cloro` engine and `google` collector, the `bing-ai-mode`
engine, explicit `js_live` / `php_live` ids on collector `priority` options,
and the optional `by_collector` map on option variants (approved by Joey Kudish on 2026-11-26, Amp thread
T-01a21a26-2bda-76af-a5f4-f870892c427e).
1.3.0 fills in the `js` and `js_live` ids for the DataForSEO and Cloro
collectors and the `collector: dataforseo` option, which Librarium JS now
implements (same approval).
1.4.0 adds the `serply` value of the `google` collector (Serply Google Search,
web only), the `keenable` research source (Keenable Search, quick only), the
`meta-ai` engine and the `bing` research source, both collected by Cloro,
the optional result field `search_queries`, the `serpbase` collector for
`google-ai-mode`, and the `specstream` research source (search and research
reports). Release scope was approved in Amp thread
T-01a27b69-487f-70bb-bece-6521ec184d2d.
Governs: Librarium JS 2.0 (`jkudish/librarium`, npm `librarium`), Laravel AI
Librarium 1.0 (`jkudish/laravel-ai-librarium`), the Firecrawl adapter
(`jkudish/laravel-ai-librarium-firecrawl`), this package, the CLI, MCP, docs,
skills, and librarium.si.

JS 2.0 and PHP 1.0 were the first releases of this surface. All of its
breaking changes landed before them.

## 1. Goal

One interface for many research providers that a person learns in a minute and
an agent uses without a manual. The public surface keeps only the decisions a
user makes:

1. **What to ask**: the question.
2. **How deep**: `quick` (seconds) or `deep` (minutes, background).
3. **Which sources**: by default every source you have set up; narrow with
   `only` / `skip`.
4. **How much to spend**: an optional `max_cost`.

Everything produces a **Run**: one stored record with an id that a caller can
wait on, come back to, and read. The same Run JSON is returned by the CLI, MCP,
the JS library and the PHP package, and is what stores persist.

The provider engine stays: adapters and drivers, pricing, redaction, durable
provider tasks, usage and cost truthfulness, deadlines, the encrypted queue
job. This spec replaces the layer people and agents touch.

## 2. Concepts

| Concept | Meaning |
| --- | --- |
| Source | A provider you can ask, such as `exa` or `openai`. One flat name, identical in JS and PHP. Depth picks its variant. |
| Engine | A source that reports what a consumer AI product showed (`chatgpt`, `google-ai-overview`, …). Runs only when named. Results carry `"observation": "surface"`. |
| Depth | `quick`: answers and search. `deep`: research reports, durable background tasks. |
| Group | Optional: a user-saved list of source names, usable anywhere source names are accepted. No built-in groups. |
| Run | One execution: id, status, per-source results with citations, cost, skipped sources with reasons. |
| RunStore | Where Runs live. Configurable; four methods (section 6). |

Removed from the public surface: profiles, built-in groups, the `custom:`
prefix, modes (`sync`/`async`/`mixed`), fallbacks and reserves, the
estimated/actual budget split, capability selectors (PHP `matching()`), the
`plan` command, the `visibility` group, `refine`, and PHP `collectSensitive()`.

## 3. Sources

A source has at most one quick and one deep variant. Today's extra profiles
become source options. With `depth: deep`, sources without a deep variant are
skipped with reason `no_deep_variant`. Engines have only a quick variant and
are skipped by `deep` the same way.

### Research sources

| Source | quick | deep | Options (replace today's extra profiles) |
| --- | --- | --- | --- |
| `bing` | Bing results via Cloro | — | — |
| `brave` | Brave answers | — | `results: answer \| search` (brave-search) |
| `claude` | Claude chat with web search | — | `model` |
| `exa` | Exa search | Exa research | — |
| `firecrawl` | Firecrawl search | — | `sources`, `limit` |
| `gemini` | Gemini grounded | Gemini Deep Research | `quick: grounded \| chat` |
| `google` | Google results via a SERP collector | — | `collector: searchapi \| serpapi \| serpbase \| cloro \| serply`, `vertical: web \| news` (news needs `serpbase` or `cloro`) |
| `grok` | Grok web search | — | `search: web \| x \| both` |
| `jina` | Jina search | — | — |
| `kagi` | Kagi FastGPT | — | — |
| `keenable` | Keenable search | — | — |
| `openai` | OpenAI chat with web search | OpenAI research | `model`, `effort` |
| `openrouter` | OpenRouter grounded | — | `quick: grounded \| chat`, `model` |
| `parallel` | Parallel turbo | Parallel research | `quick: turbo \| search`, `processor` (default `pro`) |
| `perplexity` | Sonar Pro | Deep Research | `quick: sonar-pro \| search \| agent`, `deep_effort: medium \| high` |
| `specstream` | SpecStream search | SpecStream research report | `speed: default \| fast`, `report_depth: quick \| standard \| deep` (default `standard`) |
| `tavily` | Tavily search | — | — |
| `valyu` | Valyu search | Valyu research | `mode` (default `standard`), `output` |
| `you` | You.com answer | You.com research | `quick: answer \| research` |

`specstream` (since 1.4) uses SpecStream's Search API for `quick`
(`POST /v1/web-search`, one synchronous call; `speed: fast` is SpecStream's
cheaper fast tier) and its research reports for `deep` (`POST /v1/research`,
then the report is read until it completes; `report_depth` picks SpecStream's
report depth, each at one fixed price). When a search or report has an
answer, the pages SpecStream marks as cited become `citations` and every page
it read becomes `search_results`; a search without an answer is search-only,
so its results are the `citations`. Both variants report the price SpecStream
charged. SpecStream's row-based Deep
Search product (quoted and approved lists) is not a variant.

`collector: direct | dataforseo` (since 1.1; JS since 1.3) is an option of
`openai`, `claude`, `perplexity` (with `quick: sonar-pro`) and `gemini` (with
`quick: grounded`). `dataforseo` asks the same provider's model through
DataForSEO's LLM Responses API in Live mode, with web search on and DataForSEO
credentials; `model` selects DataForSEO's `model_name` where the source has a
`model` option. It replaces only the quick variant (a `deep` request still runs
the direct deep variant), reports
`provenance.collector: "dataforseo"` and `search_results`, and is unpriced
because DataForSEO adds the model's token charge to its per-task fee.

Mapping from today's JS profiles and PHP profile ids to (source, depth,
option) lives in `sources.json` and is the migration table for config and
docs. Where a language lacks a variant today (for example SERP collectors that
only one language implements), `sources.json` records availability per
language; the APIs report it through `sources` / `list_sources`.

An option variant may carry `by_collector` (since 1.2): a map from values of
the same source's `collector` option to their own `{ js, php, env }` mapping.
When the effective collector (request override, else configuration, else the
default) has an entry there, that entry replaces the variant's own mapping and
its `requires`. `vertical: news` uses it so that `collector: cloro` maps to
Cloro's Google News while `collector: serpbase` keeps the SerpBase mapping.
Readers that predate 1.2 ignore the map, keep the base `requires`, and so
reject `collector: cloro` with `vertical: news`. Cloro's `google` collector
makes one synchronous call for web and news alike; it has no `priority`.

A `js` id becomes non-null only in the release that ships its JS
implementation, because JS releases before the one paired with 1.3 resolve
every catalog id they read and fail on one they cannot bind. From that
release on, JS treats a `js` id it has no binding for the way PHP treats an
unbound `php` id: as unavailable. An engine skips with `no_collector`, and a
selected source option is a validation error.

### Engines

| Engine | Collectors |
| --- | --- |
| `chatgpt` | searchapi, dataforseo, cloro, firecrawl (PHP adapter) |
| `gemini-app` | searchapi, dataforseo, cloro, firecrawl (PHP adapter) |
| `google-ai-mode` | searchapi, dataforseo, cloro, serpbase, firecrawl (PHP adapter) |
| `google-ai-overview` | searchapi, cloro, firecrawl (PHP adapter) |
| `copilot` | searchapi, firecrawl (PHP adapter) |
| `bing-ai-mode` | cloro |
| `meta-ai` | cloro |

The collector is configuration (`engines.collector`, per-engine override), not
part of the name. DataForSEO's and Cloro's standard/live task priority is a
collector option (`priority`, default `standard`): `standard` submits the
provider's queued task and `live` makes one synchronous call. The option's
`js_live` and `php_live` name the live variant in each language. Cloro observes
each surface in a logged-out browser session and reports usage in credits, not
USD, so its results carry `cost.reported: null`; the credits stay in the
evidence. Cloro deletes finished tasks 24 hours after they were created, so a
`standard` result not retrieved by then fails with a non-retryable error even
though Cloro billed the task.
`bing-ai-mode` is Bing's AI answer page (bing.com/copilotsearch), a different
product from `copilot`. `meta-ai` is Meta AI (meta.ai) as a logged-out visitor
sees it. Logged out, it declines many prompts, especially English "best X"
questions; Cloro charges nothing for a declined prompt, and the result fails
with a non-retryable error. `bing` (since 1.4) is a research source: Bing's
organic results through one synchronous Cloro call, with the same shape as
`google` and no `priority` option. SerpBase (since 1.4) collects only
`google-ai-mode`, through one synchronous call with no `priority` option; it
reports usage in credits, so its results carry `cost.reported: null` and the
credits stay in the evidence. The Firecrawl adapter additionally lets an app declare
its own engine by URL (section 9). Engines never join the default source set: they answer a
different question ("how do AI products describe X?") and cost per lookup.
Today's visibility "API baselines" are dropped; name `perplexity` or `gemini`
alongside engines to compare.

### Custom sources

JS custom providers and PHP custom drivers register a new source name with a
quick and/or deep variant (or as an engine) and appear exactly like built-ins.

## 4. Contract

All JSON is `snake_case`; JS option names in code are camelCase. Money is a
decimal string in USD. Times are RFC 3339 UTC. Run ids are `run_` + ULID.
Schemas: `schema/request.schema.json`, `schema/run.schema.json`,
`schema/stored-run.schema.json`.

### Request

```json
{
  "question": "Replacing GA4 for an EU SaaS: compare Plausible, Fathom, and Matomo",
  "depth": "deep",
  "only": ["exa", "openai", "my-group"],
  "skip": [],
  "max_cost": "1.00",
  "dry_run": false,
  "options": { "parallel": { "processor": "ultra" } }
}
```

| Field | Rules |
| --- | --- |
| `question` | Required, non-empty. |
| `depth` | `quick` (default) or `deep`. |
| `only` | Source, engine, or group names; groups expand to their members. Omitted: every set-up research source (never engines). Naming something not set up is an error, not a silent skip. |
| `skip` | Names removed after expansion. |
| `max_cost` | Optional. Default from config. Over MCP it may only lower the configured cap. |
| `dry_run` | Return a Run with status `planned` and estimates; no provider calls; nothing written to the store. |
| `options` | Advanced per-source overrides, validated against `sources.json`. |

### Run

```json
{
  "spec": "librarium.run/1",
  "id": "run_01JAB2C3D4E5F6G7H8J9K0M1N2",
  "question": "…",
  "depth": "deep",
  "status": "running",
  "created_at": "2026-10-12T18:04:11Z",
  "finished_at": null,
  "cost": { "estimated": "0.35", "reported": "0.10", "complete": false, "max": "1.00" },
  "results": [
    {
      "source": "exa",
      "status": "done",
      "observation": "api",
      "answer": "## Findings\n…",
      "citations": [{ "url": "https://plausible.io/features", "title": "Plausible features" }],
      "cost": { "estimated": "0.10", "reported": "0.10" },
      "started_at": "2026-10-12T18:04:12Z",
      "duration_ms": 122000,
      "provenance": { "provider": "exa", "variant": "research", "model": null, "collector": null },
      "error": null
    }
  ],
  "skipped": [{ "source": "kagi", "reason": "no_deep_variant" }],
  "notices": []
}
```

- Run `status`: `planned` (dry run), `running`, `done` (all results done),
  `partial` (some failed), `failed` (none succeeded).
- Result `status`: `queued`, `running`, `done`, `failed`. `error` is
  `{ "code", "message", "retryable" }`. Interrupted inline work is `failed`
  with code `interrupted`.
- `observation`: `api` for research sources, `surface` for engines.
- Skip reasons: `not_configured`, `no_deep_variant`, `unpriced`,
  `over_budget`, `excluded`, `no_collector`.
- `answer` is Markdown (null for search-only sources); `citations` always
  present. Raw provider bodies are evidence in the store, never inline.
- `citations` are the pages the answer cites. A page the source's search
  returned but the answer does not cite is never a citation.
- `search_results` (optional, since 1.1) are the pages the source's own web
  search returned while answering: `{ url, title, snippet, published_at }`, in
  provider order, exact-URL duplicates removed (first kept). They include
  pages the answer did not cite, so cited pages usually appear in both lists.
  Absent or `null` means the source does not report its retrieval set, which
  is not evidence that it searched nothing; `[]` means it reported an empty
  set. A listed page was retrieved, not necessarily read or rejected.
  Search-only sources, whose results already are the `citations`, omit it.
  Readers built against 1.0 must be updated before reading Runs that carry it.
- `search_queries` (optional, since 1.4) are the web search queries the
  source reported running while answering, as strings in provider order,
  exact duplicates removed. Today Cloro reports them for `chatgpt` and
  `meta-ai`. Absent or `null` means the source did not report them, which is
  not evidence that it ran none; ChatGPT, for example, leaves them out of
  most logged-out answers. `[]` means it reported none. Readers that predate
  1.4 must be updated before reading Runs that carry it.
- `cost.reported` is provider-reported only; unknown is `null`, never `"0"`.
  `cost.complete` is true only when every result reported a cost.

### Budget rule (identical in both languages)

With `max_cost`: skip sources without a bounded estimate (`unpriced`); then
walk the remaining sources in catalog order (the order of `sources.json`),
admitting each whose estimate still fits the remaining budget; the rest are
`over_budget`. Without `max_cost`, sources without an estimate still run and
`cost.estimated` is `null`. `skipped` is listed in catalog order.

Selection errors (the request fails before any Run is stored):
`unknown_name`, `not_configured` (a named source, or an engine with no
configured collector), `group_name_conflict` (config), `no_sources` (nothing
set up and no `only`). The fixtures in `fixtures/selection/` are normative.
During the run, reported spend plus reservations stops unstarted work.
In-flight calls may finish above the cap; docs say so.

## 5. Lifecycle

Every non-dry-run request creates the Run in the store before any provider
call. Waiting is a client choice, not a request field. One Run never mixes
depths, so there is no mode.

- Depth only chooses variants. Whether a result runs inline or as a durable
  task is a property of its variant or collector, not of the depth.
- **quick** results usually run inline in the calling process. A quick
  variant or engine collector that is a durable provider task (Firecrawl
  `agent` mode, DataForSEO and Cloro standard-priority tasks) is submitted
  durably like a deep source: its signed handle goes into Run state and
  `run()` / `queue()` / `refresh()` / `show` / `get_run` finish it.
- **deep** results are always durable provider tasks. Their signed handles are saved
  in the Run's private state, so any later `show` / `get` / `find()->refresh()`
  can observe and finish them. Every deep variant must be durable in both
  languages (PHP must add recoverable handles for OpenAI and You.com research).

| Surface | Default | Not waiting |
| --- | --- | --- |
| CLI | waits with live progress; Ctrl-C detaches and prints `librarium show <id>` | `--no-wait` (deep only; quick work runs inline, so `--no-wait` without `--deep` fails before anything is stored; `--dry-run` is exempt) |
| MCP | waits up to `wait_seconds` (default 45, max 50), then returns the Run as `running` | `wait_seconds: 0` |
| JS | `await research()` resolves when the Run finishes | `{ wait: false }` |
| PHP | `run()` waits | `queue()` dispatches one encrypted job and returns the running Run's id |

## 6. Storage

### Interface

Each language defines `RunStore` with four methods. A store persists one
`StoredRun` document per Run: `{ run, state, files, version }`, where `state`
is private (signed provider handles, ledger, reservations) and `files` maps
names (`answers/<source>.md`, `evidence/<source>.json`) to contents.

```ts
export interface RunStore {
  get(id: string): Promise<StoredRun | null>;
  /** Write if the stored version equals expectedVersion (null = must not exist).
   *  Returns the new version; throws RunStoreConflict otherwise. */
  save(doc: StoredRun, expectedVersion: number | null): Promise<number>;
  list(opts?: { limit?: number; before?: string }): Promise<RunSummary[]>; // newest first
  delete(id: string): Promise<void>;
}
```

```php
interface RunStore
{
    public function find(string $id): ?StoredRun;

    /** @throws RunStoreConflict */
    public function save(StoredRun $run, ?int $expectedVersion): int;

    /** @return list<RunSummary> newest first */
    public function list(int $limit = 50, ?string $before = null): array;

    public function delete(string $id): void;
}
```

`StoredRun` serializes to `schema/stored-run.schema.json` in both languages.

### Built-in stores

| Store | JS | PHP |
| --- | --- | --- |
| `filesystem` | default for the CLI, MCP and `librarium/node` | default; local Laravel disks only; encrypted with the app key unless `encrypt` is false |
| `database` | — | opt-in: any connection, one table (`librarium_runs` by default), one row per Run holding run, state, files and version; query builder, no Eloquent; migration published with `vendor:publish --tag=librarium-migrations` and never auto-run |
| `cache` | — | process-local Laravel ArrayStore, or standalone RedisStore on Redis 7+ with connection serialization and compression disabled; document TTL supported |
| `memory` | default for `librarium/core` (Workers, browsers) | tests |

The built-in PHP filesystem and cache stores reject unsupported configurations
before mutation. Remote or arbitrary Flysystem disks, Redis Cluster,
decorated/failover caches, and other cache drivers require a custom `RunStore`.
For shared production storage, use the database store, supported standalone
Redis, or a custom store that supplies atomic version checks. ArrayStore is
safe only within one process; it is not shared queue-worker persistence.

Filesystem layout, shared by both languages:

```text
<path>/<run_id>/run.json
<path>/<run_id>/state.json
<path>/<run_id>/answers/<source>.md
<path>/<run_id>/evidence/<source>.json
```

`run.json` is exactly the public Run. `state.json` is
`{ "version": <int ≥ 1>, "state": { … } }` and carries the StoredRun version
used for compare-and-swap; nothing else in the folder is versioned. Writers
update `state.json` last, after `run.json` and the files. There is no legacy
form: a `state.json` without `version` is invalid. An example folder is in
`fixtures/run-store/filesystem/`. An unencrypted folder written by one
language is readable by the other.

Local filesystem readers and writers in both languages coordinate through
`<path>/<run_id>/run.json.lock`: exclusive creation, a unique ownership token,
no age expiry, and token-checked release. A writer holds ownership across the
complete files, Run, and state commit; a lease that can expire during a write
does not satisfy this contract. Crashed-owner recovery is explicit: establish
that the owner cannot resume before removing its marker. Multi-file writes
are not crash-atomic; the lock prevents concurrent access, not partial disk
writes after process or storage failure.

ArrayStore holds a non-expiring token-owned lock across the document and index
commit. Redis uses a server-side conditional commit, not a correctness lease:
one Lua operation checks the stored version and writes the JSON document,
document TTL, and listing membership together. It preflights key types and
required command permissions before mutation; Redis Lua does not roll back
runtime errors. A transport failure leaves the outcome uncertain and never
authorizes resubmitting provider work.

### Adding a store

| | JS | PHP |
| --- | --- | --- |
| Implement | a class with the four methods | a class implementing `RunStore` |
| Register | `createLibrarium({ store })`; CLI/MCP config `"runs": { "store": { "module": "./stores/redis.js" } }` whose default export returns a store | `'runs' => ['store' => 'redis']` plus `Librarium::extendStore('redis', fn ($app, array $config) => …)`, or a class name |
| Check | `import { runStoreContract } from 'librarium/testing'` | `uses(RunStoreContractTests::class)` with a `store()` factory |

Both test kits run the cases in `fixtures/run-store/` (create, conflict on a
stale version, not found, list order and paging, delete, round trip of a
fixture Run). Every built-in store passes them.

### Rules

- No credentials are ever stored. Evidence is redacted before it reaches a
  store, with PHP's current redaction semantics, which JS adopts.
- PHP signs stored provider handles with the app key so a tampered store
  cannot redirect retrieval.
- Retention: `runs.keep_days` (default unset); `librarium cleanup` and
  `php artisan librarium:prune`.
- Concurrent writers (queue worker vs `refresh()`) are safe through the
  version check.

## 7. Surfaces

### CLI

```bash
librarium research "q"                                  # quick, set-up sources, waits
librarium research "q" --deep                           # deep, background, waits with progress
librarium research "q" --only exa,openai --max-cost 1   # narrow and cap
librarium research "q" --only chatgpt,copilot           # engines (visibility)
librarium research "q" --deep --dry-run                 # planned Run, no calls
librarium research "q" --deep --no-wait                 # print the id and exit
librarium show [run-id] [--wait] [--source exa] [--json]   # default: latest Run
librarium summarize [run-id] [--verify]                 # synthesis over a stored Run
librarium sources [--json]                              # sources, engines, groups, variants, prices
librarium groups add <name> <names…> | remove <name>
librarium setup [--check] [--live]                      # keys, options, default max_cost; --check = doctor
librarium mcp
```

`summarize` (JS only) synthesizes one cited answer from a stored Run:

- The synthesis source is `summarize.source` in config (set by `setup`), or
  `--source <name>`. If neither is set, the first set-up source in this fixed
  order: `openai`, `claude`, `gemini`, `openrouter`. If none is set up, it
  fails with `no_summarize_source`. A failed call fails; there is no cascade.
- `--verify` makes its verification call with the same source.
- The paid synthesis (and verification) is tracked as its own Run: one result
  from the synthesis source holding the summary Markdown and its citations,
  with `summary_of` set to the source Run's id. The source Run is unchanged.
- `max_cost` applies to the summary Run like any other.

Kept tools: `browse`, `html`, `jsonl`, `usage`, `cleanup`, `config`,
`completions`, `upgrade`, `install-skill`. `--json` prints the Run.

### MCP (three tools)

| Tool | Input | Output |
| --- | --- | --- |
| `research` | `question`, `depth?`, `only?`, `skip?`, `max_cost?` (lower only), `dry_run?`, `wait_seconds?` | Run summary: id, status, per-source status and citation counts, cost, skipped, next-step hint |
| `get_run` | `id`, `wait_seconds?`, `source?`, `cursor?` | summary, or one source's answer and citations, paged |
| `list_sources` | — | sources, engines and groups: set up or not, variants, price hints |

### JavaScript

```ts
import { createLibrarium } from 'librarium';

const librarium = createLibrarium();               // config + filesystem store
const run = await librarium.research(q, { depth: 'deep', only: ['exa'], maxCost: '1.00' });
const started = await librarium.research(q, { depth: 'deep', wait: false });
const later = await librarium.get(started.id, { wait: true });
librarium.sources();
await librarium.summarize(run);
// librarium/core: createLibrarium({ config, store })
```

### PHP

```php
$run = Librarium::research($q)->deep()->only(['exa', 'openai'])->maxCost('1.00')->run();
$plan = Librarium::research($q)->deep()->dryRun();
$queued = Librarium::research($q)->deep()->queue()->onQueue('research')
    ->then(fn (Run $run) => /* … */);     // $queued->id()
$run = Librarium::find($id)->refresh();  // one observation of pending deep sources
$run->evidence('exa');                   // redacted provider body
$run->toArray();                         // contract JSON
Librarium::sources();
```

Artisan: `librarium:research`, `librarium:show`, `librarium:sources`,
`librarium:prune`. The Laravel AI SDK evidence tool stays and reads Runs.

PHP method mapping: `run()` stays; `collect()` folds into stored evidence
(`$run->evidence()`, `$run->diagnostics()`); `collectSensitive()` is removed;
`submit()`/`retrieve()` fold into `queue()` + `find()`/`refresh()`;
`preview()`/`spendingBound()` become `dryRun()`; `using()`, `fanOut()`,
`group()`, `matching()`, `fallbacks()` become `only()`/`skip()`/`deep()`.

## 8. Configuration

JS (`version: 3`, written by `librarium setup`):

```json
{
  "version": 3,
  "sources": {
    "exa": { "key": "env:EXA_API_KEY" },
    "parallel": { "key": "env:PARALLEL_API_KEY", "processor": "pro" },
    "grok": { "key": "env:XAI_API_KEY", "search": "both", "enabled": false }
  },
  "engines": { "collector": "searchapi", "key": "env:SEARCHAPI_API_KEY" },
  "groups": { "visibility": ["chatgpt", "gemini-app", "google-ai-mode", "google-ai-overview", "copilot"] },
  "max_cost": "1.00",
  "runs": { "store": "filesystem", "path": "./agents/librarium", "keep_days": null }
}
```

PHP (`config/librarium.php`): `sources`, `engines`, `groups`, `max_cost`,
`runs` (`store`, `disk`, `path`, `connection`, `table`, `encrypt`,
`keep_days`), `timeout`. A source is set up when it has a key and `enabled` is
not `false`. A group name equal to a source or engine name is a config error.

Migration: JS 1.x configs migrate to v3 on load with a written backup
(providers become sources, extra profiles become options, `mode` and fallbacks
dropped with notices, custom groups kept as groups, the built-in visibility
group becomes a `visibility` group of engines). Config v2 never shipped. PHP
1.0 is unreleased; its config is rewritten. v1 run directories are not
readable by `show` (documented).

## 9. Firecrawl

- Firecrawl search becomes a built-in PHP source (`firecrawl`), written with
  Laravel HTTP like the other drivers, matching JS.
- `laravel-ai-librarium-firecrawl` keeps only browser collection (SDK
  `interact` and async `agent` modes). It registers `firecrawl` as an engine
  collector and lets apps declare custom engines by URL. Its async job handle
  lives in the Run's private state; its webhook is a wake hint for that Run.

## 10. Removed and renamed

| Today | Becomes |
| --- | --- |
| `run` | `research` |
| `-p provider/profile`, `-g`, built-in groups, `custom:`, `list_groups` | `--only` / `--skip` with sources, engines, or groups; `--deep` |
| `visibility` group | engines named in `only`, or a saved group |
| `--mode`, `mixed` | automatic |
| `--no-fallback`, fallbacks, reserves | removed |
| `--max-estimated-cost` | `--max-cost` |
| `plan`, `preview()`, `spendingBound()` | `--dry-run`, `dryRun()` |
| `status`, `check_async`, `get_results`, `retrieve()` | `show`, `get_run`, `find()`/`refresh()` |
| `answer`, `answer --verify` | `summarize [id]`, `summarize --verify` |
| `refine`, `--refine` | removed |
| `ls`, `init`, `doctor` | `sources`, `setup`, `setup --check` |
| `live-validation` | maintainer script |

Removed names fail with a message naming the replacement.

## 11. This package

`jkudish/librarium-spec`, published to npm (`librarium-spec`) and Packagist
(`jkudish/librarium-spec`). Data and tests only, no runtime code:

```text
SPEC.md
schema/request.schema.json  schema/run.schema.json  schema/stored-run.schema.json
sources.json                sources and engines in catalog order: variants,
                            options, credential env names, per-language
                            availability, and the legacy JS profile and PHP
                            profile ids each variant replaces
fixtures/selection/         config + request → selected sources, skips, budget outcome
fixtures/runs/              valid and invalid Run documents
fixtures/run-store/         RunStore contract cases
```

Pricing stays in each package (the JS pricing snapshot and PHP
laravel-ai-pricing), because they read different price sources. JS v1 config
migration is JS-only, so its fixtures live in the JS repo.
`scripts/check.mjs` validates the fixtures against the schemas and a reference
selection implementation; it is test-only and not published.

Both packages pin a minor version (`^1.0`) and run the fixtures in their test
suites.
This replaces `contracts/v1` in the JS repo and the PHP `typescript:repin`
step. The website reads `sources.json` for its provider grid and counts.

## 12. Verification

- JS: build, test, typecheck, lint, `test:workers`, `test:integration`,
  `test:pty`, `test:declarations`, and the shared fixtures.
- PHP: `composer test`, `analyse`, `format:check`, `validate --strict`, lowest
  and highest dependency lanes, shared fixtures, `pr:check` at the final head.
- Cross-language: the same fixtures pass in both; an unencrypted Run folder
  written by JS is read by PHP `find()` and vice versa.
- No live provider calls until the lead's canary, under a separately approved
  cap.
