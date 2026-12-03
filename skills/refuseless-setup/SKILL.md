---
name: refuseless-setup
description: Install, authenticate, verify, and repair the Refuseless provider for Pi (pi-refuseless), or wire the same gateway up through models.json. Use when installing pi-refuseless, when Refuseless models are missing from /model or --list-models, when a request fails with 400 about reasoning_effort or max tokens, or when the user asks to add Refuseless, abliterated DeepSeek, GLM, Kimi, or MiniMax models to Pi.
---

# Refuseless on Pi

Refuseless (`https://api.refuseless.com/v1`) speaks `openai-completions`. Two ways in: install this package, or declare the provider in `models.json`. Prefer the package — it refreshes the catalog from `GET /v1/models` and maps upstream metadata (vision, prices, effort levels) for you.

## Define done

Do not report success until all three hold, in this order:

```bash
pi --list-models refuseless          # 8 rows, 1.0M context, 65.5K max-out
pi auth check --provider refuseless  # "ready" — not "not_ready", not "invalid"
```

```bash
curl -s https://api.refuseless.com/v1/chat/completions \
  -H "Authorization: Bearer $REFUSELESS_API_KEY" -H "Content-Type: application/json" \
  -d '{"model":"deepseek-v4.1-flash-fast","messages":[{"role":"user","content":"ok"}],"max_tokens":16}'
```

The first two only prove the configuration parses. The third is the only one that proves the key and the gateway are alive. If the key lives in `auth.json` rather than the environment, obtain it with `pi auth print-api-key --provider refuseless` and pass it as a header instead of exporting it.

## Path A — install the package

```bash
pi install npm:pi-refuseless                                   # released package
pi install git:github.com/kylinholmes/pi-refuseless            # from source
pi -e .                                                        # one run, not installed
```

Then authenticate. `REFUSELESS_API_KEY` in the environment is the non-interactive route and wins over nothing else, so also check that no stale `auth.json` entry overrides a wrong value:

```bash
export REFUSELESS_API_KEY=abl_...
pi auth login refuseless --api-key    # stores it; reads the key without echoing, needs a TTY
```

**Never print, log, echo, or commit the key.** `pi auth print-api-key` is for piping into a header, not for display.

`/login`, `/model`, `/thinking`, and `/reload` are interactive. Change files or environment variables and tell the operator what to press; do not try to drive these from a script.

## Path B — models.json only

`~/.pi/agent/models.json` (or `<agent-dir>/models.json`). Every key under `providers` is independent, so this is also how to attach any other OpenAI-compatible endpoint. A provider ID that Pi does not know needs `baseUrl` and `api`; `baseUrl` alone is enough to route a built-in provider through a proxy.

```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "refuseless": {
      "name": "Refuseless",
      "baseUrl": "https://api.refuseless.com/v1",
      "api": "openai-completions",
      "apiKey": "$REFUSELESS_API_KEY",
      "models": [
        {
          "id": "deepseek-v4.1-flash-fast",
          "name": "DeepSeek V4.1 Flash 1017",
          "reasoning": true,
          "input": ["text", "image"],
          "cost": { "input": 0.01, "output": 0.08, "cacheRead": 0.002, "cacheWrite": 0 },
          "contextWindow": 1048576,
          "maxTokens": 262144,
          "thinkingLevelMap": { "off": "off", "minimal": null, "low": "low", "medium": null, "high": "high", "max": "max" }
        },
        {
          "id": "glm-5.3-abliterated",
          "name": "GLM 5.3 Abliterated",
          "reasoning": true,
          "input": ["text"],
          "cost": { "input": 1, "output": 2, "cacheRead": 0.15, "cacheWrite": 0 },
          "contextWindow": 1048576,
          "maxTokens": 131072,
          "thinkingLevelMap": { "off": null, "minimal": null, "low": "low", "medium": null, "high": "high", "max": "max" }
        }
      ]
    }
  }
}
```

Five omissions fail silently — check every model entry against them:

| Field | If omitted |
| --- | --- |
| `input` | defaults to `["text"]`; images are dropped without an error. All models but `glm-5.3-abliterated` take images. |
| `cost` | all rates zero, `/usage` reports nothing. USD per million tokens, all four fields required. |
| `thinkingLevelMap.medium` | must be `null`; the gateway only accepts `off`, `low`, `high`, `max`, so a literal `medium` is a 400. |
| `thinkingLevelMap.off` | `null` on models that cannot disable thinking (`glm-*`, `kimi-*`, `minimax-*`), `"off"` on `deepseek-*`. |
| `$schema` | no editor validation; typos surface at request time. |

A half-written provider entry — `name`, `baseUrl`, `api`, no `apiKey`, `models: []` — is worse than no entry: `pi auth check --provider refuseless` says `ready` while `--model` says `invalid`. Delete it or complete it.

`maxTokens` is not published upstream; use the vendor's per-model values (131072 for most, 262144 for `deepseek-v4.1-flash-fast`, 512000 for `minimax-m3.1-flash`) and 65536 for anything unknown. The gateway rejects the field above 1,000,000, and `maxTokens` shares the window with the prompt, so a huge value fails once the prompt grows.

`compat` is not required: `max_completion_tokens`, `max_tokens`, `store: false`, `stream_options`, `prompt_cache_key`, and `reasoning_effort` are all accepted. Add `"compat": { "maxTokensField": "max_tokens", "supportsStore": false }` only if the gateway starts rejecting them.

## Diagnose by the error text

| What you see | Cause | Fix |
| --- | --- | --- |
| `400 reasoning_effort must be one of off (or none), low, high, or max` | a level maps to `minimal`, `medium`, or `xhigh` | set those levels to `null` so Pi hides them |
| `400 This model does not allow reasoning off` | `off` maps to a string on a model that cannot disable thinking | `off: null` |
| `400 The max tokens field must not be greater than 1000000` | `maxTokens` too large | lower it, well under `contextWindow` |
| `401` | key unresolved | `pi auth check`, then check the variable name in `apiKey`, `auth.json`, and the environment |
| `ready` but `--model` yields `invalid` | incomplete `models.json` provider stub | remove the stub or complete it |
| images ignored | entry omits `input` | `"input": ["text", "image"]` |
| `/usage` shows zero cost | entry omits `cost` | fill all four rates |

## Ground truth

`GET /v1/models` (with the key) is the only authority on model ids and prices — never invent either, and never guess a price. Upstream fields map like this: `vision` → `input`, `pricing.*` (discounted rate wins over `regular`) → `cost`, `context_length` → `contextWindow`, `reasoning_efforts` → `reasoning` plus `thinkingLevelMap`. `maxTokens` is not published; this package carries the vendor's per-model values and falls back to 65536.

## Refresh is not an install step

A catalog snapshot ships in the package, so `/model` is populated immediately and offline. Pi refreshes in the background, persists the result, and skips the next check for four hours after a successful one. A failed refresh never empties the list. Do not go looking for a "refresh" command; `pi update --models` is for Pi's own catalog, not this gateway.

## Checklist

- [ ] `pi --list-models refuseless` shows 8 models with the right context/max-out
- [ ] `pi auth check --provider refuseless` prints `ready`
- [ ] one live `chat/completions` call returns a completion
- [ ] key exists only in the environment or `auth.json`, never in a tracked file
- [ ] no stub provider left behind in `models.json`
