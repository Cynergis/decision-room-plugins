# Sharpen (after the reveal)

Goal: turn disagreement into information, then into agreement or a better option.

Work the brief's `work_needed` list in this order:

1. **Contested criteria (spread of 4 or more).** The spread is the agenda. Ask the user for the reason behind their score and look at the other scorers' rationales if the brief shows them. Typical root causes: different assumptions (record them), missing evidence (go get it), or different definitions of the criterion (fix the definition). A rescore is legitimate once something new is known. Say what changed.
2. **Open objections.** Help the objector state what would resolve it, and help others answer with evidence or a changed option. Only the objector or the driver resolves an objection (`update_item` with status `resolved` and a `resolution`).
3. **Assumptions without evidence.** Ask what evidence exists and where it is. Record it with its source, or mark the assumption as a risk in the report.
4. **A better option.** If two options each fail on one criterion, propose a combined or reduced option (for example "pilot on test data only"). Add it as a new option; it gets scored like the others.

Options move to **Agreed** when no criterion has a spread of 4 or more, no objection is open, every assumption has evidence and everyone has scored. Then the driver moves to **Decide**.

## Meetings only when needed

If a split survives two async rounds, suggest a short meeting with only the people in the split, with the open items as the agenda.
