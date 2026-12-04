# Milestone examples

Ids and names are illustrative.

## Contents

- Happy path: add a tracked milestone with a count picked from data
- Guarded variant: change a threshold on a running board
- Failure recovery: alternatives that are not next to each other
- Anti-pattern and correction: removing a form to move it

## Happy path: add a tracked milestone with a count picked from data

The user asked: "Add a core-value step for invoicing."

1. **Check.** `setup_list_milestones {"kind": "tracked"}` has "Issue your first invoice" (count 1) and
   nothing at a higher count. `list_event_types`: "Invoice created" (id 43), feature "Invoicing",
   `published`. Ready.
2. **Pick the count.** Three calls to `get_condition_completion`, one per candidate:

   | Count | Rate at 7 days | Rate at 30 days |
   | --- | --- | --- |
   | 3 | 61% | 78% |
   | 5 | 38% | 59% |
   | 10 | 12% | 24% |

   Three is reached by most accounts within a week and separates little; ten is a wall. Propose
   five, show the table, and ask the user which accounts they consider retained. They agree on five.
3. **Create:**

   ```json
   setup_create_milestone {
     "name": "Issue five invoices",
     "description": "The account bills its customers from the Invoices section five times. By the fifth, invoicing has replaced their old process, which is when accounts stay.",
     "conditions": [{"event_type_id": 43, "required_count": 5}]
   }
   ```

   Returns `milestone_id` 89, one condition, `has_unpublished_changes` false.
4. **Objective.** `setup_generate_milestone_objective {"milestone_id": 89}` returns
   `request_status` `requested`. Poll `setup_get_milestone` until `objective.generation_state` is
   `completed`. Read `objective.text`: it names the Invoices section and the goal of five. Good.
5. **Place:**

   ```json
   setup_place_milestone {"milestone_id": 89, "stage": "core_value"}
   ```

   Returns the stage with the new placement, `draft_change` `added`.
6. **Review and publish.** Show the review report from `blar-pipelines`. After a yes:

   ```json
   setup_publish {"pipeline_definition_ids": [1]}
   ```

## Guarded variant: change a threshold on a running board

The user asked: "Five invoices is too many, make it three." The milestone is live and accounts are
on it, so spell out the effect before drafting.

1. `setup_get_milestone {"milestone_id": 89}`: one condition, `event_type_id` 43, `required_count` 5,
   `has_unpublished_changes` false, so nobody else has a draft on it. `setup_list_milestones` shows
   `pipeline_definition_ids` `[1]`: it sits only on Activation.
2. Count: `list_activation_accounts {"current_stages": ["core_value"]}` returns 64 accounts.
   `get_condition_completion` on event 43 at count 3 and at count 5 shows 23 of them already have
   three or four invoices.
3. Show the user:

   ```markdown
   Milestone: Issue five invoices (id 89) — on Activation, stage core_value
   Change: the count it needs, and its name
   From: 5 invoices, "Issue five invoices"
   To: 3 invoices, "Issue three invoices"
   Accounts affected now: 64 in core value; 23 of them complete it on publish
   Effect on publish: those 23 are judged again, complete it at once and may move to the next
   stage. The objective mentions five and needs regenerating.
   ```

4. After a yes, draft both edits in one call. `conditions` replaces the whole list, so it carries
   every condition the milestone keeps:

   ```json
   setup_update_milestone {"milestone_id": 89, "name": "Issue three invoices",
     "conditions": [{"event_type_id": 43, "required_count": 3}]}
   ```

   `setup_get_milestone` now shows `changed_fields` `["name", "conditions"]`. Nothing is live.
5. Publish by name, then regenerate:

   ```json
   setup_publish {"milestone_ids": [89]}
   setup_generate_milestone_objective {"milestone_id": 89}
   ```

6. Confirm `has_unpublished_changes` is false and, once generated, that `objective.text` says three.

## Failure recovery: alternatives that are not next to each other

The stage `set_up` holds, in order: "Complete your profile" (placement 301), "Invite your team"
(302), "Import your customers" (303). The user wants profile **or** import to be enough.

```json
setup_update_placement {"placement_id": 301, "group_key": 1}
setup_update_placement {"placement_id": 303, "group_key": 1}
```

The second is refused with: `group_key: OR-group members must occupy contiguous positions within
the stage.` The first call succeeded; the second changed nothing.

Recover by making them neighbours first, then grouping:

```json
setup_update_placement {"placement_id": 303, "position": 1}
setup_update_placement {"placement_id": 303, "group_key": 1}
```

`setup_list_board {"stage": "set_up"}` now shows profile and import at positions 0 and 1 with `group_key`
1, and "Invite your team" at 2.

## Anti-pattern and correction: removing a form to move it

**Wrong:** to move the expectations form from the shared board to the "Enterprise" segment, the
agent calls `setup_remove_placement` and then tries to place it again. A form that no board holds any
more, draft or published, is deleted with its questions: when that happens the second call fails
and the questions are gone.

**Right:** move it in one call:

```json
setup_update_placement {"placement_id": 310, "segment_id": 5}
```

The same holds for fixed messages. Tracked milestones survive `setup_remove_placement`, because they live
in the catalog.
