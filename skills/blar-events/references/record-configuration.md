# Which records count, and whose they are

Use this when an event is right but not every record of it is the action, or when the person
credited is wrong or missing. Everything here is live at once and applies to events from then on:
show the user the change and wait for a yes. Ids, names and fields are illustrative.

## Contents

- Choose the setting
- Filter an event, or declare a view
- Write a filter
- The user's and the account's field
- Count a repeated record once
- Switch an event on
- Check it worked
- Worked examples

## Choose the setting

| The user says | Set | With |
| --- | --- | --- |
| "Only count it when `status` is `sent`" | `filters` on the event | `setup_update_event_type` |
| "Count online bookings apart from the rest" | A filtered view | `setup_declare_event_types` (`view_of_event_type_id`, `filters`) |
| "The person is in `created_by`" | `user_id_field` | `setup_update_event_type` |
| "The customer is in `workspace_id`" | `account_id_field` | `setup_update_event_type` |
| "Nobody in particular did it" | `link_level` = `contact_company` | `setup_update_event_type` |
| "Editing it five times is still one" | `unique_by_field` | `setup_update_event_type` |
| "We send it but it is not in the list" | `switch_on` | `list_event_types` (`switched_off`), then `setup_update_event_type` |

Two kinds of event behave differently. A **posted** event is one the product's developers send to
Blar's events API. A **table** event is read from the product's own records, and its key usually
names a table and an action. Views exist only for posted events; `unique_by_field` exists only for
table events. When you do not know which it is, make the call: the refusal says so and changes
nothing.

## Filter an event, or declare a view

A filter on the event **loses** every record it rejects. They are not stored, no milestone, pipeline
or view sees them, and removing the filter later does not bring them back.

- Filter the event when the rejected records mean nothing to anyone: a draft, an unfinished row.
- Declare a view when someone could count the rest: online bookings next to all bookings. The event
  stays whole and the view is a second event, with its own id, name and feature.
- For a table event, which has no views, tell the user what the filter will drop and check that no
  milestone counts those records today (`setup_list_milestones`).

## Write a filter

- `filters` is a list of `{"field", "values"}`. Any of the `values` passes; every filter must pass.
- `field` is a top-level field of the record, not a path inside one.
- Values match in their exact JSON type: `1` does not match `"1"` or `true`.
- A record without the field does not pass.
- The call **replaces the whole list**. To add one, send the current ones from `list_event_types`
  plus the new one. `[]` removes them all.
- Records stored before the filter still count. Tell the user when that matters: accounts may
  complete the milestone on old records as soon as a feature owns the event.

Ask the user for the exact field and value. When they do not know, propose the field and let the
call check it: a field or type of value the event's records of the last week never carry is
refused, and the refusal names the fields or shows the value they do carry. It does **not** check
that the value itself is one the product uses, and it checks nothing when the event has no recent
records or already had filters. In those cases say the filter is unverified and check it later.

## The user's and the account's field

- A `contact` event needs to know who did it. Without a posted `user_id` or a `user_id_field`, it
  credits nobody.
- Use the field with the **user's own id**, the same id the sign-up event carries. An id from
  another list (an employee record, a sales rep, the customer it was made for) looks the same and
  credits the wrong person or nobody. Confirm it with the user.
- Send the plain field name. Blar writes the id the way the sign-up event does, including when the
  product numbers its users per account.
- `""` goes back to what Blar reads for every event of that source, which may still name someone.
  To credit nobody, set `link_level` to `contact_company`.
- `account_id_field` is only for a record whose account is not recognized already.
- When no field holds the user, the event is an account fact: set `contact_company`, or ask the
  developers to send the user.
- A view takes both from the event it filters; set them there.

## Count a repeated record once

A table event can arrive every time a row is edited. `unique_by_field` with the row's id counts the
row once however often it changes. Two events of the same table cannot share the field, because the
second to arrive for a row would be lost; the call refuses it and names the other event.

A posted event is already unique by its `event_id`. When one action counts twice, the developers
are sending two ids for it.

## Switch an event on

`list_event_types` with `switched_off` true lists the ids and keys of events that are received and
not stored. `switch_on` starts storing one, from then on; nothing earlier is recovered. Set its
name, level and filters in the same call, then attach it to a feature like any other.

## Check it worked

1. `list_event_types` shows the setting.
2. After the product has sent some, `get_condition_completion` with the event at `count` 1 shows
   accounts. A filtered event that stops at zero has a filter nothing passes.
3. For `contact` events, `list_account_activity` on one of those accounts shows the person expected.

## Worked examples

### Only finished work counts

"Finishing a job is when the job row has `done` = 1. It gets edited a lot."

`list_event_types` shows `jobs.update` (id 61), `contact`, no filters. The user confirms that nobody
in the row is the person who finished it, so it is an account fact. Show the change, get a yes:

```json
setup_update_event_type {"event_type_id": 61, "name": "Job finished", "link_level": "contact_company",
  "filters": [{"field": "done", "values": [1]}], "unique_by_field": "id"}
```

Say what it means: "From now on only finished jobs count, once per job, for the whole account.
Unfinished jobs are no longer stored."

### One kind counted apart

"We want a milestone for bookings made online, and another for any booking."

`booking.created` (id 70) is posted. Filtering it would break the second milestone, so declare a
view. Its key starts with the event's key and a colon:

```json
setup_declare_event_types {"event_types": [{"key": "booking.created:online",
  "name": "Online booking", "view_of_event_type_id": 70,
  "filters": [{"field": "channel", "values": ["web", "app"]}]}]}
```

Attach the view to its feature and publish it, as with any event.

### Wrong field, corrected

**Wrong:** the record has `assigned_to`, so the agent sets it as `user_id_field`. It holds the
employee's id, not the user's. The call succeeds, because the field exists, and nobody completes
the milestone.

**Right:** ask "Which field holds the id of the user who did it, the same id you send on sign-up?"
The user answers `created_by`:

```json
setup_update_event_type {"event_type_id": 63, "user_id_field": "created_by"}
```

Then check one account with `list_account_activity`.
