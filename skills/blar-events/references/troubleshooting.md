# Event troubleshooting

## Refused calls

A refusal means nothing was changed.

| The tool answers | Cause | Do |
| --- | --- | --- |
| `No product event type with id N exists for this company.` | A wrong id, or one of Blar's own events (a form question, a message) | Take ids from `list_event_types`. Questions and messages are edited through their milestone (`blar-messages`) |
| `event_type_ids: One or more EventTypes are already selected by another Feature.` | An event belongs to one feature | Ask the user which feature it shows; see the failure-recovery example |
| `event_type_ids: One or more EventTypes do not exist or belong to another company.` | A wrong id | Read `list_event_types` again |
| `event_type_ids: Only active EventTypes may be selected.` | The event is switched off | Hand off: ask Blar to switch it back on |
| `This action needs the 'mcp:activation:write' permission…` | `setup_update_event_type` without the activation setup permission | Ask the user to reconnect and approve it |
| `This action needs the 'mcp:features:…' permission…` | `replace_feature_event_types` without the feature permissions | Ask the user to reconnect and approve them |

## A milestone nobody completes

Check in this order and stop at the first failure:

1. **Measure it.** `get_condition_completion` with `milestone_id`: how many accounts met it, and
   `not_on_board`, the accounts whose board does not hold it at all.
2. **The event arrives.** `get_condition_completion` with the event at `count` 1 shows accounts.
   If not: the product does not send it, or the event is switched off. Hand off.
3. **The event counts.** `list_event_types`: `counts_for_milestones` is true. If false: `feature`
   null → attach it; `feature.status` `draft` → finish and publish the feature; `published` →
   call `publish_feature`, the event was attached and never published.
4. **The count is reachable.** `setup_get_milestone`: compare `required_count` with what accounts do
   (`get_condition_completion` at that count).
5. **Nothing it requires is missing.** `setup_get_milestone`: `requires`. A milestone that requires a
   responsible waits on accounts that have none.
6. **The accounts hold the feature.** `get_feature`: its `countries` and product match the
   accounts'. Plans and roles limit it too; those are read in the dashboard.
7. **The milestone is on a published board that applies to them.** `setup_list_milestones` gives its
   `pipeline_definition_ids`; `setup_list_board` for each shows the placement. `draft_change` `added`
   means it was never published (`blar-pipelines`); `unchanged` and `changed` are live. Check the
   placement's audience matches the accounts.

## A milestone completed by the wrong accounts

| Symptom | Cause | Fix |
| --- | --- | --- |
| Done for a whole team when one person acted | The event is `contact_company`, so the milestone is account-scoped | Intended for account facts. For a personal action, set `link_level` to `contact` |
| Done for one person, teammates still asked | The event is `contact` and the milestone is not account-scoped | For a fact about the business, set `account_scoped` on the milestone (`blar-milestones`) |
| Counted twice for one action | The product sends two events per action, or no stable id | Developers: one event per occurrence with a unique id |
| Applies to accounts that lack the capability | The owning feature is not limited to the accounts that have it | Narrow the feature, not the event: `update_feature` for its countries; plans and roles in the dashboard |

## Other symptoms

| Symptom | Cause | Fix |
| --- | --- | --- |
| An event the user expects is not in `list_event_types` | Blar never received one and it was not declared; it is switched off; or it is one of Blar's own events | Declare it or have the developers send it; ask Blar to switch an event back on; Blar's own events need no setup |
| Accounts lose every pipeline unexpectedly | `marks_account_lost` on a recoverable event | Unset it at once with `setup_update_event_type`; tell the user which accounts were affected so the team can recover them |
| New contacts never appear in activation | No event is marked `is_registration`, or the sign-up does not arrive | Mark the sign-up; check it arrives |
| An event detached from a feature still counts | Pipelines read the feature's published version | `publish_feature` on the feature it was detached from; `counts_for_milestones` then turns false |
| A renamed event "disappeared" | Looking for the old `name` | `key` is unchanged; search by it |
