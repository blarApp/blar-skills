# Milestone troubleshooting

## Contents

- Refused calls
- After publishing
- When to stop and hand off

## Refused calls

A refusal means that call changed nothing. Earlier calls in the same sequence stand.

| The tool answers | Cause | Do |
| --- | --- | --- |
| `event_type_id: Event type N not found.` or `No event type with id N exists for this company.` | A wrong id | Take ids from `list_event_types` |
| `conditions: A milestone keeps at least one condition.` | `setup_update_milestone` with an empty `conditions` list | Leave `conditions` out to keep them; to retire the milestone use `setup_remove_placement` or `setup_delete_milestone` |
| `conditions: A tracked milestone's condition needs a count of at least 1.` | `required_count` 0 on a tracked milestone | 0 is only for an optional form question |
| `The contact role 'x' is archived, so it cannot be added.` | An archived role in `role_keys` that the placement did not already hold | Reactivate it with `setup_update_role`, or use another role |
| `A milestone cannot reference the same event type twice.` | Two conditions on one event | One condition with the higher count |
| `event_type: Event type must be active to be used in a milestone condition.` | The event was switched off | Hand off: reactivating it is done in the dashboard |
| `…: This stage already holds this milestone on this board.` (under `milestone`, `segment_id`, `countries` or `role_ids`) | The same milestone twice in a stage for overlapping audiences | Move the existing placement, or narrow the two audiences so they do not overlap |
| `group_key: OR-group members must occupy contiguous positions within the stage.` | Alternatives with a milestone between them | Reorder with `position` first, then group |
| `is_required: An optional milestone cannot be grouped.` | `group_key` on an optional placement | Make it required, or drop the group |
| `group_key: Only tracked milestones can be grouped.` | `group_key` on a form or message | Use `is_required=false` instead |
| `role_ids: A tracked milestone's audience follows from its features…` | `role_keys` on a tracked milestone | Decide it by the role's features instead: `setup_replace_role_features` |
| `role_ids: A form that captures the role is asked before the contact has one…` | `role_keys` on a form with a `captures_role` question | Leave that form for every role |
| `level: An account board only holds tracked milestones…` | A form or message on `contact_company` | Place it on the `contact` board |
| `is_required: An account board has nobody to ask, so all its milestones are required.` | `is_required=false` on `contact_company` | Leave it required |
| `countries: An account has no country…` | Countries on a `contact_company` placement | Remove them |
| `excluded_countries: Name the countries a placement is for, or the ones it is not for — not both.` | Both lists | Keep one |
| `account_scoped: A milestone that counts account-level events must stay account-scoped.` | Unsetting `account_scoped` while a condition counts an account-level event | Leave it, or change the event's `link_level` (`blar-events`) |
| `milestone_type: A recurring milestone must be a tracked milestone.` | `recurring` on a form or message | Keep `one_time` |
| `milestone_id: This milestone is being deleted; restore it first.` | Placing a milestone with `pending_deletion` | Restoring is done in the dashboard; or create a new milestone |
| A condition disappeared after `setup_update_milestone` | `conditions` replaces the whole list, and it was left out | Send the full list again, read from `setup_get_milestone`; nothing is live until published |
| `No contact role 'x' exists for this company. Its roles: …` | An unknown role key | Use one of the keys listed |

## After publishing

| Symptom | Check | Fix |
| --- | --- | --- |
| Nobody completes the milestone | The checks under "A milestone nobody completes" in the `blar-events` troubleshooting reference | Usually its event has `counts_for_milestones` false |
| It never appears on a checklist | `setup_list_board`: `draft_change` is `added` → never published. Or the account already left that stage. Or the account does not hold the owning feature | Publish; the other two are by design |
| Everyone completes it on entry | `get_condition_completion` at its count: high rate on day 0 | Raise the count or drop it |
| Accounts stall on it | `get_nudge_funnel` for the milestone; `rate_at_days` | Lower the count or add an alternative. Making it optional only lets contacts decline it |
| The edit is not live | `setup_get_milestone`: `has_unpublished_changes` true | `setup_publish` with the milestone in `milestone_ids` |
| The nudges still describe the old milestone | `objective.is_stale` true, or a name or description published after `objective.generated_at` (that does not mark it stale) | `setup_generate_milestone_objective` |
| The objective ignores a rule the description states | Read `objective.text` | Rewrite the description more plainly, publish, regenerate. The agent follows the objective, not the description |
| `objective.generation_state` is `failed` | `objective.generation_error` | Request again once; if it fails again, report the error and call `send_feedback` (`tool_error`) |
| A required milestone only the team can cause blocks everyone | It has no `requires` | Add `requires: ["responsible"]`, or make it optional |
| `setup_delete_milestone` returns `pending_deletion` | A published board still runs it | It goes when those pipelines are published. Tell the user it still runs until then |

## When to stop and hand off

- A milestone needs an event the product does not send: the company's developers.
- Restoring a milestone pending deletion: Blar's dashboard. A placement the draft removed comes
  back with `setup_place_milestone` at the same stage, or with `setup_discard_changes` for its pipeline.
- Checklist tips and pipeline variants: Blar's dashboard.
- A refusal not listed above whose message does not say what to change: report it verbatim and
  call `send_feedback` (`tool_error`).
