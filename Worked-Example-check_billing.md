# Worked example: `check_billing`

This example shows how to build a read-only API tool with responses designed for speech.
It also demonstrates how to convert expected failures into useful messages instead of
raising exceptions. `check_billing` is a **plugin**: off until you turn it on, and then an
ordinary tool in your tools directory, like the ones described in [[Custom Tools]].
[`docs/tools.md`](https://github.com/wak31415/keryx/blob/main/docs/tools.md#plugins)
covers the plugins as a set.

*"What's the bill this month?"*, *"how much has this cost me?"*, *"what has Claude spent?"*
— the voice model answers these itself with the **`check_billing`** tool rather than
dispatching a task. It is read-only: two `GET`s against the provider's billing API and
nothing else. It declares `needs_pin=False` on purpose — asking what a number is changes
nothing — and it never puts a key, or any part of one, in its answer or in the log.

## Where the code lives

| File | What it holds |
|---|---|
| `src/keryx/integrations/billing.py` | the client: both providers, the month's arithmetic, the failure statuses, `redact` |
| `src/keryx/plugins/billing.py` | the tool: its description, its one parameter, and `check_billing_tool`, which reads the TOML and builds the reader |
| `src/keryx/plugins/templates/check_billing.py` | the one-line `.py` that `keryx plugins install` copies in |
| `src/keryx/plugins/templates/check_billing.toml` | the commented settings file it copies in beside it |
| `tests/integrations/test_billing.py`, `tests/plugins/test_billing.py` | the client against canned API responses; the tool through a stand-in `BillingReader`, so no test reaches the real billing API |

The row for it in `PLUGINS` (`src/keryx/plugins/__init__.py`) names its keys, how each is
validated, and its two secrets. The installed `.py` is only an import, so a fix to Keryx
reaches your copy without reinstalling.

## Turning it on

It needs an admin credential. The key the voice agent talks to the model with cannot read
billing: OpenAI's `/v1/organization/costs` wants an Admin key from
[the org's admin-keys page](https://platform.openai.com/settings/organization/admin-keys),
and Anthropic's cost report wants an `sk-ant-admin…` key. Both are secrets, so they stay in
`secrets.toml` and never in the plugin's file.

The easy way is `keryx setup` → **Plugins**: tick *Billing*, and it asks whose bill to
report, that provider's admin key, and a monthly budget. By hand:

```bash
uv run keryx config set OPENAI_ADMIN_KEY --stdin      # paste, then Ctrl-D
uv run keryx config set ANTHROPIC_ADMIN_KEY --stdin
uv run keryx plugins install check_billing --set monthly_budget=40
```

`install` refuses a secret given as `--set`. The plugin is offered from the next call; no
restart, for the files or for a key saved since the service started (the key is read from
the store when the tool is asked). `keryx plugins` shows whether it is on, and
`keryx plugins remove check_billing` turns it off and keeps its settings for next time.

If an admin key is not set, the tool tries the standard key and reports the resulting 401
error rather than hiding the tool.

## Its settings

`check_billing.toml`, in `~/.local/share/keryx/tools/` (`DATA_DIR/tools`), with a comment on
every key. Edit it by hand or walk the wizard again; every value is validated before it
is written. A hand edit that does not validate keeps the tool off at the next call, and
`keryx plugins` (or `keryx doctor`) says why; one that goes bad while a call is using the
tool makes it answer `not_configured` rather than crash.

| Key | What it is | Default |
|---|---|---|
| `provider` | whose bill it reports when the caller names none: `auto`, `openai` or `anthropic` | `auto` |
| `monthly_budget` | your monthly budget in dollars; `0` for none | `0` |
| `openai_project_id` | narrows the OpenAI spend figure to one project | blank: the organization |
| `openai_api_key_id` | narrows OpenAI *token usage*, not spend, to one `key_…` id | blank: all |
| `anthropic_workspace_id` | narrows Anthropic spend to one workspace | blank: the organization |

`auto` means **OpenAI** — the account the call you are on is running against. Say *"what
has Claude cost"* and the model passes `provider: anthropic` for the subagent side; the
tool's schema offers exactly those two values.

## What comes back

A tool result, for the model to speak — never read out verbatim:

```json
{
  "status": "ok",
  "provider": "openai",
  "scope": "organization",
  "currency": "USD",
  "spend_to_date": 31.4021,
  "projected_month_end": 96.14,
  "estimate": true,
  "period_start": "2026-08-01T00:00:00+00:00",
  "period_end":   "2026-09-01T00:00:00+00:00",
  "as_of":        "2026-08-11T09:14:03+00:00",
  "usage": {"input_tokens": 4.1e6, "output_tokens": 310000, "input_audio_tokens": 2.2e6,
            "output_audio_tokens": 1.4e6, "input_cached_tokens": 900000, "requests": 812},
  "top_line_items": [{"name": "gpt-realtime-2.1, input", "amount": 19.8}],
  "spoken": "OpenAI so far this month: 31.40 USD, on track for about 96 by month end."
}
```

- The period is the **UTC calendar month**, because that is how both providers bill.
- `projected_month_end` is a straight-line run rate computed here, not from the provider.
  The tool's description makes the model call it an estimate out loud. The elapsed window
  is floored at one day, so asking at half past midnight on the 1st does not project a
  dollar into two and a half thousand.
- `scope` matters: OpenAI's costs endpoint has no per-API-key filter, so the figure is the
  organization's (or one project's, `project:…`, with `openai_project_id`; Anthropic's is
  `workspace:…` with `anthropic_workspace_id`). Token *usage* can be narrowed to a single
  key with `openai_api_key_id`; spend cannot.
- Set `monthly_budget` and the answer gains `monthly_budget` and `budget_used_percent`, and
  the spoken line gains "…which is 31 percent of the budget". Neither provider serves a
  spend limit over the API, so that number is yours or nothing.
- A usage-endpoint outage does not lose the spend: `usage` comes back `{}` and the money
  figure still lands.

## When it fails

The tool returns a `status` and a `message` written to be spoken, never an exception and
never a credential:

| `status` | When | What the model is told to say |
|---|---|---|
| `not_configured` | no key for that provider, or a settings file that stopped validating | billing is not set up; offer to have Claude wire it up |
| `auth` | 401/403 | the credential was refused — it needs an *admin* key |
| `rate_limited` | 429, after one retry | rate-limited; offer to try again in a minute |
| `unavailable` | 5xx, timeout, DNS | did not answer; offer to try again |

Rate limits and 5xx are retried **once** after a second; auth failures are not retried.
Logs carry the key as `sk-admin…CRET` — first eight characters and last four — and error
details are reduced to the status code, because a provider's 401 body can quote the key
back at you.

## Provider-specific units

If you adapt this tool for another provider, check the billing units carefully. Anthropic's
amounts are decimal strings **in cents**, so `"123.45"` USD is `$1.2345` after division
by 100. OpenAI's `amount.value` is already a float in dollars. The two providers do not
agree, and a hundred-fold error in a spoken currency amount is a serious failure. A test
covers this conversion (`test_anthropic_amounts_are_cents_and_are_converted`).

## Using it as a template

For a tool of your own, the shape to copy is: a client behind a `Protocol` (here
`BillingReader`) whose only verb is `GET`, a failure type that carries a status and a
sentence to say, and a thin tool that turns one into the other. If it is only for you,
it goes in your tools directory ([[Custom Tools]]); if it is for everyone who runs Keryx
and only some of them want it, it is a plugin: a module in `src/keryx/plugins/`, a pair of
templates, and a row in `PLUGINS`.

---

Implementation details are in the repository's `CLAUDE.md` under *Billing reads, and only
reads*, at the top of `src/keryx/integrations/billing.py` and
`src/keryx/plugins/billing.py`, and in `SECURITY.md`.
