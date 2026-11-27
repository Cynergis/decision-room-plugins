# Decision Room plugin

Lets Claude take part in team decisions held in **Decision Room by Cynergis**. The portal (decisions.cynergis.com) is the live view: the decision graph, reports, members and policies. Claude is where each person reasons, scores and contributes.

The plugin is a thin shell: a facilitator skill plus the address of the Decision Room connector. All data is read and written through the connector under your own Decision Room permissions, so Claude can never see or do more than you can in the portal (for example, other people's scores stay hidden until the driver reveals them).

## Install

**Claude Code**, inside Claude Code:

```
/plugin marketplace add Cynergis/decision-room-plugins
/plugin install decision-room@decision-room-plugins
```

**Claude Desktop:** Settings → Connectors → Add custom connector → `https://decisions.cynergis.com/mcp`.

## First use

Say **"Show my decisions"**. The first time, your browser opens Decision Room: sign in as usual (Google or email) and allow access. No terminal, no extra password.

In Claude Code, if the sign-in does not open by itself, run `/mcp`, choose `decision-room` and sign in.

## What Claude can do

| Who | Tools |
|---|---|
| Everyone | `list_decisions` (filter by client, domain, product, organization, team), `list_structure`, `get_brief`, `what_changed`, `whoami` |
| Client members | `create_decision` |
| Contributors | `add_option`, `add_item`, `score` (reviewers: objections and comments only) |
| Author or driver | `update_item` |
| Driver | `add_member`, `add_criterion`, `set_stage`, `set_scope`, `reveal_scores`, `attach_policy`, `publish_report` |
| Client admin or lead of the policy's level | `grant_waiver` |
| Approvers | `record_verdict` |

## Requirements

A Decision Room account in at least one client (ask a client admin to invite your email).
