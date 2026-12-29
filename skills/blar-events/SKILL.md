---
name: blar-events
description: Configures the product events Blar's activation runs on, through the Blar connector. Use when asked "which events do we receive", "set up the events", "mark the sign-up event", "this is a churn event", "make this event count", "only count the ones where…", "count online bookings apart", "which field has the user id", "start tracking this event", "why does nobody complete this milestone", "which events should we send", "which fields should the event carry", "how do we send the role", or in Spanish "configurar los eventos", "qué eventos tenemos", "qué campos mandamos en el evento", "contar solo los que…", "filtrar el evento". Covers naming and classifying events (sign-up, account-level, churn), counting only some of an event's records, saying which field holds the user or the account, tying them to published features so milestones can count them, and recommending the events and fields the product should send, including role, country and segment.
---

# Blar events

An event is something that happened in the company's product. Events are activation's only
evidence: a pipeline starts and ends on them, and a tracked milestone is met by counting them.

The product sends events to Blar. An event type the product posts appears in `list_event_types`
the first time one arrives, or as soon as it is declared with `setup_declare_event_types`. An
event that is switched off is received but not stored; `list_event_types` with `switched_off` true lists
those. Two limits follow: only what Blar receives exists, and only since
it started arriving. Blar's own events (form answers, messages it sends, app sessions) are not
listed and need no setup. One of Blar's own is listed: `calendar:meeting_scheduled`, a meeting
booked on a team member's connected calendar. It counts for everyone with no feature until a
published feature claims it.

## The rule that decides everything

> A tracked milestone counts an event only for the contacts whose **published** features own it.
> An event with no feature, with a draft feature, or attached to a published feature that was not
> published again since, counts for nobody.

The feature decides who has the capability (by plan, product and country); the event proves they
used it. `counts_for_milestones` in `list_event_types` is the one field that says the event is
attached **and** published. Never infer it from `feature.status`.

## Event fields

| Field | Meaning |
| --- | --- |
| `event_type_id` | What every other tool takes |
| `key` | The product's own name for it; never changes |
| `name` | The label on milestones and timelines |
| `feature` | The feature it is attached to (`id`, `name`, `status`), or null |
| `counts_for_milestones` | True once that feature was published with the event attached |
| `link_level` | `contact`: a person did it. `contact_company`: it happened to the account |
| `is_registration` | A sign-up event: it creates the contact and their account |
| `marks_account_lost` | A churn event: each occurrence closes the account's open pipelines |

These appear only when set:

| Field | Meaning |
| --- | --- |
| `filters` | Only records passing every filter are stored |
| `user_id_field`, `account_id_field` | The field that says whose the record is. Absent: the posted `user_id` and `account_id` |
| `unique_by_field` | Records sharing this field's value count once |
| `view_of_event_type_id` | A filtered view: it counts the records of that event its filters accept |

## Workflow

1. List the events the pipeline needs
2. Check each one arrives
3. Configure each one
4. Attach each counted event to a published feature
5. Report readiness

For worked calls, read `references/examples.md`.

### 1. List the events the pipeline needs

| For | The event | Note |
| --- | --- | --- |
| Entering activation | The sign-up (`is_registration`) | The primary starts on it when it has no entry events |
| Starting another pipeline | A fact that puts the account on it | Not a sign-up event while the primary starts on registration |
| Ending a pipeline | A terminal fact: first payment, cancellation | Never something that recurs |
| Each tracked milestone | The completed action, one event per occurrence | Needs a published feature |
| Churn | The cancellation (`marks_account_lost`) | Account-level |

Match each to a row of `list_event_types`. When the user describes an action in their own words,
propose the matching event and confirm it before using it.

### 2. Check each one arrives, or declare it

Call `get_condition_completion` with the event in `events` at `count` 1. Accounts with `met_at` set
have sent it. None means the event is new, or the product does not send it for real accounts yet.

When the product does not send an event yet (a company still integrating), agree its key and name
with the user and declare it with `setup_declare_event_types`. The pipeline can then be built on
it, and the developers get the exact keys in the recommendation from
`references/event-contract.md`. Say plainly that nobody completes a milestone on a declared event
until the product really sends it.

### When the event does not exist yet

| The situation | Do |
| --- | --- |
| The user and their developers agree the key now | Declare it (`setup_declare_event_types`) and build on it |
| Someone else will name it (another team, a product not built yet), or the user cannot say | Do not declare a key you made up: a declared key stays in the catalog and the developers may send another. Create the milestone without conditions, say in its description which fact it waits for, and add the condition with `setup_update_milestone` once the event arrives |

A milestone without conditions applies to nobody: it holds no stage and is never nudged. Keep the
board unpublished while a stage depends on such milestones (see the board rules in
`blar-pipelines`), and list each one in the readiness report as "no event yet".

### 3. Configure each one

`setup_update_event_type` is live at once, for events that arrive from then on. Show the user each change
and wait for a yes.

| Set | When | Never |
| --- | --- | --- |
| `name` | Always: the company's words ("Invoice created", not `inv.new`) | — |
| `link_level` = `contact` | A person does it | — |
| `link_level` = `contact_company` | It happens to the account with nobody behind it (plan paid, nightly import). Milestones counting it become account-scoped | On actions a person takes |
| `is_registration` | The one event that means a new contact and account exist | On more than the sign-up |
| `marks_account_lost` | The event that means the account is gone | On anything recoverable, such as a failed payment |
| `filters`, `user_id_field`, `account_id_field`, `unique_by_field` | Not every record is the action, or the right person is not credited | Without reading `references/record-configuration.md` first |
| `switch_on` | The pipeline needs an event listed under `switched_off` | — |

### 4. Attach each counted event to a published feature

1. Find the feature with `list_features`, or create and document it (the `blar-activation` skill's
   `references/configuring.md`).
2. Read it with `get_feature`. Call `replace_feature_event_types` with its current event ids plus
   the new one: the call replaces the whole list.
3. An event belongs to one feature. When another feature already owns it, ask the user which
   feature it really shows; do not move it on your own.
4. Call `publish_feature`: a published feature needs it for the new event to take effect, and a
   draft has to be finished and published.
5. Confirm in `list_event_types` that the event's `counts_for_milestones` is true.

Entry, exit and churn events need no feature. Only events a milestone counts do.

### 5. Report readiness

```markdown
| Event | Used for | Arrives | Level | Feature | Counts | Ready | To do |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Invoice created | Milestone "Issue your first invoice" | yes, 132 accounts | contact | Invoicing | yes | yes | — |
| Plan paid | Exit | yes | contact_company | — | not needed | yes | — |
| Quote sent | Milestone "Send a quote" | yes, 40 accounts | contact | Quotes | no | no | Publish the feature |
| Customers imported | Milestone "Import your customers" | no | — | — | no | no | Developers must send it |
```

Name the filters next to the event when it has any ("Quote sent, only `status` = `sent`").

Do not publish a milestone on an event whose feature is not published. A declared event that does
not arrive yet is fine to build on; mark it "declared, not sent yet" in the report.

## Recommend what the product should send

When a pipeline is being designed, or the user asks what to send, read
`references/event-contract.md` and give the user its recommendation template filled in: one row per
event, the fields each carries, and the role keys and segment values to send. Create the roles
first, so the keys you recommend exist.

## When an event is missing

The company's developers have to send it. Tell the user which events are missing and what each
unlocks, and advise:

- Send completed facts, not clicks: "Invoice issued", not "clicked New invoice".
- One event per occurrence, with a stable unique id, so a retry is not counted twice.
- Carry the user who did it and their account; account-level facts carry the account only.
- Carry when it happened, not when it was sent.
- Send the few that matter: the sign-up, the terminal facts, one per milestone.

Ask the user to raise it with their developers and their Blar contact. Call `send_feedback`
(`missing_capability`) when the connector could not do something it should.

## References

| Read | When |
| --- | --- |
| `references/event-contract.md` | Recommending which events and fields to send, or personalizing by role, country or segment |
| `references/record-configuration.md` | Counting only some records, counting one kind apart, choosing the user or account field, or counting a repeated record once |
| `references/examples.md` | Before the first `setup_update_event_type` or `replace_feature_event_types` call |
| `references/troubleshooting.md` | A call is refused, or a milestone is completed by nobody or by the wrong accounts |
