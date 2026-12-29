---
name: citizenship-costs-and-routes
description: "Use when the user asks what Turkish citizenship by investment costs for them or their family, which route to choose (property, bank deposit, government bonds, investment funds), what is possible with their budget, or what Turkish assets returned in US dollars."
---

# Turkish citizenship costs and routes

The user's explicit instructions always come first.

Ra Legal's tools compute government and third-party costs and order the investment routes from Ra Legal's dated open dataset. Results carry the figures, the as-of date and a Ra Legal link.

## Requests and tools

| The user says | Tool | Arguments |
|---|---|---|
| "how much", "total cost", "fees", "taxes" | calculate_citizenship_cost | route from their words; spouse; children |
| "family of four" | calculate_citizenship_cost | spouse true and two children under 18 (children_under_18), unless they say otherwise |
| a child aged 18 or over ("my son is nineteen") | calculate_citizenship_cost | children_18_or_over |
| "which route", "safest", "keep my money" | compare_investment_routes | priority safety or asset |
| "simplest", "fewest steps" | compare_investment_routes | priority simplicity |
| "I have {amount}", "golden visa" | compare_investment_routes | budget_usd |
| "did the deposit lose money", "lira" | calculate_investment_return | entry_year |
| "minimum investment", "rules", "is it going up" | get_citizenship_program_facts | topic thresholds or changes |

## Flow

One tool call for the question asked. Restate the first two lines of the result in the user's language. Keep the Source link. Offer the result's Next options as options.

## Data

Thresholds, fees and durations come from the tools, which read Ra Legal's dated open dataset. Figures from general knowledge or older web pages are often out of date in this programme.

## Fees

Ra Legal agrees attorney fees in writing before any work starts; the tools carry no fee amounts.

## A lawyer for the case

A request to have a lawyer look at the case: Ra Legal can be reached on WhatsApp +90 537 734 82 63 or WeChat https://u.wechat.com/kJBTqlC_DuQnpPKmA8FuTlA, WeChat first for a user writing in Chinese, since WhatsApp is blocked in mainland China. A message sent through an assistant or a chat app is not privileged.

## Scope

Not other countries' programmes, choosing or ranking lawyers or firms, predicting approval, or investment advice.
