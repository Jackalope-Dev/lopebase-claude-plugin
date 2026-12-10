---
name: site-check-in
description: Check how the user's LopeBase sites and apps are doing this week. Use when they ask how things are going, what needs attention, or for a weekly check-in on their properties.
---

# Site check-in

1. Call `get_health` for what needs attention right now: failing checks, connections whose data stopped refreshing, and steps waiting on the user.
2. Call `get_digest` for this week's numbers next to last week's.
3. Call `list_notifications` for anything waiting on review.
4. For each property with problems, call `list_notes` to see what earlier sessions left.

Reply with a short summary: what is broken first (with the `fix_url` for each), then the numbers that moved most, then what is waiting on the user. Do not change anything unless the user asks.
