# Decide: the decision report

The driver publishes the report (`publish_report`, markdown). Approvers approve or reject in the portal or with `record_verdict`. When every approver approves, the decision becomes approved.

Before publishing, call `get_brief`. If any option is still Contested or has an open objection, tell the driver and ask whether to publish anyway; if yes, say so in the report under Dissent.

## Template

```markdown
# <Decision title>: recommendation

## Recommendation
<One or two sentences: what we will do and the main reason.>

## Options considered
| Option | <Criterion 1> | <Criterion 2> | <Criterion 3> | Status |
|---|---|---|---|---|
| <title> | <avg> (spread <n>) | … | … | Agreed / Contested / Excluded |

## Why the others lost
- **<option>**: <one line>.

## Guardrails
- **<code>** <title>: <passed / excluded <option> / waived by <name> because <reason>>.

## Dissent
- <name> disagreed on <criterion/option> because <reason>. <How it was handled.>

## What must be true
- <assumption> — evidence: <source>, or "not yet evidenced".

## Reopen if
- <trigger, e.g. "the SOC 2 review is not done by 15 February">.

## Next steps
- <owner>: <action> by <date>.
```

Use only facts from the brief and the thread; do not invent numbers. Averages and spreads come from the brief.

## After approval

New information goes in as Evidence or an Outcome. If it hits a "Reopen if" trigger, tell the driver; a new report version (v2) records what changed.
