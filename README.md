# Waypoint for Claude

Waypoint gives Claude live data in the middle of a conversation. Ask as you
normally would, and Claude picks the right lookup from a catalog of over a
thousand capabilities: flight fares and hotels, product prices, homes and
rentals, job openings, sports scores, company and market data, earnings,
filings, court records, laws and regulations, patents, research papers,
economic statistics, the weather and web pages. You never sign up for any of
the sources behind them.

What a lookup finds is kept in your Waypoint Library, so a later chat can find
it again without fetching it twice. Waypoint also remembers what you ask it to,
such as your role or how you like answers written, and keeps the summaries,
plans and drafts you ask Claude to save, for any assistant you connect.

## What this plugin contains

- Two skills that tell Claude when and how to use Waypoint:
  `using-waypoint` (find, price, run and report lookups; use your saved memory
  and Library) and `get-started` (a new user's first lookup, and how credits
  work).
- One remote MCP server reference, `https://mcp.waypoint.ing/mcp`, in
  `.mcp.json`.

There is no local code: no scripts, hooks, commands, agents, binaries or
downloads.

## What it sends, and where

- Tool calls go to `https://mcp.waypoint.ing/mcp` over HTTPS. That is the
  only destination.
- Signing in goes through Waypoint's own OAuth sign-in at `waypoint.ing` when
  you connect. The plugin holds no keys or credentials.
- Waypoint stores the inputs of each lookup, the results you keep, and the
  facts and documents you ask it to remember, in your Waypoint account.
  Waypoint never receives your conversation, only what Claude sends in a tool
  call.
- You can turn history off, delete kept results (restorable for up to 30 days),
  forget facts, or delete everything at once at waypoint.ing. Details are in the
  [privacy policy](https://waypoint.ing/privacy).

## Accounts and credits

Browsing the catalog and checking prices work without an account. Running a
lookup needs a free Waypoint account, which you can create when you connect. A
daily free allowance covers some lookups; the rest are paid from a prepaid
balance of Waypoint credits. Credits are bought only at
[waypoint.ing](https://waypoint.ing/pricing), never inside Claude, and the
plugin never asks for payment details. You agree to spending once, when you
connect, and Claude also shows its own approval prompt before a tool runs,
following your Claude settings. Every paid result reports what it cost and the
balance left.

## Setup

1. Install the Waypoint plugin.
2. Connect Waypoint: on claude.ai and in Cowork, open the plugin's page and
   connect Waypoint under Connectors; in Claude Code, run `/mcp` and sign in.
3. Ask a question that needs live data, for example what a return flight from
   London to New York costs next month.

If you already added Waypoint as a connector, the plugin uses the same server,
so you see one set of Waypoint tools.

## Support

- Email: support@waypoint.ing
- Help: https://waypoint.ing/support
- Terms: https://waypoint.ing/terms
- Privacy: https://waypoint.ing/privacy

Waypoint is made by Silent Machines, Inc.
