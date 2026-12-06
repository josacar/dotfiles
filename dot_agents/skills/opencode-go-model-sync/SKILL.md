---
name: opencode-go-model-sync
description: Synchronizes OpenCode Go/Zen model lists and per-model USD/token pricing with the local opencode client config, crush config, and the bifrost config on rock-3a. Use when the user asks to update opencode models, add new OpenCode models, refresh model lists, keep model costs in sync across configs, or re-sync after upstream price changes.
---

# OpenCode Go/Zen Model Sync

Synchronizes model lists **and** per-model pricing from OpenCode's model APIs into three configs:

1. `dot_config/opencode/opencode.jsonc` in the chezmoi dotfiles repo (`~/.local/share/chezmoi`)
2. `dot_config/crush/crush.json` in the chezmoi dotfiles repo (`~/.local/share/chezmoi`)
3. `files/bifrost-config.json` in the rock-3a repo (`~/code/rock-3a`)

## When to Use This Skill

Use this skill when the user:

- Asks to "update opencode models" / "sync models" / "refresh prices"
- Wants new models from OpenCode Go or Zen added
- Wants crush and opencode configs kept in sync
- Mentions new models or price changes from OpenCode

## Sources of Truth

Both endpoints require `Authorization: Bearer $OPENCODE_API_KEY`:

- **Go**: `https://opencode.ai/inference/go/v1/models`
- **Zen**: `https://opencode.ai/zen/v1/models`

They return full metadata: `id`, `name`, `type`, `family`, `modalities`,
`capabilities.reasoning.supported`, `limit.context`, `limit.output`, and
`cost.text.input.price` / `cost.text.output.price` / `cost.text.input.cache.read`
in **USD per 1M tokens**.

Bifrost providers are the native ones: **`opencode-go`** (Go) and
**`opencode-zen`** (Zen/free). Do not use the old custom providers
(`opencode-go-openai`, `opencode-go-anthropic`, `opencode-go-free`).

## Model Selection

- **Go**: `type == "chat"` (skip `decision` and `embedding` entries).
- **Zen free**: `type == "chat"` with `input.price == 0` and `output.price == 0`.

## Steps

### 1. Fetch the metadata

```bash
curl -s https://opencode.ai/inference/go/v1/models -H "Authorization: Bearer $OPENCODE_API_KEY" -o /tmp/go.json
curl -s https://opencode.ai/zen/v1/models      -H "Authorization: Bearer $OPENCODE_API_KEY" -o /tmp/zen.json
```

### 2. Update `dot_config/opencode/opencode.jsonc`

- Keep the top-level `model` at `bifrost/opencode-go/deepseek-v4.1-flash`.
- Replace `provider.bifrost.models` with keys `opencode-go/<id>` and `opencode-zen/<id>`.
- Per model:
  - `name` from the API
  - `family` from `family`
  - `status: "active"`
  - `reasoning: true` and `interleaved: { "field": "reasoning_content" }` when `capabilities.reasoning.supported`
  - `cost: { input, output, cache_read? }` in per-1M tokens (`cache_read` only if > 0)
  - `limit: { context, output }`
  - `modalities: { input: [...], output: ["text"] }`; map any `image/*` to `image`

### 3. Update `dot_config/crush/crush.json`

- `models.large.model` = `opencode-go/deepseek-v4.1-flash`, `provider` = `bifrost`.
- Replace `providers.bifrost.models` with entries:
  - `id`: `opencode-go/<id>` or `opencode-zen/<id>`
  - `name`
  - `cost_per_1m_in`, `cost_per_1m_out`, `cost_per_1m_in_cached` (per 1M)
  - `context_window`: `limit.context`
  - `default_max_tokens`: `min(limit.output, 16384)`
  - `can_reason`: `capabilities.reasoning.supported`
  - `supports_attachments`: `image` in modalities input

### 4. Update `files/bifrost-config.json`

- Keep `providers.opencode-go` and `providers.opencode-zen`; their `keys[0].models`
  is **`["*"]`** — do not maintain per-model allowlists.
- Rebuild `governance.pricing_overrides` with one **exact** override per non-free
  Go chat model (skip `opencode-zen` free models and any model whose input and
  output prices are 0):
  - `id`: `opencode-go-<model-id>-pricing`
  - `name`: `<Name> pricing`
  - `scope_kind`: `provider`
  - `provider_id`: `opencode-go`
  - `match_type`: `exact`
  - `pattern`: the bare model id (no provider prefix)
  - `request_types`: `["chat_completion"]`
  - `pricing_patch`: **JSON-encoded string** with per-token USD
    (`price / 1_000_000`): `input_cost_per_token`, `output_cost_per_token`,
    and `cache_read_input_token_cost` when cache read > 0.

Bifrost's central datasheet already carries most OpenCode rates; the overrides
make the selected models explicit and fill gaps for new releases.

### 5. Validate

- All three files parse as JSON.
- Model ids are unique; `limit.context` and `limit.output` are non-null.
- Override ids and patterns are unique.
- No old provider names or removed model ids remain.

### 6. Commit and deploy

1. In `~/.local/share/chezmoi`: commit `dot_config/opencode/opencode.jsonc`,
   `dot_config/crush/crush.json` (and this skill if it changed), push.
2. Run `chezmoi apply` to deploy the client configs.
3. In `~/code/rock-3a`: commit `files/bifrost-config.json`, push.
4. Apply on rock-3a: `cd /home/selu/rock-3a && /home/selu/mitamae local bifrost.rb`
   (restarts the pod).

## Common Pitfalls

- **Do not** use `opencode-go-openai`, `opencode-go-anthropic`, or `opencode-go-free`;
  they no longer exist.
- **Do not** split Go models by API format: all Go chat models go through `opencode-go`.
- **Do not** store per-1M values in `pricing_patch`; divide by 1,000,000.
- **Do not** add overrides for free models (zero-value patches are no-ops).
- **Do not** forget `crush.json`; it uses a different schema than `opencode.jsonc`.
- **Do not** commit unrelated changes.

## Notes

- Default model: `bifrost/opencode-go/deepseek-v4.1-flash`.
- Expected counts at the time of writing: 32 Go chat models + 11 free Zen chat models.
- The rock-3a skill copy is managed by chezmoi (`dot_agents/skills/opencode-go-model-sync/`).
