---
name: blar-milestones
description: Creates and arranges activation milestones on a pipeline's board through the Blar connector. Use when asked to "add a milestone", "add a step", "change the threshold", "require five invoices instead of three", "move it to another stage", "reorder the board", "make it optional", "either of these should count", "only for this segment or country", "remove this step", "regenerate the objective", or in Spanish "crear un hito", "agregar un hito", "cambiar el umbral", "mover el hito". Covers writing tracked milestones, choosing events and counts from data, placement, alternatives, audiences, objectives, and editing a running board.
---

# Blar milestones

A milestone is one step of a pipeline. The board says which milestones each stage holds, in order,
and for whom. Use `blar-pipelines` for the pipeline around them, `blar-events` for the events they
count, and `blar-messages` for forms and fixed messages.

## Kinds

| Kind | Met when | Create with | Use for |
| --- | --- | --- | --- |
| `tracked` | Product events reach their counts | `setup_create_milestone`, then `setup_place_milestone` | What the account does in the product: the backbone of a board |
| `form` | The contact answers or skips questions in the widget | `setup_create_form` | Learning what they want, their role, facts about the business |
| `outbound_message` | Blar has sent a fixed message | `setup_create_message` | A welcome or notice that reads the same for everyone |

Forms and messages are created and placed in one call; follow `blar-messages`. The rest of this
skill covers tracked milestones and the board.

## Safety rules

1. Milestone edits and every board change are drafts. Nothing reaches an account until
   `setup_publish`, which needs the user's explicit yes on the exact change.
2. Read before writing: `setup_get_milestone` and `setup_list_board`. When the milestone already has
   `has_unpublished_changes`, or the board shows a `draft_change` you did not make, show it to the
   user and ask before adding to it: publishing by name publishes those edits too.
3. Publish by name: the milestone in `milestone_ids`, its pipeline in `pipeline_definition_ids`.
   A milestone's edits and its placement publish separately; name both.
4. Confirm `setup_delete_milestone` and `setup_remove_placement` on anything you did not create.
5. Undo a draft with `setup_discard_changes`, passing `milestone_id` or `pipeline_definition_id`
   (one of each per call), never `discard_all`.

## Add a tracked milestone

1. Check the catalog and the events
2. Write it
3. Pick the counts from data
4. Create it
5. Generate the objective
6. Place it
7. Review and publish

For worked calls, read `references/examples.md`.

### 1. Check the catalog and the events

Call `setup_list_milestones` so you do not duplicate one, and `list_event_types` for its events. Each
event must belong to a published feature (`counts_for_milestones` true), or the milestone applies
to nobody. When one does not, stop and follow `blar-events`. A milestone that already exists can
sit on several pipelines: place it rather than create a copy. A booked meeting with the account's
executive is `calendar:meeting_scheduled`, often already on a milestone.

### 2. Write it

- **One outcome.** "Issue your first invoice", not "Set up billing and issue an invoice". A name
  that needs "and" is two milestones.
- **Name:** what the contact reads on their checklist. Start with a verb, use the product's words,
  about six words at most.
- **Description:** what the step is, where in the product it is done, and why it matters to the
  customer, in two or three sentences. It feeds the objective; a vague description produces vague
  guidance.
- **Conditions:** all have to be met. Use one unless the outcome needs two different actions.
- **Type:** `one_time` for nearly everything. `recurring` for a habit in `repeat_value`: Blar
  returns to it every `nudge_interval_percent` of progress.
- **`requires`:** only when the milestone is impossible without it. `responsible` when it involves
  the account's executive, `responsible_calendar` when it books time with them. Until that exists
  the milestone neither holds its stage nor is nudged. Once it exists, Blar guides the contact
  toward it like any other: `requires` does not make the step the executive's job. A step only the
  company's team can do is a task, not a milestone (Hand off in `blar-pipelines`).
- **Waiting for its event:** when the product does not send the event yet and nobody has agreed
  its key, create the milestone with `conditions: []` and say in the description which fact it
  waits for. It applies to nobody until `setup_update_milestone` gives it a condition; do not
  publish a board that depends on it (`blar-events`).

### 3. Pick the counts from data

Call `get_condition_completion` with the event in `events` at each candidate count and read
`rate_at_days`.

| The data says | Then |
| --- | --- |
| Nearly every account reaches it on day 0 | It guides nobody. Raise the count or drop the milestone |
| Almost none reach it by day 30 | It is a wall. Lower the count or move it to a later stage |
| First value | Count 1 |
| Core value | The smallest count that separates accounts that stay from those that leave |

When the data cannot tell which accounts stayed, ask the user. Show the rates you based the count
on.

### 4. Create it

`setup_create_milestone` returns the milestone with its conditions. It guides nobody until a
published board holds it.

A milestone true of the business rather than a person (plan paid, company profile complete) should
be met once per account. It becomes account-scoped by itself when it counts an account-level event;
otherwise set `account_scoped` with `setup_update_milestone`.

### 5. Generate the objective

The objective is the brief Blar's agent follows when it nudges a contact toward the milestone. It
is written from the milestone's published name, description and conditions and from the published
features owning its events, with their documents.

1. `setup_generate_milestone_objective`, then poll `setup_get_milestone` until
   `objective.generation_state` is `completed` or `failed`.
2. Read `objective.text`. When it misses or contradicts the description, fix the description or the
   feature's documents and request again. Once an objective exists, the agent follows it, not the
   description.
3. Request again whenever `objective.is_stale` is true (a condition changed), and after publishing
   a new name or description, which does not mark it stale.

### 6. Place it

`setup_place_milestone` appends it to a stage of the draft board: the primary pipeline's unless
`pipeline_definition_id` names another.

| Decision | Argument | Rule |
| --- | --- | --- |
| Stage | `stage` | A milestone may sit in two stages, never twice in one for the same audience |
| Order | `setup_update_placement` `position` (0 is first) | The order Blar guides in |
| Can the contact decline it | `is_required` | Every milestone holds its stage until done. The contact may decline an optional one, which then stops holding; a required one is not theirs to decline |
| Either of two | The same `group_key` on both | Required tracked milestones only, next to each other |
| Audience | `audience` | Empty means everyone |
| Board | `level` | `contact` guides people; `contact_company` only measures the account |

- **Alternatives:** use for two real ways to the same outcome (issue an invoice or import past
  ones). To let contacts opt out of a hard milestone, make it optional instead. `clear_group` removes one
  from its group.
- **Audience:** `project_id` (from `get_activation_filters`), `segment_id` and `role_keys` (from
  `setup_get_options`), `countries` or `excluded_countries` (never both). `role_keys` narrow forms
  and messages only: a tracked milestone's audience already follows the features owning its
  events. A segment's milestones add to the shared ones.
- **A tracked milestone for one role:** do not narrow the placement. Give the role the feature
  that owns the milestone's events and leave it out of the other roles
  (`setup_replace_role_features`; see "Decide how it is personalized" in `blar-pipelines`).
- **Account board** (`level: contact_company`): the milestones that define the company's
  progress, which the account's stage and health are judged by. For a B2B customer it is not
  optional: without it the pipeline's accounts get no stage. Place there the company's facts and
  make each account-scoped (`account_scoped: true`), so one teammate completing it completes it
  for all. Tracked milestones only; every placement is required; it takes no countries or roles.
  See "Lay out both boards" in `blar-pipelines`.

### 7. Review and publish

Follow "Review, then publish" in `blar-pipelines`: show its review report, wait for a yes, publish by name.

## Change a milestone on a running board

1. Read `setup_get_milestone`, and `setup_list_milestones` for the `pipeline_definition_ids` that place it.
2. Count who is affected: `list_activation_accounts` with `current_stages` for accounts in its
   stage now; for a new count, `get_condition_completion` at the old and the new count for how
   many complete it on publish.
3. Show the user this report and wait for a yes. The yes covers drafting and publishing exactly
   this change. When anything else is pending on the milestone or the board you will name, show it
   and ask again.

```markdown
Milestone: <name> (id <id>) — on <pipelines and stages>
Change: <what>
From: <current value>
To: <new value>
Accounts affected now: <n in the stage; n that complete it on publish>
Effect on publish: <accounts still on it are judged again | objective needs regenerating | …>
```

4. Draft the change, publish by name, then confirm.

| Change | Tool | Then |
| --- | --- | --- |
| Name, description, type | `setup_update_milestone` | After publishing a new description, regenerate the objective |
| A count, or its events | `setup_update_milestone` with `conditions` | The list replaces the whole: read `setup_get_milestone` and send every condition to keep, with the changed count. Accounts still on the milestone are judged again on publish, and the objective goes stale: regenerate it |
| Stage, order, required, group, segment, countries, roles | `setup_update_placement` | The product cannot be changed on a placement: place a tracked milestone again for it; a form or message for another product has to be created again |
| Off one board | `setup_remove_placement` | A tracked milestone stays in the catalog |
| Gone everywhere | `setup_delete_milestone` | `pending_deletion` while a published board still runs it |

`setup_get_milestone` shows `has_unpublished_changes` and `changed_fields`; `setup_list_board` shows each
placement's `draft_change`. Publish, then confirm both read clean.

## References

| Read | When |
| --- | --- |
| `references/examples.md` | Before the first create, place or edit |
| `references/troubleshooting.md` | A call is refused, or a milestone behaves wrongly after publishing |
