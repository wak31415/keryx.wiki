# Worked example: `check_billing`

This example shows how to build a read-only API tool with responses designed for speech.
It also demonstrates how to convert expected failures into useful messages instead of
raising exceptions.
[`docs/tools.md`](https://github.com/wak31415/jarvis-voice-agent/blob/main/docs/tools.md#writing-your-own)
explains the implementation steps.

*"What's the bill this month?"*, *"how much has this cost me?"*, *"what has Claude spent?"*
— the voice model answers these itself with the **`check_billing`** tool rather than
dispatching a task. It is read-only: two `GET`s against the provider's billing API and
nothing else. It is deliberately **not** PIN-gated — asking what a number is changes
nothing — and it never puts a key, or any part of one, in its answer or in the log.

## It needs an admin credential

The key the voice agent talks to the model with cannot read billing: OpenAI's
`/v1/organization/costs` wants an Admin key from
[the org's admin-keys page](https://platform.openai.com/settings/organization/admin-keys),
and Anthropic's cost report wants an `sk-ant-admin…` key. `jarvis setup`'s billing section
asks for them, or:

```bash
uv run jarvis config set OPENAI_ADMIN_KEY --stdin      # paste, then Ctrl-D
uv run jarvis config set ANTHROPIC_ADMIN_KEY --stdin
```

If an admin key is not set, the tool tries the standard key and reports the resulting 401
error rather than hiding the tool.

## Which provider

`BILLING_PROVIDER` is `auto`, which means **OpenAI** — the account the call you are on is
running against. Say *"what has Claude cost"* and the model passes `provider: anthropic`
for the subagent side. `openai` and `anthropic` pin it either way.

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
  The prompt makes the model call it an estimate out loud. The elapsed window is floored at
  one day, so asking at half past midnight on the 1st does not project a dollar into two
  and a half thousand.
- `scope` matters: OpenAI's costs endpoint has no per-API-key filter, so the figure is the
  organization's (or one project's, with `OPENAI_BILLING_PROJECT_ID`). Token *usage* can be
  narrowed to a single key with `OPENAI_BILLING_API_KEY_ID`; spend cannot.
- Set `BILLING_MONTHLY_BUDGET` and the answer gains `monthly_budget` and
  `budget_used_percent`, and the spoken line gains "…which is 31 percent of the budget".
  Neither provider serves a spend limit over the API, so that number is yours or nothing.
- A usage-endpoint outage does not lose the spend: `usage` comes back `{}` and the money
  figure still lands.

## When it fails

The tool returns a `status` and a `message` written to be spoken, never an exception and
never a credential:

| `status` | When | What the model is told to say |
|---|---|---|
| `not_configured` | no key for that provider | billing is not set up; offer to have Claude wire it up |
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
covers this conversion.

---

Implementation details are in the repository's `CLAUDE.md` under *Billing reads, and only
reads* and at the top of `src/jarvis/integrations/billing.py`.
