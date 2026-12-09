---
name: blar-pipelines
description: Designs, builds and publishes activation pipelines through the Blar connector. Use when asked to "create a pipeline", "set up activation", "build the onboarding journey", "add a free trial pipeline", "change what starts or ends the pipeline", "change the stages or time limits", "publish the setup", "discard the draft", "build this pipeline from our spreadsheet", "onboarding for an add-on", "test the pipeline", "simulate a contact going through it", or in Spanish "crear un pipeline", "armar el pipeline de activación", "crear este pipeline desde la planilla", "pipeline para un módulo adicional", "probar el pipeline", "simular el flujo", "publicar los cambios". Covers entry and exit events, stages, mapping a company's own plan to Blar's stages, add-ons, time limits, the draft and publish cycle, trying it on a test account, what the connector cannot do, and the order in which to build events, milestones and messages.
---

# Blar pipelines

Build an activation pipeline end to end: the events that start and end it, its stages, its board,
and putting it live. Load the companion skill for each part:

| Part | Skill |
| --- | --- |
| The product events a pipeline starts, ends and counts on | `blar-events` |
| The milestones and where they sit on the board | `blar-milestones` |
| Fixed messages, forms, and what Blar writes on its own | `blar-messages` |
| Measuring how a pipeline performs | `blar-activation` |

## Model

| Piece | What it is | Tools |
| --- | --- | --- |
| Pipeline | Entry events, exit events and rules | `setup_list_pipelines`, `setup_create_pipeline`, `setup_update_pipeline` |
| Event | Something that happened in the product | `list_event_types`, `setup_update_event_type` |
| Feature | A product capability; it owns the events that show it in use | `list_features`, `replace_feature_event_types` |
| Milestone | Events to reach, a form to answer, or a message to send | `setup_list_milestones`, `setup_get_milestone`, `setup_create_milestone`, … |
| Role, segment | Who a contact is and what class of customer their account is | `setup_get_options`, `setup_create_role`, `setup_replace_role_features`, `setup_create_segment`, `setup_update_segment` |
| Board | Which milestones each stage holds, in order, and for whom | `setup_list_board`, `setup_place_milestone`, `setup_update_placement`, `setup_remove_placement` |
| Publication | What is draft and what is live | `setup_get_pending_changes`, `setup_publish`, `setup_discard_changes` |

- **Primary pipeline:** the company's activation. Every company has one; every tool reads it when
  no pipeline is named. With no entry events it starts when a contact registers.
- **Stages**, in fixed order: `hand_off`, `set_up`, `first_value`, `core_value`, `repeat_value`.
  An account that finishes the last one is activated.
- **Two boards per pipeline:**

  | Board | Does | Holds | Empty means |
  | --- | --- | --- | --- |
  | `contact` | Guides and nudges each person toward their next step | Tracked milestones, forms and messages, narrowed by role, country or segment | The pipeline takes nobody in (the primary holds everyone at `hand_off`) |
  | `contact_company` (the account board) | Measures the company: the account's stage, health and activation that the dashboard's account panel and account metrics show | Tracked milestones only, all required | The pipeline's accounts get no stage or status of their own |

  For a business customer (B2B: several people per account) both are needed; for one person per
  account (B2C, a sole practitioner), the contact board is enough. See "Lay out both boards" in
  step 7.

## Live or draft

| Change | Takes effect |
| --- | --- |
| `setup_create_pipeline`, `setup_update_pipeline`, `setup_update_event_type` | At once |
| A new milestone | Exists at once; guides nobody until a published board holds it |
| Edits to a milestone, its conditions or its words | Draft, until `setup_publish` |
| Any board change (place, move, remove) | Draft, until `setup_publish` |
| A published feature's events | After `publish_feature` |

## Safety rules

1. Publishing reaches real accounts: milestones appear on checklists, messages go out, removed
   milestones leave, changed conditions are judged again. Before `setup_publish`, show the user the
   review report below and wait for an explicit yes.
2. Publish by name: pass `pipeline_definition_ids` and `milestone_ids`. Use `publish_all` only when
   the user asks for everything, and then show everything pending on every pipeline first: it also
   publishes drafts teammates left.
3. Read `setup_get_pending_changes` before editing. If it shows changes you did not make, show them to
   the user and ask before touching those boards.
4. Never call `setup_discard_changes` on drafts you did not write without the user's yes. It cannot
   be undone.
5. Confirm live changes (`setup_create_pipeline`, `setup_update_pipeline`, `setup_update_event_type`) before calling.
6. Report what a response says, never what was intended. A refused call names the rule it broke;
   look it up in `references/troubleshooting.md`.

The `setup_` tools are listed only to a connection that can call them: the reads need a Blar
admin of an approved company, and the writes also need the activation setup permission. When the
`setup_` tools are missing, or only the read ones are there, say which case it is, ask the user to
connect as an admin or to disconnect, reconnect and approve the permission on Blar's consent
screen, then stop.

## Workflow

Copy this checklist and track it:

- [ ] 1. Read what exists
- [ ] 2. Agree on the pipeline with the user
- [ ] 3. Decide how it is personalized (roles, segments, countries)
- [ ] 4. Make the events exist and count (`blar-events`)
- [ ] 5. Create or adjust the pipeline
- [ ] 6. Set the time limits
- [ ] 7. Build the milestones and the board (`blar-milestones`, `blar-messages`)
- [ ] 8. Review with the user, then publish
- [ ] 9. Check it works

For a first build, or when unsure of the call order, read `references/examples.md`.

### 1. Read what exists

Call `setup_list_pipelines`, `setup_list_board` for both levels, `setup_list_milestones`, `list_event_types`,
`list_features` (`status` = `published`), `setup_get_options` and `setup_get_pending_changes`. Summarize for the user: the
pipelines, each board as a table, and anything pending.

### 2. Agree on the pipeline

Ask in one message and wait for the answers. Never choose these on the company's behalf.

- **Who is it for?** Every account, or a segment, product or country.
- **What starts it?** The fact that puts an account on it.
- **What ends it?** The fact after which it no longer applies (a first payment, a cancellation),
  if any.
- **What does success look like at each stage?** One sentence per stage, in the company's words.
- **How long does an account have** before it is given up on?
- **Is the customer a company with several people, or one person?** Several people (B2B) means
  the company's progress is what the team tracks, so the pipeline needs an account board.

| Stage | The question it answers | Typical milestones |
| --- | --- | --- |
| `hand_off` | Did we meet them and learn what they want? | A welcome, an expectations form |
| `set_up` | Can they start using the product? | Settings done, team invited, data imported |
| `first_value` | Did the product do its job for them once? | The first real use of the core feature |
| `core_value` | Do they use it enough to keep it? | The core action at the count that predicts staying |
| `repeat_value` | Is it a habit? | The core action kept up, a second feature adopted |

**When the user brings a plan of their own** (a spreadsheet, a slide, a list of columns), map it
before building and show the mapping:

1. Sort each step into one of three kinds. Something the contact does in the product is a tracked
   milestone. Something Blar says or asks is a fixed message or a form. Something the company's
   team does (a call, a review, a check on their side) is a task, not a milestone: leave it out of
   the board and tell the user, see Hand off. Follow the user's own marking (colors, owners);
   ask about any step it leaves unmarked rather than guessing.
2. Put each column's milestones in Blar's stages by what they prove, using the table above, not
   by the column's position. The five stages are fixed and keep their names; a column whose steps
   are all the team's own, or that is empty, gets no stage.
3. Spread the milestones so no stage holds more than three required ones. A long "follow-up"
   column usually splits into `first_value`, `core_value` and `repeat_value`.
4. Columns that mean pausing an account (stand by, on hold, blocked) are not stages: an account is
   paused from Blar's dashboard.

### 3. Decide how it is personalized

Ask whether everyone gets the same pipeline. When they do not, pick the mechanism from this table
and set it up before building the board.

| The pipeline differs by | Mechanism | Tools |
| --- | --- | --- |
| What the person does (owner, staff) | Role. Each role holds features; a tracked milestone reaches only the contacts holding the features behind its events. Forms and messages are narrowed with `role_keys` | `setup_create_role`, `setup_replace_role_features`; `audience.role_keys` |
| The kind of customer (small business, enterprise) | Segment. A placement for a segment adds to the shared board for its accounts | `setup_create_segment`, `setup_update_segment`; `audience.segment_id` |
| Country | Countries on the pipeline or on a placement | `countries`, `excluded_countries` |
| Product | A placement or feature for one product | `audience.project_id` |
| What they bought (plan) | The account's plan and its features | Hand off: plans are managed in Blar's dashboard |
| An add-on the account bought | A pipeline of its own that starts on the purchase, and a feature for the add-on that owns its events. The contacts must hold that feature: give it to their roles, or to the plans that include the add-on | `setup_create_pipeline`; `replace_feature_event_types`; `setup_replace_role_features` |
| An answer they give | A variant board routed by a form answer | Hand off: Blar's dashboard |

A contact holds the features of their role (and its parent), of their account's plan, and any granted
to them, together. A contact with neither a role nor a plan holds every published feature. A
feature no role or plan holds reaches only those contacts.

`setup_create_role`, `setup_update_role`, `setup_replace_role_features`, `setup_create_segment` and
`setup_update_segment` are live at once, with no draft. `setup_replace_role_features` changes the
milestones of contacts already in a pipeline: confirm the exact list with the user first.

Then tell the user what their product has to send for it to work: follow "Recommend what the
product should send" in `blar-events`.

### 4. Make the events exist and count

Follow `blar-events` before building anything else. A milestone on an event that no published
feature owns is never met by anyone. For a company that has not integrated yet, declare the events
there (`setup_declare_event_types`) and hand the developers the list of keys and fields to send.
When the keys are not yours or the user's to choose (another team will name them), do not invent
them: build those milestones without conditions and publish only once the events exist (see "When
the event does not exist yet" in `blar-events`).

### 5. Create or adjust the pipeline

- **Activation itself:** use the primary. Do not create a second pipeline for it.
- **The name** is unique in the company: read the names in `setup_list_pipelines` first.
- **No start event yet:** create it with `entry_event_type_ids` empty. It takes nobody in; set the
  entry with `setup_update_pipeline` once the event exists.
- **Another pipeline** (a trial, a re-onboarding): `setup_create_pipeline` with `entry_event_type_ids`
  and, when it ends on a fact, `exit_event_type_ids`.

**A pipeline that runs before activation** (a free trial) needs the primary to stop taking every
contact at sign-up: give the primary entry events of its own with `setup_update_pipeline` (for a trial,
the payment that ends it). Otherwise each contact is in activation from sign-up and the new
pipeline waits until activation ends. This changes who enters activation from then on, so agree it
with the user first. When the new milestones are for everyone from sign-up, put them on the
primary's board instead of creating a pipeline.

Rules the engine enforces:

- An event cannot both start and end a pipeline.
- Exit events are terminal facts, never recurring activity: Blar asks only whether one ever
  happened on the account.
- Nobody enters a pipeline twice.
- A contact is in one pipeline at a time, the primary included. A pipeline they qualify for while
  in another waits in a queue and starts when that one ends.
- While the primary starts on registration, no other pipeline can start on a sign-up event.
- A contact whose exit event already happened never enters.
- Name `countries` or `excluded_countries`, never both. The primary takes neither.

### 6. Set the time limits

Read `effective_rules` in `setup_list_pipelines`. Pass `rule_overrides` only when this pipeline's pace
differs from the company's:

- `lost_after_days`: days before an account still in the pipeline is marked lost.
- `stage_health_thresholds`: per stage, `at_risk_days` and `off_track_days` (at-risk lower).
- `max_followups_default`: follow-ups Blar sends after a first unanswered message.

The primary takes only `lost_after_days`. `setup_update_pipeline` replaces `rule_overrides` whole: send
every override to keep. On a short pipeline, check the inherited stage thresholds fit inside
`lost_after_days`; a 14-day trial cannot wait 14 days to call a stage off track.

### 7. Build the milestones and the board

Follow `blar-milestones` for tracked milestones and placements and `blar-messages` for forms and
fixed messages. Lay the board out by these rules:

- One to three required milestones per stage; five to nine in the whole pipeline.
- Order by dependency. Within a stage, the order is the order Blar guides in.
- A stage holds a contact until each milestone in it that applies to them is done. A contact can
  decline or skip only the optional ones.
- Never leave the contact board empty: the primary then holds everyone at `hand_off`, and any
  other pipeline takes nobody in.
- A stage holding nothing that applies to a contact is passed through, and the pipeline completes
  once its last applicable milestone is done. A milestone without conditions applies to nobody.
  So never publish a board whose later stages hold only milestones waiting for their events:
  contacts would pass them, complete, and never come back, since nobody enters a pipeline twice.
- Split by audience only when the milestones differ.

**Lay out both boards** for a B2B customer, in this order:

1. **The account board first.** What the company has to achieve to count as activated, one to
   three tracked milestones per stage, in the company's words ("schedule set up", "20 bookings",
   "first payment collected"). This is what the account's owner and the reports read.
2. **Then the contact board.** Who in the company does each step: the same milestones, placed
   for the roles that do them (role features, see step 3), plus the welcome, forms and messages.
3. **Make the company's facts account-scoped** (`setup_update_milestone` with
   `account_scoped: true`): when any teammate completes one, it is done for everyone, and Blar
   stops asking the rest. Leave personal steps (logging in, a person's own first use) per contact.

An account board milestone also needs events a published feature owns; one waiting for its event
holds the account in that stage, like on the contact board. For a pipeline other than the
primary, read the primary's account board first and follow the same shape.

### 8. Review, then publish

1. Call `setup_get_pending_changes`, and `setup_list_board` for both levels of every pipeline you will
   publish. Fix any `publish_blockers` first: one blocker refuses the whole call.
2. For every tracked milestone, confirm it has conditions, that its events have
   `counts_for_milestones` true in `list_event_types`, and that `setup_get_milestone` shows a
   generated objective. One without conditions is not ready: stop and say so.
3. Count who is affected now: `list_activation_accounts` with `current_stages` set to the stages
   that change. A published change can reach contacts already in those stages, not only new ones.
4. Show the review report and wait for an explicit yes.
5. Call `setup_publish` with the pipeline in `pipeline_definition_ids` and the edited milestones in
   `milestone_ids`.
6. Show the result report.

`setup_publish` never publishes features, even with `publish_all`. Publish each pending one with
`publish_feature` (the `blar-activation` skill's `references/configuring.md`).

**Review report** (before publishing):

```markdown
## Pipeline: <name> (<primary | starts on …, ends on …>)
Time limit: <lost_after_days> days

| Stage | # | Milestone | Kind | Condition or content | Required | Alternatives | Audience | Change |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| set_up | 1 | … | tracked | Invoice created × 1 | yes | — | everyone | added |

Will go live: <n> placements added, <n> changed, <n> removed; milestones edited: <names>
Milestones deleted on publish: <names, or "none">
Accounts in the affected stages now: <n>
Not ready: <milestones whose events do not count or without an objective, or "nothing">
Features pending, published separately: <names, or "none">
Other pending drafts I will not publish: <list or "none">

Publish this? Accounts on the pipeline are affected at once.
```

**Result report** (after publishing):

```markdown
Published: <pipeline>, <milestones>
Still pending: <what setup_get_pending_changes returns, or "nothing">
Next check: <what to measure and when>
```

### 9. Check it works

- `setup_list_pipelines`: `has_contact_milestones` is true and `has_unpublished_changes` is false.
- Try it on a test account: put it on the pipeline, act as the contact (fire events, let time
  go by, answer nudges) and read what Blar does at each step. Follow `references/testing.md`; it
  erases the test account's progress and its messages really go out, so get the user's yes first.
- Once accounts enter, read one with `list_account_milestones`: its board shows the milestones.
- After one or two weeks, measure with `blar-activation`: `get_condition_completion` by stage
  shows where accounts stall.

## Changing a running pipeline

Draft the change (`setup_update_placement`, `setup_place_milestone`, `setup_remove_placement`,
`setup_update_milestone`), then run step 8. After publishing, Blar brings the accounts already
on the pipeline in line: milestones ahead of where a contact is start applying, and removed ones
stop applying to those who have not done them. What a contact did stays done, and a stage they left
is not reopened. A shorter `lost_after_days` gives the accounts it would end at once a few days of
grace.

Find which change is worth making first with `get_nudge_funnel` and `get_condition_completion`
(`blar-activation`).

## Hand off

The connector cannot do these. Tell the user where each is done, and call `send_feedback` once per
gap a tool should have covered.

| Need | Where |
| --- | --- |
| Test one pipeline against another, or personalize one by a form answer | Blar's dashboard |
| Archive or delete a pipeline; checklist tips; who owns a pipeline's accounts | Blar's dashboard |
| Plans and their features; a role's parent; which field names the segment | Blar's dashboard |
| Business hours, weekends, time between messages; any rule on the primary besides `lost_after_days` | Blar's dashboard |
| Send a new event from the product | The company's developers and their Blar contact |
| Pause an account (stand by, on hold) and resume it | Blar's dashboard |
| A step the company's team completes (a call, a review, granting access) | A task for the team, not a milestone. If it must hold the stage, the product or their CRM sends an event when the team marks it done, and a tracked milestone counts it |
| An email Blar sends with fixed words | Not available: fixed messages go on WhatsApp or the widget |
| A fixed message at a set time, or after hours without a reply | Not available: a fixed message goes once, when the contact reaches it. Blar's agent follows up on its own toward the next milestone |
| Stage names of the company's own | Not available: the five stages are fixed |
| An automation on a pipeline other than the primary | Not available: `create_automation` runs on the primary only |

## References

| Read | When |
| --- | --- |
| `references/examples.md` | A first build, or unsure of the call order |
| `references/troubleshooting.md` | A call is refused, or a published pipeline misbehaves |
| `references/testing.md` | Trying a published pipeline on a test account before customers reach it |
