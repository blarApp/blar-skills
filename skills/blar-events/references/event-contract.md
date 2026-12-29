# What the product should send

Use this to tell the user, and their developers, exactly which events and fields to send so a
pipeline can start, count and be personalized. Recommend only what the pipeline needs.

## Contents

- The event the product posts
- What each field does in Blar
- How role, segment and plan reach an account
- Recommendation template
- Worked example

## The event the product posts

The product posts events to Blar's events API with the company's API key, in batches of 1 to 500.
The full reference is on Blar's API docs page; link the user to it rather than restating
authentication. Each event carries:

| Field | Required | What to send |
| --- | --- | --- |
| `event_key` | yes | The kind of event, as a stable name: `account_created`, `invoice_issued`. A new key is catalogued the first time it arrives, or ahead of time with `setup_declare_event_types` |
| `event_id` | yes | The product's unique id for this occurrence, so a retry is not counted twice |
| `occurred_at` | no | When it happened, not when it was sent |
| `user_id` | for a person's action | The product's id for the person who did it |
| `account_id`, `account_name` | yes for anything about an account | The product's id and name for the customer account |
| `contact` | on the sign-up, and whenever it changes | The person: `name`, `email`, `phone`, `country`, `timezone`, plus the reserved `role` and `platform` |
| `properties` | no | Anything else about the event |

## What each field does in Blar

| The product sends | Blar does | Set up with |
| --- | --- | --- |
| The sign-up `event_key` | Creates the contact and the account and starts following them | `setup_update_event_type` (`is_registration`) once the key has arrived |
| An `event_key` listed as a pipeline's entry | Starts that pipeline for the account's contacts | `setup_create_pipeline`, `setup_update_pipeline` |
| An `event_key` a milestone counts | Advances the milestone | `replace_feature_event_types`, then `setup_create_milestone` |
| `user_id` | Credits the event to that person's checklist | Nothing |
| The id of the user under another name | Credits the event to that person | `setup_update_event_type` (`user_id_field`) |
| A field in `properties` that tells kinds apart (`channel`, `status`) | Counts only the records with that value | `references/record-configuration.md` |
| `account_id` only, no `user_id` | Credits the account as a whole | `setup_update_event_type` (`link_level` = `contact_company`) |
| `contact.role` | Gives the contact that role, on any event | The value must be a role `key` from `setup_get_options` |
| `contact.country` | Decides which country-specific pipelines, placements and features apply | Nothing |
| `contact.phone` | Lets Blar write on WhatsApp | Nothing |
| `contact.timezone` | Times messages to the contact's business hours | Nothing |

## How role, segment and plan reach an account

| Dimension | How an account or contact gets it | Through the connector |
| --- | --- | --- |
| Role | `contact.role` on an event, or a form question with `captures_role` | Yes: create the role (`setup_create_role`), give it features (`setup_replace_role_features`), tell the developers the `key` to send |
| Segment | The product reports the segment's name, or one of its `reported_values`, on the company's segment field (`segment_field` in `setup_get_options`) | Partly: create the segment and set its `reported_values`. Which field is the segment field, and reading it from events, is set up in Blar's dashboard or by Blar's team |
| Country | `contact.country` | Yes |
| Plan | Assigned to the account in Blar's dashboard | No. Events do not set a plan |

When the user wants to personalize by something the product cannot send as a role, country or
segment, say so and call `send_feedback` (`missing_capability`).

## Recommendation template

Give the user this, filled in, once the pipeline is agreed. One row per event the pipeline needs.

```markdown
## What to send to Blar

| When this happens in your product | Send `event_key` | With | Blar uses it to |
| --- | --- | --- | --- |
| A user signs up | `account_created` | `user_id`, `account_id`, `account_name`, `contact` {`name`, `email`, `phone`, `country`, `role`} | Create the contact and start activation |
| … | … | … | … |

Values to send:
- `contact.role`: one of <role keys>, meaning <who each is>
- <segment field, if set>: one of <segment names or reported values>

Not possible from events today: <e.g. the account's plan>
```

Then say what each role and segment will get that the others will not.

## Worked example

The user asked: "Owners and their staff should get different onboarding. What do we send?"

1. `setup_get_options`: no roles yet; `segment_field` is blank. `list_event_types` is empty: the
   product does not send anything yet.
2. Agree the roles with the user, then create them and say what each holds:

   ```json
   setup_create_role {"key": "owner", "name": "Owner", "description": "Runs the business; cares about billing and the reports."}
   setup_create_role {"key": "staff", "name": "Staff", "description": "Does the daily work; cares about issuing invoices quickly."}
   ```

3. `list_features` (`status` = `published`): "Invoicing" (id 3), "Reports" (id 5), "Team" (id 8).
   Confirm the split with the user: this is live at once.

   ```json
   setup_replace_role_features {"role_id": 21, "feature_ids": [3, 5, 8]}
   setup_replace_role_features {"role_id": 22, "feature_ids": [3]}
   ```

4. Give the recommendation:

   ```markdown
   | When this happens in your product | Send `event_key` | With | Blar uses it to |
   | --- | --- | --- | --- |
   | A user is created | `user_created` | `user_id`, `account_id`, `account_name`, `contact` {`name`, `email`, `phone`, `country`, `role`} | Create the contact and start activation |
   | An invoice is issued | `invoice_issued` | `user_id`, `account_id` | Count "Issue your first invoice" |
   | A report is exported | `report_exported` | `user_id`, `account_id` | Count "Export your first report" |

   Values to send:
   - `contact.role`: `owner` or `staff`
   ```

5. Tell the user the result: an owner is guided to invoicing, reports and inviting the team; staff
   to invoicing only. A milestone on "Reports" never appears on a staff member's checklist.
6. Declare the three events so the pipeline can be built while the developers work, and mark the
   sign-up:

   ```json
   setup_declare_event_types {"event_types": [
     {"key": "user_created", "name": "User created"},
     {"key": "invoice_issued", "name": "Invoice issued"},
     {"key": "report_exported", "name": "Report exported"}]}
   setup_update_event_type {"event_type_id": 51, "is_registration": true}
   ```

7. Once the product is sending, check with `list_activation_accounts` that new sign-ups appear.
