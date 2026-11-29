---
name: holehe-email-osint
description: "Use when the user wants to check which websites an email is registered on. Runs the Holehe Email OSINT - Email Checker, Find Registered Accounts Apify actor through its MCP server: confirm the inputs, make one run, then fetch and show every row."
---

# Holehe Email OSINT - Email Checker, Find Registered Accounts

Reverse email lookup: see which of 120+ sites (Instagram, GitHub, Discord, Spotify) an email is registered on. The owner is never alerted. OSINT.

Follow this plan. It is the README prompt, in the user's words:

> Check which websites an email is registered on with Holehe Email OSINT (anshumanatrey/holehe-email-osint).
> 1. Ask me for every email address I want checked, and confirm the list.
> 2. Run ONE check with all the emails together. No test runs, no repeats.
> 3. Fetch every result the run returns, not just the first page, and show them all: I pay for each one. Group by email: each site where it is registered, with any recovery hint, then the sites that could not be checked.

## Using the tool

- The `holehe-email-osint` MCP server (`https://mcp.apify.com?tools=anshumanatrey/holehe-email-osint`) runs the Apify actor `anshumanatrey/holehe-email-osint`. The first call asks the user to sign in to Apify; runs bill to their account.
- A run returns a dataset ID and an item count. Fetch the rows with the dataset tool using a `limit` equal to the item count (page with `offset` past 100). The server suggests 20, but the user pays for every row, so show them all.
- Make one run with every input together; do not start test runs or one run per item.
- No Apify account yet: https://apify.com/anshumanatrey/holehe-email-osint?fpr=free-access (Try for free: $5 of free usage every month, no card).
