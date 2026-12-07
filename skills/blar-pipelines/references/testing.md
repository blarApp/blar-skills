# Trying a pipeline on a test account

Play a published pipeline through a test account before customers reach it: put the account on the
pipeline, act as the contact, move time forward, and read what Blar did at each step.

## Contents

- Before you start
- Tools
- Workflow
- Test report
- Worked example
- When a step does not do what you expected

## Before you start

- **Only test accounts.** The tools refuse any other contact. An account is marked as a test account
  in Blar's dashboard; if `setup_list_test_contacts` is empty, ask the user to mark one.
- **Real messages.** WhatsApp messages really go to the test contact's phone, and widget nudges
  show in the product when they are logged in as that contact. Tell the user before the first step.
- **Starting over erases.** `setup_start_test_journey` and `setup_reset_test_contact` delete the
  test account's progress. Get the user's yes once for the session.
- **Published board only.** The test plays what is published. To try a draft, publish it first
  (step 8 of `SKILL.md`), which reaches real accounts too.

## Tools

Every tool below returns the same view: `pipeline` (stage, status, health, `days_in_stage`),
`milestones` in board order with `status` and `progress`, `recent_events`, `in_app`, and `nudges`,
newest first, with `why`, `scheduled_for`, `sent_at`, `text`, `answer` and `can_answer`.

| To | Call |
| --- | --- |
| Pick the test contact | `setup_list_test_contacts` |
| Put it on a pipeline from the first stage | `setup_start_test_journey {"contact_id", "pipeline_definition_id"}` |
| Start it over on the pipeline it is on | `setup_reset_test_contact {"contact_id"}` |
| Act as the contact in the product | `setup_fire_test_events {"contact_id", "event_type_id", "count"}` (1–20) |
| Let time go by | `setup_advance_test_time {"contact_id", "hours", "stay_in_app"}` (1–720) |
| Press a button on an in-app nudge | `setup_answer_test_nudge {"contact_id", "nudge_id", "answer"}` |
| Read where it stands | `setup_get_test_contact {"contact_id"}` |

Blar reacts in the background, and an agent-written nudge takes up to a minute. When a step should
have had an effect that the returned view does not show yet, read it again with
`setup_get_test_contact` before concluding.

## Workflow

1. **Plan the script** with the user: the path a typical contact takes (which events, in what
   order, how many days apart) and one or two detours (a contact who goes quiet, one who says no).
2. **Start.** `setup_start_test_journey` with the pipeline. Check `pipeline.stage` is the first
   stage with milestones and that the welcome message appears in `nudges`.
3. **Walk the script**, one action at a time, reading the view after each:
   - after `setup_fire_test_events`: the milestone counting it moves to `achieved`, and when it
     was the last required one of its stage, `pipeline.stage` moves on;
   - after `setup_advance_test_time`: `days_in_stage` grows, `health` turns at risk or off track
     at the stage's thresholds, and follow-up nudges appear;
   - after `setup_answer_test_nudge`: `declined` lets an optional milestone stop holding its
     stage; `snoozed` brings the nudge back later.
4. **Record** each step in the test report as you go.
5. **Report** to the user what behaved as designed and what did not, with the fix for each
   (`SKILL.md`, "Changing a running pipeline").

## Test report

```markdown
## Test: <pipeline> on <test contact>

| # | Action | Stage after | Milestones that moved | Nudges Blar created | As designed? |
| --- | --- | --- | --- | --- | --- |
| 1 | Start | hand_off | — | Welcome (whatsapp, sent) | yes |
| 2 | Fire "Invoice created" × 1 | first_value | Issue your first invoice → achieved | — | yes |
| 3 | Advance 72 h | first_value | — | Follow-up 1 (widget, scheduled 09:00) | yes |

Found: <what did not behave as designed, or "nothing">
Fix: <the change for each finding>
```

## Worked example

The user asks to try a published "Free trial" pipeline (id 7) on the test contact Emilio (id 512).

1. `setup_list_test_contacts` shows Emilio on the primary. Tell the user: "This erases Emilio's
   test progress, and the trial's welcome will really reach his WhatsApp. Go ahead?" Yes.
2. `setup_start_test_journey {"contact_id": 512, "pipeline_definition_id": 7}`: stage `hand_off`,
   the welcome in `nudges` with `status` `sent`.
3. `setup_fire_test_events {"contact_id": 512, "event_type_id": 43, "count": 1}`: "Issue your first
   invoice" still `pending`. Read again with `setup_get_test_contact` ten seconds later: `achieved`,
   stage `core_value`.
4. `setup_advance_test_time {"contact_id": 512, "hours": 96}`: `health` `at_risk`; a nudge toward
   "Issue five invoices" with `why` "at risk", `scheduled_for` the next business morning.
5. `setup_fire_test_events {"contact_id": 512, "event_type_id": 43, "count": 4}`: `pipeline.status`
   `completed`.
6. Report: every step as designed; the at-risk nudge waits for business hours, as configured.

## When a step does not do what you expected

| Symptom | Cause | Do |
| --- | --- | --- |
| `No contact with id N belongs to one of this company's test accounts` | A real customer's contact, or a wrong id | Use an id from `setup_list_test_contacts` |
| Starting the pipeline is refused, nothing to do | Its published board holds nothing for this contact: unpublished, or no placement for their product, segment, country or role | Publish the board, or check the audience of its placements |
| A fired event moved no milestone, even after reading again | The contact holds no feature owning the event, or the milestone has no conditions | Check `counts_for_milestones` and the contact's role features (`blar-events`) |
| An event type is refused | Events Blar records itself (app visits) cannot be fired | Pick a product event from `list_event_types` |
| A nudge shows `scheduled_for` but no `sent_at` | It waits for the company's business hours in the contact's time zone | Advance time past it, or accept it as designed |
| `can_answer` is empty | A WhatsApp nudge, or a bubble the widget no longer offers | Answer WhatsApp from the test phone; read newer nudges |
| `Blar is working on this account right now` | The engine is evaluating the account | Call again in a few seconds |
| The stage skipped one in between | Nothing in that stage applies to this contact | By design; check that stage's placements if it should apply |
