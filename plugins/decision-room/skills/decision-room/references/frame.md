# Frame (driver)

Goal: a question the team can actually answer, scored on criteria everyone understands, with guardrails attached before anyone scores.

## Steps

0. **Where it sits.** Call `list_structure`. Ask (or infer and confirm) the domain or subdomain, the products it concerns, and the owning organization or team. Pass them to `create_decision`; its result lists the guardrails inherited from those levels. Ask whether leads should see it (off by default).
1. **The question.** One sentence with a scope and a horizon: "Which one product do we focus on until end of January?" not "What should we do next?". Push back on questions that hide the answer ("Should we do X?" usually means "X versus what?").
2. **Criteria (3–5).** Each needs a name and a direction (`higher_is_better` or `lower_is_better`). Avoid overlap (impact and value are usually the same thing). Effort and risk are almost always needed.
3. **Options (2–5).** Real alternatives, including "do nothing / keep current plan" when relevant. If an option breaks a guardrail, record it anyway with `violates`, so the record shows why it was excluded.
4. **Guardrails.** Most are inherited from where the decision sits; read them back with their source. Use `attach_policy` only for an extra policy from another level. Hard constraints exclude; policies need a waiver from a client admin or the lead of the level that owns them.
5. **People.** `add_member` with roles: contributors score, reviewers comment and object (e.g. Compliance), approvers sign off, viewers read the approved report. People must already be members of the client (invite them in the portal first).
6. Move to **Examine** with `set_stage` and tell the user who now needs to score.

## Example

User: "Help me set up the decision on which product we focus on next."
You: propose question, criteria (Revenue in 6 months ↑, Effort ↓, Delivery risk ↓), options, guardrail C-04, members, all in one block → user confirms → record in one pass → give the portal link.
