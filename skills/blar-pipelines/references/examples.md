# Pipeline examples

Ids and names are illustrative. Each example shows the calls in order and what to check after each.

## Contents

- Happy path: a 14-day free trial
- Guarded variant: a teammate's drafts are pending
- Failure recovery: a refused pipeline
- Anti-pattern and correction: publishing everything
- From the company's own plan: an add-on whose events do not exist yet
- Both boards for a business customer

## Happy path: a 14-day free trial

The user asked: "Build a free trial pipeline that ends when they pay."

1. **Read.** `setup_list_pipelines` shows only the primary, with no `entry_events`: it starts on
   registration. `list_event_types` shows `Trial started` (id 41), `Plan paid` (id 42,
   `contact_company`) and `Invoice created` (id 43, feature "Invoicing", `counts_for_milestones`
   true). `setup_get_pending_changes`: nothing pending.
2. **Name the constraint.** A contact is in one pipeline at a time. As things are, the primary
   takes every contact at sign-up, so a trial pipeline would wait until activation ends. Offer:
   - **A. Trial first, activation from payment.** The primary starts on `Plan paid`; the trial
     starts on `Trial started` and ends on `Plan paid`.
   - **B. One pipeline.** Keep activation from sign-up and put the trial milestones on its board.
3. **Agree.** The user picks A, for every account, 14 days, one invoice as first value and five as
   core value. Confirm the consequence in words before calling: "From now on a new contact enters
   activation only when the account pays."
4. **Move the primary's start** (live at once):

   ```json
   setup_update_pipeline {"pipeline_definition_id": 1, "entry_event_type_ids": [42]}
   ```

5. **Create the trial** (live at once; it takes nobody in until its board is published):

   ```json
   setup_create_pipeline {
     "name": "Free trial",
     "entry_event_type_ids": [41],
     "exit_event_type_ids": [42],
     "rule_overrides": {
       "lost_after_days": 14,
       "stage_health_thresholds": {
         "hand_off": {"at_risk_days": 1, "off_track_days": 2},
         "set_up": {"at_risk_days": 2, "off_track_days": 4},
         "first_value": {"at_risk_days": 3, "off_track_days": 6},
         "core_value": {"at_risk_days": 4, "off_track_days": 8}
       }
     }
   }
   ```

   Check: `effective_rules.lost_after_days` is 14, `has_contact_milestones` is false.
6. **Build the board** with `blar-milestones` and `blar-messages`, passing the returned
   `pipeline_definition_id` (say 7) to every placing call:

   ```json
   setup_create_message {"name": "Trial welcome", "stage": "hand_off", "channel_type": "widget",
     "message_body": "Welcome to your 14-day trial. I'm here to help you issue your first invoice.",
     "pipeline_definition_id": 7}
   setup_create_milestone {"name": "Issue your first invoice", "description": "…",
     "conditions": [{"event_type_id": 43, "required_count": 1}]}
   setup_place_milestone {"milestone_id": 88, "stage": "first_value", "pipeline_definition_id": 7}
   setup_create_milestone {"name": "Issue five invoices", "description": "…",
     "conditions": [{"event_type_id": 43, "required_count": 5}]}
   setup_place_milestone {"milestone_id": 89, "stage": "core_value", "pipeline_definition_id": 7}
   ```

7. **Objectives.** `setup_generate_milestone_objective` for 88 and 89; poll `setup_get_milestone`
   until `objective.generation_state` is `completed`; read each `objective.text`.
8. **Review.** `setup_list_board {"pipeline_definition_id": 7}` and `setup_get_pending_changes`. The
   pipeline is new, so nobody is in its stages. Show the review report. The user says yes.
9. **Publish by name:**

   ```json
   setup_publish {"pipeline_definition_ids": [7]}
   ```

   The new milestones have no draft edits, so no `milestone_ids` are needed.
10. **Check.** `setup_list_pipelines`: pipeline 7 has `has_contact_milestones` true and
    `has_unpublished_changes` false. Show the result report.

## Guarded variant: a teammate's drafts are pending

Step 1 returns this from `setup_get_pending_changes`:

```json
{"boards": [{"pipeline_definition_id": 1, "pipeline_definition_name": "Activation",
             "level": "contact", "added": 2, "changed": 0, "removed": 1}],
 "milestones": [{"id": 52, "name": "Invite your team", "change": "changed",
                 "changed_fields": ["description"]}]}
```

None of it is yours. Do this:

1. Stop. Show the user the pending board changes (`setup_list_board` marks them with `draft_change`) and
   the milestone edit.
2. Ask whether to leave them, include them, or discard them. Do not decide.
3. If the user says leave them, build on another pipeline or add your own placements, and publish
   only what you name. A board publishes whole, so when your placements sit on the same board as
   the teammate's, say so: publishing that pipeline publishes theirs too. Wait for the user to
   settle it with the teammate.
4. Never call `setup_publish {"publish_all": true}` or `setup_discard_changes {"discard_all": true}`
   here.

## Failure recovery: a refused pipeline

```json
setup_create_pipeline {"name": "Free trial", "entry_event_type_ids": [40], "exit_event_type_ids": [42]}
```

Refused with: `entry_event_type_ids: The primary pipeline starts on sign-up. Give it its own start
event before another pipeline starts on a sign-up event.`

Event 40 is the sign-up (`is_registration` true), and the primary has no entry events, so it
already starts there. Nothing was created. Recover by choosing with the user:

- **Give the primary its own start** (`setup_update_pipeline` with `entry_event_type_ids`), as in the
  happy path. The trial can then start on the sign-up.
- **A different start for the trial:** an event that means the trial began (`Trial started`). The
  primary still takes every contact at sign-up, so the trial waits until activation ends: rarely
  what the user wants.
- **One pipeline.** If every account should get the trial milestones from sign-up, they belong on
  the primary's board.

Then retry with what was agreed. Do not retry the same call.

## Anti-pattern and correction: publishing everything

**Wrong:**

```json
setup_publish {"publish_all": true}
```

called to "make sure everything is live" after placing one milestone. It also publishes every other
pending board and milestone edit in the company, including drafts teammates were not done with.

**Right:**

```json
setup_publish {"pipeline_definition_ids": [7], "milestone_ids": [88]}
```

after showing the review report and getting a yes. Then read the response: whatever is still listed
is pending on purpose.

## From the company's own plan: an add-on whose events do not exist yet

The user shares a spreadsheet for an "Online booking" add-on and asks to build it. Columns:
"Handoff" (a welcome, green; "expectations call", yellow), "First contact" ("connect the
calendar", yellow; "book a session", green), "Follow-up" ("import 3 services", "first booking
taken online x20"), "Stand by" ("blocked", "on leave"). Green is Blar's, yellow is the team's. The
product sends no booking events yet, and the user cannot name the keys: another team will.
Message templates came in the user's words with `[Advisor]` in them.

1. **Read.** `setup_list_pipelines` (names in use; the primary takes everyone at sign-up),
   `list_event_types` (nothing for the add-on; `calendar:meeting_scheduled` exists, id 550,
   `counts_for_milestones` true), `list_features` (an "Online booking" feature, id 31, no events,
   held by no role), `setup_list_milestones` ("Book your onboarding meeting", id 101, counts 550),
   `setup_get_options`, `setup_get_pending_changes`.
2. **Map the plan and show it** before any call:

   | Their step | Kind | Stage | Note |
   | --- | --- | --- | --- |
   | Welcome | Fixed message | `hand_off` | `[Advisor]` cannot go in `message_body` |
   | Expectations call, connect the calendar | The team's tasks | — | Left out; Hand off |
   | Book a session | Tracked, event 550 | `set_up` | Reuse milestone 101 |
   | Import 3 services | Tracked, no event yet | `first_value` | |
   | 20 bookings taken online | Tracked, no event yet | `core_value` | |
   | Stand by | Pausing an account | — | Dashboard |

3. **Ask** in one message: what starts the pipeline (the purchase? which event?), how long an
   account has, which roles use the add-on, and whether the welcome may go without the advisor's
   name until a template with `{{ responsible.first_name }}` is approved. Say the add-on's
   contacts already in activation wait until it ends.
4. **After the answers**, create the pipeline with no entry events (`setup_create_pipeline
   {"name": "Online booking add-on", "entry_event_type_ids": []}`), the welcome
   (`setup_create_message`, an approved template, no placeholder), and the two tracked milestones
   with `conditions: []` and a description naming the fact each waits for. Place 101 in `set_up`
   and the others in their stages. Write the template with `setup_create_whatsapp_template` after
   the user approves its words.
5. **Stop before publishing.** Report what is missing: the start event, the two events and their
   feature (31, given to the add-on's roles), the template's approval. Published now, contacts
   would pass the empty stages and complete after booking the session, and never come back.

**Wrong:** declaring `booking.created` and `service.imported` because the plan needs keys. They
stay in the catalog; the other team sends `appointment_created`, and the milestones wait on
events that never arrive. **Right:** milestones without conditions, and the list of facts handed
to the developers to name.

## Both boards for a business customer

A clinic software sells to clinics with an owner and several practitioners. The user asks what the
activation pipeline should look like, and says the team cares about each clinic, not each user.

1. **Account board first**, agreed with the user as what makes a clinic activated:

   | Stage | Account milestone | Condition |
   | --- | --- | --- |
   | `set_up` | Schedule set up | Practitioner schedule created × 1 |
   | `first_value` | First booking | Booking created × 1 |
   | `core_value` | 20 bookings | Booking created × 20 |

   ```json
   setup_place_milestone {"milestone_id": 61, "stage": "set_up", "level": "contact_company"}
   setup_place_milestone {"milestone_id": 62, "stage": "first_value", "level": "contact_company"}
   setup_place_milestone {"milestone_id": 63, "stage": "core_value", "level": "contact_company"}
   ```

2. **Make them account-scoped**, so the receptionist's booking counts for the owner too:

   ```json
   setup_update_milestone {"milestone_id": 61, "account_scoped": true}
   ```

   and the same for 62 and 63.
3. **Contact board**: the welcome and the expectations form for everyone in `hand_off`; "Schedule
   set up" in `set_up` reaches only the owner, because only the owner's role holds the scheduling
   feature; "First booking" and "20 bookings" in their stages for everyone whose role books.
   Personal steps stay per contact: "Log in for the first time" is not account-scoped.
4. **Review** both boards (`setup_list_board` with each `level`) in the review report, then
   publish the pipeline: both boards go live together.

**Wrong:** only a contact board. Each person is guided, but the dashboard's account panel shows no
stage for any clinic, so the team cannot see which clinics are stuck.

