# WhatsApp troubleshooting

## Meta's answers

| What happened | Likely cause | Do |
| --- | --- | --- |
| Rejected: `INVALID_FORMAT` or variable errors | A variable first or last, adjacent variables, `#`/`$`/`%` inside one, too many for the text | Fix the body per "Writing" in `policy.md` and submit under a new name |
| Rejected: duplicate | Same body and footer as another template | Reuse the existing one |
| Rejected: content or `INCORRECT_CATEGORY` | Promotion filed as utility, or prohibited content | Reclassify as marketing or remove the content. Never resubmit a near copy |
| Recategorized utility → marketing | Generic greeting, promotional words, a welcome that motivates instead of informing | Rewrite anchored to a concrete item, or accept marketing. Example in `examples.md` |
| Paused for quality | Contacts block, report or ignore it | Stop the campaign, review the body and audience, resume only after fixing |
| Disabled | Third quality pause | Retire it; write a genuinely different template if the purpose remains |
| Sends fail with a per-user marketing limit | Meta caps how many marketing templates one person receives across all businesses | Not fixable by resending. Use a genuine utility template when the message is utility; otherwise wait |
| Number quality drops or limits shrink | Too many sends to cold or uninterested contacts | Cut volume, review opt-in, pause the worst templates |
| Account restricted or blocked | Policy violation or low quality across templates | "Blocks and pauses" in `SKILL.md`: report, stop, never open a new number to keep sending |

## In Blar

| Symptom | Check | Fix |
| --- | --- | --- |
| A new template does not appear | `setup_get_options` → `whatsapp_templates_in_review` | Wait for Meta, or read `rejected_reason` |
| A template's category differs from what was submitted | `setup_get_options` → `category` (Meta decides it) | Treat the stored category as the truth |
| A message says something wrong inside a wrapper template | The `{{ message }}` fill came from the milestone's `message_body` or Blar's agent | Fix the milestone copy or its description and documents (`blar-messages`, `blar-milestones`) |
| A contact received a custom-field value that should not be shown | The template reads `contact.custom_fields.<field>` straight from the CRM | Clean the field, or rewrite the template without it |
| Buttons or header need changing | The connector does not create or show them | Hand off to the dashboard |

## When to stop and hand off

- The request is high risk (financial, health) and no written approval exists.
- An account or number is blocked: the account owner decides, not the agent.
- The company's own WhatsApp policy contradicts this skill and the user wants to proceed anyway.
- Deleting or archiving a template: done in the dashboard.
