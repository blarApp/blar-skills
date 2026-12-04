---
name: blar-messages
description: Decides and writes what Blar says to customers during activation, through the Blar connector. Use when asked to "add a welcome message", "send a message when they sign up", "create a form", "ask what they expect", "ask their role", "rewrite this message", "change the question", "send it on WhatsApp", "why did Blar send this", "change what the nudge says", or in Spanish "crear un mensaje", "mensaje de bienvenida", "formulario de expectativas", "cambiar el mensaje". Covers fixed messages, forms, channels, audiences, rewriting live copy, and which messages Blar writes on its own.
---

# Blar messages

During activation Blar talks to each contact on WhatsApp and in the product's widget. Most of it
Blar's agent writes for that contact at that moment. A small part the company writes once and Blar
sends as is. Choose between them first, then write the second kind well.

## Choose the kind of message

| Kind | Written by | Goes out | Shape it with |
| --- | --- | --- | --- |
| Nudge toward a milestone | Blar's agent, per contact | When the contact arrives, completes a milestone, or stalls | The milestone's name, description and objective (`blar-milestones`); the feature's documents |
| Fixed message | The company, once | Once per contact, when they reach its place on the board | `setup_create_message`, `setup_update_milestone_copy` |
| Form | The company, once | In the widget, when they reach its place on the board | `setup_create_form`, `setup_update_milestone_copy` |
| Automation's WhatsApp | Blar's agent, from the team's brief | On a trigger: an account off track, days of silence | `create_automation` |
| Survey | The company | On the pages and events it names | `create_nps_campaign` |

| The user wants | Use |
| --- | --- |
| To tell contacts how to do something in the product | A nudge: improve the milestone and its documents. Never a fixed message |
| The same words for everyone: a welcome, a legal or billing notice, an invitation | A fixed message |
| To learn something from the contact | A form |
| To react when an account goes quiet or off track | An automation |

A fixed "Now create your first invoice!" is sent once to everyone, whatever they just did. The
nudge toward the same milestone is written knowing what the contact did, asked and has on screen.

## Safety rules

1. A new message or form is placed on the draft board. Nobody receives it until `setup_publish`,
   which needs the user's explicit yes on the exact words.
2. Show the words before creating or rewriting anything: use the copy report below.
3. Rewrites are drafts too. Publish with the milestone in `milestone_ids`.
4. Never remove a message or form from the board to move it: use `setup_update_placement`. One that no
   board holds any more is deleted with its words.
5. Count who is in the stage now (`list_activation_accounts` with `current_stages`): a published
   message or form can reach contacts already there, not only new ones. Say so in the copy report.
6. Promise nothing in a fixed message that the product or the team may not deliver.

**Copy report** (show before every create, rewrite and publish):

```markdown
<Message | Form>: <name> — <pipeline>, stage <stage>, position <n>
Channel: <widget | whatsapp (template: default | id)>
Audience: <everyone | …>      Required: <yes | no>

Current: <the published words, or "new">
New:     <the words as they will be sent>

Goes live on publish. <Who receives it and when; how many contacts are in the stage now.>
```

## Add a fixed message

1. **Write it.** One purpose. Two or three sentences, read on a phone. Say who is writing and why
   now. End with what to do next, or with nothing. Write in the contact's language.
2. **Choose the channel.**

   | `channel_type` | Reaches them | Needs |
   | --- | --- | --- |
   | `widget` | In the product, the next time they are in it | Nothing. The default |
   | `whatsapp` | Wherever they are | WhatsApp set up, and an approved template |

   A WhatsApp message goes through a template: the company's default one, which wraps
   `message_body`, or the one named by `whatsapp_template_id` with a value in `template_variables`
   for each of its custom variables. `setup_get_options` lists the approved templates with their ids
   and custom variables; new ones are created in the dashboard. Use
   WhatsApp to bring a contact back to the product, and keep it rare: Blar's nudges use the channel
   too.
3. **Choose the place.** Read `setup_list_board`. A welcome goes first in `hand_off`. A message that
   introduces a milestone goes just before it.
4. **Choose the audience** (`audience`; empty means everyone): `role_keys`, `countries` or
   `excluded_countries`, `segment_id`, `project_id`. For two languages or countries, create two
   messages: one with `countries`, one with the same list in `excluded_countries`. A contact
   whose country is unknown gets the second.
5. **Set `requires: ["responsible"]`** when the message speaks for the account's executive or names
   them. It waits until the account has one.
6. Show the copy report. After a yes, call `setup_create_message`. It appends to the stage;
   move it with `setup_update_placement` `position` when it should not be last.
7. Publish through "Review, then publish" in `blar-pipelines`.

A message holds its stage only until it is sent; one that cannot be delivered holds nobody.

## Add a form

1. **Design it.**
   - Ask only what changes what Blar does. Three questions at most.
   - Prefer choices: `radio` for one answer, `checkbox` for several, options in the customer's
     words. Add an "Other" option with a `text_prompt`.
   - Mark the goal question `captures_expectations`: Blar's agent reads that answer whenever it
     talks to the account.
   - Capture the role with one `radio` question marked `captures_role`; its option values are the
     role keys from `setup_get_options`. Create a missing role with `setup_create_role` first.
   - Set `account_scoped` when the answers are about the business, not the person: one teammate's
     answer settles it for the rest.
2. **Choose required or optional.** Default to `is_required=false`: a contact can skip an optional
   form. A required form cannot be skipped and holds its stage until answered. Each question also
   has its own `required` (true by default): set it false on the questions a contact may leave
   blank when sending the form.
3. **Choose the place and audience.** The expectations form goes in `hand_off`, before anything
   asks for work. A form with a `captures_role` question cannot be narrowed by `role_keys`.
4. Show the copy report with every question and option. After a yes, call `setup_create_form`.
5. Publish through "Review, then publish" in `blar-pipelines`.

## Rewrite a message or a question

1. `setup_get_milestone`: each condition carries its `copy` and the `event_type_id` to edit it by.
2. Show the copy report with current and new words. Wait for a yes.
3. `setup_update_milestone_copy` with the `milestone_id`, the `event_type_id` and only what changes:
   `message_body` or `channel_type` for a message; `prompt`, `input_type` or the whole list of
   `options` for a question. Moving a message to `widget` drops its WhatsApp template;
   `clear_whatsapp_template=true` puts a WhatsApp message back on the default template, which
   needs a `message_body`.
4. `setup_publish` with the milestone in `milestone_ids`. Until then contacts get the published
   words.
5. Confirm `setup_get_milestone` shows `has_unpublished_changes` false.

Answers already given are not rewritten. A question a pipeline is personalized by keeps the answers
it routes on; an edit that drops one is refused.

A question cannot be added to an existing form through the connector. Create a second form for it,
or hand off to the dashboard.

## Change what a nudge says

Nudges are not edited as text. To change them:

- Sharpen the milestone's name and description, publish, and regenerate its objective
  (`blar-milestones`).
- Correct or add the documents of the feature behind it, then regenerate the feature's context and
  republish it (the `blar-activation` skill's `references/configuring.md`).

To see how messages land, use `get_nudge_funnel` and `list_account_activity` (`blar-activation`).

## Timing

A fixed message goes out when the contact reaches its place on the board, within the company's
business hours in the contact's time zone. One that comes due outside them waits, unless
`sends_while_contact_active` is set (`setup_update_milestone`) and the contact is using the product.
Business hours, weekends and the time between Blar's own nudges are set in the dashboard. Tell the
user a message reaches each contact when they get to it, not at a chosen time.

## References

| Read | When |
| --- | --- |
| `references/examples.md` | Before the first message, form or rewrite |
| `references/troubleshooting.md` | A call is refused, or a message or form misbehaves after publishing |
