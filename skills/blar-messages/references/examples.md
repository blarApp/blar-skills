# Message examples

Ids and names are illustrative.

## Contents

- Happy path: a welcome message
- Happy path: an expectations form that also captures the role
- Guarded variant: rewriting a live message for two countries
- Failure recovery: a role question with an unknown role
- Anti-pattern and correction: a how-to as a fixed message

## Happy path: a welcome message

The user asked: "Welcome people when they sign up."

1. `setup_list_board {"stage": "hand_off"}`: the stage holds only an expectations form at position 0,
   with no pending drafts. `list_activation_accounts {"current_stages": ["hand_off"]}`: 12 accounts
   are in the stage now.
2. Draft the words and show the copy report:

   ```markdown
   Message: Welcome — Activation, stage hand_off, position 0
   Channel: widget
   Audience: everyone      Required: yes

   Current: new
   New:     Hi! I'm Blar, Acme's assistant. I'll help you get your first invoice out this week.
            Tell me what you want to get done and I'll take you there.

   Goes live on publish. Contacts see it when they reach hand-off: every new one, and possibly
   the 12 who are in hand-off now.
   ```

3. After a yes:

   ```json
   setup_create_message {"name": "Welcome", "stage": "hand_off", "channel_type": "widget",
     "message_body": "Hi! I'm Blar, Acme's assistant. I'll help you get your first invoice out this week. Tell me what you want to get done and I'll take you there."}
   ```

   It is appended after the form. `setup_list_board` gives its `placement_id` (320). Put it first:

   ```json
   setup_update_placement {"placement_id": 320, "position": 0}
   ```

4. Publish with "Review, then publish" in `blar-pipelines`: `setup_publish {"pipeline_definition_ids": [1]}`.

## Happy path: an expectations form that also captures the role

1. `setup_list_board`: no form in `hand_off`. `setup_get_options`: the roles are `owner` and
   `staff`. An option value that is not a role key is refused.
2. Show the copy report with every question and option, then after a yes:

   ```json
   setup_create_form {
     "name": "What brings you to Acme",
     "stage": "hand_off",
     "is_required": false,
     "questions": [
       {"prompt": "What do you want to achieve first?", "input_type": "radio",
        "captures_expectations": true,
        "options": [
          {"value": "invoice", "label": "Send invoices faster"},
          {"value": "stock", "label": "Keep my stock under control"},
          {"value": "other", "label": "Something else", "text_prompt": "Tell us what"}]},
       {"prompt": "What is your role?", "input_type": "radio", "captures_role": true,
        "options": [
          {"value": "owner", "label": "I own the business"},
          {"value": "staff", "label": "I work here"}]}
     ]
   }
   ```

3. `setup_get_milestone` on the returned id shows two conditions, each with its `copy`.
4. Publish with "Review, then publish" in `blar-pipelines`.

## Guarded variant: rewriting a live message for two countries

The user asked: "The welcome should mention boletas in Chile." The welcome is live for everyone, so
this is two changes: narrow the existing one, add a Chilean one. Show both before drafting anything.

1. `setup_get_milestone {"milestone_id": 95}`: one condition, `event_type_id` 610, with the current
   `message_body`. `setup_list_board`: placement 320, audience everyone.
2. Show two copy reports: the existing message becoming "everyone except Chile" with unchanged
   words, and the new Chilean message with its words. Wait for a yes on both.
3. Draft:

   ```json
   setup_update_placement {"placement_id": 320, "excluded_countries": ["CL"]}
   setup_create_message {"name": "Welcome (Chile)", "stage": "hand_off", "channel_type": "widget",
     "message_body": "¡Hola! Soy Blar, el asistente de Acme. Te ayudo a emitir tu primera boleta esta semana.",
     "audience": {"countries": ["CL"]}}
   ```

4. `setup_list_board {"stage": "hand_off"}`: two welcomes, one with `excluded_countries` `["CL"]`, one
   with `countries` `["CL"]`. Every contact matches exactly one; a contact whose country is unknown
   gets the first.
5. Publish the board by name. No `milestone_ids` are needed: neither message's words were edited.

## Failure recovery: a role question with an unknown role

```json
setup_create_form {"name": "Your role", "stage": "hand_off", "questions": [
  {"prompt": "What is your role?", "input_type": "radio", "captures_role": true,
   "options": [{"value": "dueno", "label": "Dueño"}, {"value": "staff", "label": "Equipo"}]}]}
```

Refused with: `captures_role: Radio option values must match active role keys; unknown: ['dueno'].`
Nothing was created.

The option `value` has to be a role key; the `label` is free. Ask the user which role "Dueño" is
(here `owner`; `setup_get_options` lists the keys), then retry with `{"value": "owner", "label":
"Dueño"}`. If the company has no such role, create it with `setup_create_role` after the user's
yes, or drop `captures_role` and keep the question as plain information.

## Anti-pattern and correction: a how-to as a fixed message

**Wrong:** the user says contacts do not know how to import their customers, and the agent adds:

```json
setup_create_message {"name": "Import tip", "stage": "set_up", "channel_type": "whatsapp",
  "message_body": "To import your customers go to Settings > Import, download the template, fill it in and upload it."}
```

Everyone gets it once, including those who already imported, and nobody can ask it a question.

**Right:** make the nudge better, because the nudge is what answers the contact who is stuck:

1. `setup_get_milestone` on "Import your customers": read its description and `objective.text`.
2. Find the import document with `search_documentation`; correct it if the steps are wrong (the
   `blar-activation` skill's `references/configuring.md`).
3. Sharpen the milestone's description with `setup_update_milestone`, publish it, and call
   `setup_generate_milestone_objective` (`blar-milestones`).
4. Check with `get_nudge_funnel` after a week whether more contacts answer and complete it.
