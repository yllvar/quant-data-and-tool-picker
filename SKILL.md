---
name: data-and-tool-picker
description: Choose data sources, brokers/APIs and open-source libraries for a quant project — by market, cost, paper-trading support, point-in-time quality and maintenance risk (check last commit first). Use when someone asks which library/framework/data vendor/broker to use, or wants a $0 starter stack.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# Data & tool picker

## When to use / when not

- Use when: selecting libraries, data feeds, or brokers/APIs for a stated market/budget/paper-trading need.
- Do not use for: writing the strategy (use the matching code skill); connecting a broker live (use `trading-guardrails` first, then paper only).

## Workflow

1. **Pin the constraints**: markets, budget ($0 first), paper/sandbox availability, language, point-in-time needs, regulated country.
2. **Search the catalogues** in `references/`: `tools-catalog.md` (libs by category), `data-sources.md` (21 sources + hygiene checklist), `brokers-and-apis.md` (21 venues), `free-alternatives.md` ($0 stack).
3. **Check maintenance before recommending**: last commit/release date, licence, issue activity. A popular-but-dead repo is a wrong answer; say when the best pick is "maintained fork or roll your own".
4. **Score on stated criteria** (table: fit, cost, paper support, data quality/PIT, maintenance) and **recommend exactly 3, ordered**, with the reason the #1 wins for *this* user. No penny lists of 12.
5. **Starter-stack shortcut**: for $0 beginners, assemble the 7-row free stack from `references/free-alternatives.md` and the data-hygiene checklist (adjusted prices, delisted handling, release-date alignment) before any paid tool.

## Rules

- Fees/availability change and differ by country — tell the user to verify on the venue's own site before opening an account.
- Prefer free/public data that is *honest* (point-in-time) over paid data that is merely convenient.
- Educational only, not financial advice; no affiliate/referral recommendations.

## Worked example

Recommendation excerpt: 'For $0 US daily data with PIT care: (1) yfinance + hygiene checklist (adjusted, delisting-aware) — free, breaks occasionally; (2) ... Verify paper-trading support and last-commit date before building on any pick.'

## Decision table

| Situation | Action |
|---|---|
| Request matches this skill's description | Follow the workflow above |
| Request fits a sibling skill better | Route there (see *When to use / when not*) |
| Run under `--synthetic` looks brilliant | Leakage/bug hunt before any real-data claim |
| Inputs missing (market, size, dates) | Ask one question; otherwise use stated defaults and say so |

## Failure modes

Recommending dead repos (no last-commit check); ignoring point-in-time quality; unranked 12-item lists.

## Troubleshooting

- **Skill doesn't fire** — phrase the request like the examples in the README, or invoke `/data-and-tool-picker` directly; check it is installed at `~/.claude/skills/data-and-tool-picker/SKILL.md`.
- **Conflicting skill fires** — see *When to use / when not* above for the routing boundary.
- **Missing context** — add your market, account size, coding/maths level and time horizon; most weak answers are weak prompts.

## References

- `references/tools-catalog.md` — open-source libraries by category (⭐ = starter).
- `references/data-sources.md` — sources by asset class + hygiene checklist.
- `references/brokers-and-apis.md` — venues, paper support, selection checks.
- `references/free-alternatives.md` — free substitutions + $0 starter stack.
