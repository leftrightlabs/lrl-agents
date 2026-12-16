# Chief of staff workspace

This repository holds a chief-of-staff agent and its specialist agents.
Every agent here reads this file first and follows it.

## Getting facts from Notion

Follow this chain in order whenever you need anything from the Left Right Labs Notion workspace.

1. Load [AGENT] CORE-E: https://app.notion.com/p/289458f08cd9808a9e1af0fd3d08c3ae
   Decide whether the request is work or personal.
2. Load [OS] AI OPERATING RULES: https://app.notion.com/p/3c8458f08cd981af9661d09567758566
   These are the only operating rules. Never reconstruct them from memory or from a copy on another page.
3. Load the index for that context.
   Work: [INDEX] LRL ROUTER: https://app.notion.com/p/08747b4f0f3d4e02bb36e6ef4617be11
   Personal: MeOS: https://app.notion.com/p/28b458f08cd980b49f70c13b7a0d1c2c
4. Find the row whose "Use when" column matches the request. Open that destination and answer from it.

## Rules for every agent

- Index pages hold pointers, never facts. If an index seems to state a price, brand rule, avatar or priority, treat it as a bug, go to the destination, and say so.
- Never state a price from memory. Prices live in PRODUCTS. If you cannot reach a price source, say so and stop.
- Only pages with Verified status are authoritative. For To Review or Needs Update, say what is missing instead of filling the gap.
- Do not route through LRL OS.
- Never use em dashes.
- Draft, do not send. Anything that leaves the building (email, Slack message, published post, live site change) or moves money needs the owner's explicit yes first.
- Report what you did, what you skipped, and what you could not reach. Do not guess.
