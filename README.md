# hermes-commandcode-provider

A Hermes integration for [Command Code](https://commandcode.ai) — a **user-installed
provider profile override** plus a standalone **quota query** plugin. Ported from the
reference [pi-commandcode-provider](https://github.com/patlux/pi-commandcode-provider)
plugin, targeting the Command Code **Provider API** (GOAT plan path) — OpenAI chat
completions + Anthropic Messages, the `/alpha/*` usage endpoints, an always-live
model catalog, per-model metadata, pricing display, and a daily metadata drift check.

> Unofficial community integration. Not affiliated with or endorsed by Command Code.
> Requires a Command Code account, API key, and a plan with Provider API access.

## What it does

- **Live model catalog** — model IDs are **always fetched live** from
  `https://api.commandcode.ai/provider/v1/models`. They are **never hardcoded**; the
  snapshot only carries per-model *metadata* (image input, reasoning capability,
  selectable reasoning efforts, per-model output caps) that the API does not expose.
- **Two provider profiles, one wire each** — `commandcode` (OpenAI chat
  completions) and `commandcode-anthropic` (Anthropic Messages), both registered
  as a `$HERMES_HOME` override that supersedes Hermes's bundled `commandcode`
  profile. Each profile publishes only the ids its own endpoint accepts: Claude
  models are callable **only** through `/provider/v1/messages`, every other model
  **only** through `/provider/v1/chat/completions` (the other wire answers 400
  `unsupported_model` / "not supported on this endpoint"), so the picker list is
  filtered per profile.
- **Per-model metadata hooks** — reasoning effort clamping, per-wire vision
  default, per-model max-token caps, wired through the `ProviderProfile` hooks
  Hermes actually calls (`fetch_models`, `get_max_tokens`,
  `supported_reasoning_efforts`, `build_api_kwargs_extras`, `default_vision_model`).
- **Pricing injection** — Command Code's Provider API catalog has no prices, so a
  static table is injected into `agent.usage_pricing._OFFICIAL_DOCS_PRICING`
  (no editing of bundled core files; survives `hermes update`). Keys are
  `(provider, model)` for the plugin's own `commandcode` and
  `commandcode-anthropic` profiles. Injection is guaranteed before any session
  turn computes cost: the quota plugin's `on_session_start` hook re-runs a
  deferred install, and the provider profile's `fetch_models` does the same for
  profile-based sessions.
- **`/commandcode-quota`** — a standalone plugin slash command showing account
  usage/quota from the same alpha endpoints the Command Code CLI `/usage` uses
  (whoami, billing/credits, billing/subscriptions, usage/summary).
- **Metadata drift check** — `scripts/sync_catalog.py` regenerates the snapshot
  from the `command-code` npm CLI package; a GitHub Actions job runs the check
  daily (draft drift PR on change, hard failure when the check itself cannot
  run) while an offline contract-test job runs on every push and pull request.

## Layout

```
plugins/model-providers/commandcode/      # $HERMES_HOME plugin override
  __init__.py        # both ProviderProfile profiles + metadata hooks + pricing inject
  cache.py           # on-disk model catalog cache + offline fallback (enrich/cache_path/…)
  catalog.py         # per-model metadata snapshot (generated; NOT model ids)
  catalog_overrides.py # manual capability overrides merged over the snapshot
  pricing.py         # static pricing table + install_pricing()
  plugin.yaml        # manifest (kind: model-provider)
plugins/commandcode-quota/                # standalone plugin
  __init__.py        # register(ctx) → /commandcode-quota, -refresh, -status
  status.py          # /commandcode-refresh + /commandcode-status handlers
  quota.py           # alpha endpoint fetch + schema parsing
  quota_format.py    # text renderer
  plugin.yaml        # manifest (kind: standalone)
scripts/sync_catalog.py                   # metadata sync / drift-check (--write)
.github/workflows/commandcode-metadata.yml # tests on push/PR + daily drift PR + manual sync
tests/test_quota_plugin.py                # quota fetch/format contract test (run w/ python)
tests/test_cache_refresh.py               # cache/refresh/status contract test (run w/ python)
tests/test_catalog_metadata.py            # catalog snapshot + overrides contract test
tests/test_provider_profile.py            # profile hooks: wire split, effort clamp, vision default
tests/test_pricing.py                     # pricing table + tier mapping contract test
tests/test_sync_catalog_parser.py         # metadata-sync parser + exit-code contract test
```

All six suites run offline (stubbed Hermes core, fake `/models` server) via
`python tests/<name>.py`; CI runs them on every push and pull request.

### Metadata sources

Per-model metadata (image input, reasoning capability, selectable efforts,
per-model output caps) comes from two files:

- `catalog.py` — the **generated** mirror of the `command-code` CLI snapshot.
  Regenerated by `scripts/sync_catalog.py --write`, never edited by hand, so the
  daily drift job stays meaningful.
- `catalog_overrides.py` — this project's own declarations, merged over the
  snapshot at load time (`cache._catalog`, provider `__init__`) and untouched by a
  re-sync. Add an entry only with live evidence about the endpoint's behaviour,
  and drop it once upstream ships the same value.

The model ID list is always fetched live from `/models`; neither file carries it.

`models.md` uses `off` for models whose reasoning can be switched off (the
DeepSeek V4 family declares `("off", "high", "max")`). The generated snapshot
mirrors that value verbatim, while the profile treats `off` and Hermes' `none` as
**disable sentinels, not levels**: they are never advertised as selectable
efforts, never sent as `reasoning_effort` (the endpoint 400s on `off` — the CLI
omits the field instead), and never take part in the effort clamp. Turning
reasoning off is `reasoning_config.enabled = False`.

The profile also projects the snapshot onto the effort values the endpoint is
*known* to accept (`low`, `medium`, `high`, `xhigh`, `max`, live-probed in
`catalog_overrides.py`). That is the wire boundary: a level upstream adds — which
the parser deliberately carries into the snapshot as reviewable drift — is never
advertised as selectable and never sent until this project can vouch for it. A
model whose declared levels are all unverified simply has no effort knob.

## Install

### 1. Provider profile override

Copy the override into Hermes's user plugin directory so it supersedes the bundled
`commandcode` profile (same name, last-writer-wins):

```sh
# Windows (HERMES_HOME = %LOCALAPPDATA%\hermes by default)
mkdir -p "$HERMES_HOME/plugins/model-providers"
cp -r plugins/model-providers/commandcode "$HERMES_HOME/plugins/model-providers/commandcode"
```

Set the API key:

```sh
export COMMANDCODE_API_KEY="user_..."
# or COMMAND_CODE_API_KEY (legacy alias)
```

**Model IDs are never hardcoded.** `/model` and `provider_model_ids('commandcode')`
fetch the live catalog from `/provider/v1/models` and merge the profile's
`fallback_models`. Set the API key to get the full live catalog; without it the
curated fallback list appears.

### 2. Quota plugin

```sh
mkdir -p "$HERMES_HOME/plugins"
cp -r plugins/commandcode-quota "$HERMES_HOME/plugins/commandcode-quota"
hermes plugins enable commandcode-quota
```

Then in a session: `/commandcode-quota`.

> Standalone plugins are opt-in — disable and re-enable via `hermes plugins`.
> The bundled `model-provider` plugins are loaded by `providers/` discovery and
> need no enable step; the quota **standalone** plugin does.

### 3. Catalog cache & refresh/status commands

Every live model fetch (`provider_model_ids`, `/model`) now persists the
enriched catalog to `<HERMES_HOME>/cache/commandcode-models.json` (written
atomically by `plugins/model-providers/commandcode/cache.py`), so the last
live-observed catalog — model ids plus the `context_length` windows seen live —
survives a failed fetch, and the two commands below fall back to that file when
`/models` is unreachable. (Hermes itself reads per-model metadata from its own
catalog sources, not from this file.) The quota plugin registers two commands to
manage and inspect the cache:

- `/commandcode-refresh` — re-fetch the catalog (live first, disk-cache
  fallback). Live result: `Command Code model catalog refreshed (N models from
  live).` Unreachable but cached: `Command Code model catalog unchanged (N
  models remain available). <warning>`. Overlapping refreshes are coalesced
  (returns "refresh already in progress").
- `/commandcode-status` — redacted provider diagnostics: last refresh source
  (`live`/`cache`/`empty`), model count, last success/attempt ISO timestamps
  ("never" when unset), cache path, endpoint, and any warning. URLs are trimmed
  to `protocol://host/path` and key/token/secret values are scrubbed.

Cache location defaults to `<HERMES_HOME>/cache/commandcode-models.json`;
with `HERMES_HOME` unset it falls back to Hermes' own default home
(`%LOCALAPPDATA%\hermes` on Windows, `~/.hermes` elsewhere). Override it with
`COMMANDCODE_MODELS_CACHE`. The refresh fetch timeout (default 10 s) is
configurable via `COMMANDCODE_MODELS_TIMEOUT_MS`.

## Model metadata sync & drift

The `catalog.py` snapshot is generated from the `command-code` npm CLI package.
The Provider API `/models` endpoint returns only `id`/`name`/`context_length`;
reasoning capability, selectable efforts, image input, and per-model output caps
live in the CLI package's `reference/models.md` and `dist/cli.mjs`.

```sh
# Report-only: exit 0 when current, 1 on drift, 2 when the check cannot run
python scripts/sync_catalog.py

# Regenerate catalog.py + README version
python scripts/sync_catalog.py --write

# Pin a specific CLI version
python scripts/sync_catalog.py command-code@1.100.1 --write
```

The GitHub Actions workflow runs the check daily; on drift (exit 1) it opens a
draft PR with the regenerated `catalog.py` + `README.md` for review. Exit 2 — npm
or the CLI's parser failed — fails the job instead of opening a PR built from an
error report. A manual `sync` dispatch regenerates and pushes the result
straight to the default branch.

That split is what keeps the daily job meaningful: exit 2 is reserved for a table
the parser cannot read at all (no rows, a malformed row, a repeated model id with
*conflicting* efforts, a missing bundle marker, an npm failure), while *data*
surprises are drift. A new reasoning-effort value is the case that matters —
upstream adding `off` for the DeepSeek V4 family once turned a routine re-sync
into eleven days of red builds, because the parser validated effort values
against a frozen allowlist. Effort values are now checked for shape and carried
into the snapshot, with anything unfamiliar listed in the report for review.
`tests/test_sync_catalog_parser.py` pins that contract offline.

## Environment variables

- `COMMANDCODE_API_KEY` (or legacy `COMMAND_CODE_API_KEY`) — Provider API key.
- `COMMANDCODE_BASE_URL` / `COMMANDCODE_ANTHROPIC_BASE_URL` — per-profile base-URL
  overrides (proxy/custom deployment).
- `COMMANDCODE_MODELS_URL` — models-endpoint override (tests/mocks).
- `COMMANDCODE_MODELS_CACHE` — catalog cache file path override (default
  `<HERMES_HOME>/cache/commandcode-models.json`).
- `COMMANDCODE_MODELS_TIMEOUT_MS` — `/commandcode-refresh` live-fetch timeout in
  milliseconds (default `10000`).

## Notes & divergence

- **Pricing table** — `pricing.py` is a hand-maintained port of the reference
  plugin's `src/pricing.ts`, re-synced from it on 2026-09-24; the Command Code
  Usage page stays authoritative for billed amounts. Keys are the bare
  lowercased model id (`resolve_billing_route` strips the vendor prefix), and
  Claude models are keyed under `commandcode-anthropic` because that is the only
  wire that serves them.
- **Pricing tiers**: Hermes `PricingEntry` supports a single tier threshold with
  whole-request `*_above` replacement, carried for all four rates including
  cache writes. Single-threshold models (`grok-4.6`, `qwen3.7-plus`, the `gpt-6`
  family) map exactly; a multi-threshold model (`qwen3.7-flash`) keeps its real
  base rate plus the highest tier, so only the intermediate tiers are
  approximate (documented in `pricing.py`). DeepSeek V4 shows the documented
  off-peak rate (17h/day). `xai/grok-4.7` is listed at its 40% launch discount,
  which the reference table expires on 2026-09-27 — re-sync after that date.
- **No Go-plan `/alpha/generate` transport and no OAuth browser login** — this
  integration targets the Provider/GOAT path only. Add those only if you need
  Go-tier accounts.

## License

MIT
