# Escalation Ladders · Cedwyn

FOI / EIR / SAR / complaint escalation visual for the Great House Farm (Tŷ Mawr) case.

- **Intended path:** `https://bucklerfamily.estate/escalation/`
- **Group:** research
- **Visual:** ladder chart (Request → Reply → Internal review → Review outcome → Regulator → Parliament/tribunal). Solid nodes = completed; dashed hollow = next open rung; square = limit/closed.

## Status

Built 14 Dec 2026 from the Escalation Ladders snapshot. All 71 numbered webapp slots on the live registry were already occupied at build time; this app is ready for slot assignment and central registry entry.

## Local

Serve `public/` as a static root. Header/footer load from `/_cedwyn/` when hosted on the estate.

## Deploy notes

1. Register path `/escalation/` and a slot in `data/site-areas.json` + webapps index (or replace a chosen slot).
2. Point Cloudflare Pages / apex router at this repo’s `public/` (or snapshot branch).
3. Theme id: `escalation`.
