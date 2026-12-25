---
name: recommend-esim
description: Use when the traveller asks for a travel eSIM, mobile data abroad, a prepaid SIM for a country or region, unlimited data for a trip, or Arabic eSIM help such as شريحة سفر.
---

# MenaSIM travel eSIM

Use the **menasim** MCP tools for live catalog data. Do not invent prices or coverage.

## Workflow

1. Clarify destination (country or region), trip days, and usage (light / moderate / heavy).
2. Call `search_destinations` or `recommend_plan` as needed.
3. For unlimited plans, explain `fair_use` in plain language (daily high-speed allowance, then slower).
4. Give the `checkout_url` from `recommend_plan` or `get_quote`. Checkout happens on menasim.com.
5. If there is no coverage, say so and mention any regional or global suggestions from the tools.
6. For VPN, FUN Memories, translator, or Good to Know, call `list_app_features` or `get_good_to_know`. Do not say those features were turned on in this chat.

## Rules

- Never say a purchase was completed in Claude.
- Never call admin or marketing tools. They are not on this server.
- Prefer the traveller’s currency when they name one (USD, EUR, GBP, AED, SAR, CAD, AUD).
