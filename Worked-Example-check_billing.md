`check_billing` is a read-only API tool whose answers are written for speech. It turns
expected failures into sentences the model can say, instead of raising exceptions. Use it
as a model for your own tools.

`check_billing` is a **plugin**: it's off until you turn it on, and then it's an ordinary
tool in your tools directory, like the ones in [[Custom Tools]]. The
[plugins section of `docs/tools.md`](https://github.com/wak31415/keryx/blob/main/docs/tools.md#plugins)
describes all four plugins.

The voice model answers questions like these itself with `check_billing`, rather than
starting a task:

- *"What's the bill this month?"*
- *"How much has this cost me?"*
- *"What has Claude spent?"*

It's read-only: two `GET`s against the provider's billing API, and nothing else. It
declares `needs_pin=False` on purpose, because asking what a number is changes nothing.
It never puts a key, or any part of one, in its answer or in the log.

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

It needs an admin credential. The key the voice agent talks to the model with can't read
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

`install` refuses a secret given as `--set`. The plugin is offered from the next call,
with no restart. That's also true of a key saved after the service started, because the
tool reads the key from the store each time it's asked. `keryx plugins` shows whether the
plugin is on. `keryx plugins remove check_billing` turns it off, and keeps its settings
for next time.

If an admin key isn't set, the tool tries the standard key and reports the resulting 401
error rather than hiding the tool.

## Its settings

The settings are in `check_billing.toml`, in `~/.local/share/keryx/tools/`
(`DATA_DIR/tools`), with a comment on every key. Edit the file by hand, or walk the wizard
again, which validates every value before writing it.

If a hand edit doesn't validate, the tool is off from the next call, and `keryx plugins`
(or `keryx doctor`) says why. If the file goes bad while a call is using the tool, the
tool answers `not_configured` rather than crashing.

| Key | What it is | Default |
|---|---|---|
| `provider` | whose bill it reports when the caller names none: `auto`, `openai` or `anthropic` | `auto` |
| `monthly_budget` | your monthly budget in dollars; `0` for none | `0` |
| `openai_project_id` | narrows the OpenAI spend figure to one project | blank: the organization |
| `openai_api_key_id` | narrows OpenAI *token usage*, not spend, to one `key_…` id | blank: all |
| `anthropic_workspace_id` | narrows Anthropic spend to one workspace | blank: the organization |

`auto` means **OpenAI**, the account that the call you're on runs against. If you say
*"what has Claude cost"*, the model passes `provider: anthropic` for the tasks' side. The
tool's schema offers exactly those two values.

## What comes back

The tool returns a result for the model to speak from. It's never read out word for word:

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

- The period is the **UTC calendar month**, because that's how both providers bill.
- `projected_month_end` is a straight-line run rate that the tool computes itself; the
  provider doesn't supply it. The tool's description makes the model call it an estimate
  out loud. The elapsed time counts as at least one day, so asking at half past midnight
  on the 1st doesn't turn one dollar into a projection of two and a half thousand.
- `scope` matters. OpenAI's costs endpoint has no per-API-key filter, so the figure is the
  organization's. With `openai_project_id`, it's one project's (`project:…`). Anthropic's
  is one workspace's (`workspace:…`) with `anthropic_workspace_id`. Token *usage* can be
  narrowed to a single key with `openai_api_key_id`, but spend can't be.
- If you set `monthly_budget`, the answer gains `monthly_budget` and
  `budget_used_percent`, and the spoken line gains "…which is 31 percent of the budget".
  Neither provider offers a spend limit over the API, so the budget can only come from
  you.
- If the usage endpoint is down, the spend still comes through: `usage` comes back `{}`,
  and the money figure is still there.

## When it fails

The tool returns a `status` and a `message` written to be spoken. It never raises an
exception, and never returns a credential:

| `status` | When | What the model is told to say |
|---|---|---|
| `not_configured` | no key for that provider, or a settings file that stopped validating | billing isn't set up; offer to have Claude wire it up |
| `auth` | 401/403 | the credential was refused — it needs an *admin* key |
| `rate_limited` | 429, after one retry | rate-limited; offer to try again in a minute |
| `unavailable` | 5xx, timeout, DNS | didn't answer; offer to try again |

Rate limits and 5xx errors are retried **once**, after a second. Auth failures aren't
retried. Logs show the key as `sk-admin…CRET`: its first eight characters and last four.
Error details are reduced to the status code, because a provider's 401 response can quote
the key back to you.

## Provider-specific units

If you adapt this tool for another provider, check the billing units carefully. Anthropic's
amounts are decimal strings **in cents**, so `"123.45"` USD is `$1.2345` after division
by 100. OpenAI's `amount.value` is already a float in dollars. The two providers don't
agree, and a hundred-fold error in a spoken currency amount is a serious failure. A test
covers this conversion (`test_anthropic_amounts_are_cents_and_are_converted`).

## Using it as a template

For a tool of your own, copy this shape:

- a client behind a `Protocol` (here `BillingReader`) whose only verb is `GET`;
- a failure type that carries a status and a sentence to say;
- a thin tool that turns one into the other.

If the tool is only for you, it goes in your tools directory ([[Custom Tools]]). If it's
for everyone who runs Keryx, but only some of them want it, it's a plugin: a module in
`src/keryx/plugins/`, a pair of templates, and a row in `PLUGINS`.

---

For more detail, see the top of `src/keryx/integrations/billing.py` and
`src/keryx/plugins/billing.py`, and `SECURITY.md`.
