# Message troubleshooting

## Refused calls

A refusal means nothing was changed.

| The tool answers | Cause | Do |
| --- | --- | --- |
| `message_body: This field may not be blank.` | No words, and the template needs them | Send `message_body` |
| `whatsapp_template_id: A WhatsApp template is only valid on the WhatsApp channel.` | A template with `channel_type` `widget` | Use `whatsapp`, or drop the template |
| `whatsapp_template_id: Template not found or not approved.` | A wrong id, or a template the provider has not approved | Take the id from `whatsapp_templates` in `setup_get_options`; a template not listed is not approved yet |
| `template_variables: Missing values for: x, y.` or `Missing values for template variable(s): …` | The template has custom variables without values | Ask the user what each should say and send them in `template_variables` |
| `A form needs at least one question.` | Empty `questions` | Add one |
| `options: Radio and checkbox questions require a non-empty options list.` | A choice question without options | Add options, or use `text_input` |
| `captures_role: A role-capturing question must be a radio question.` | `captures_role` on text or checkbox | Make it `radio` |
| `captures_role: A form may have at most one role-capturing question.` | Two role questions | Keep one |
| `captures_role: Radio option values must match active role keys; unknown: [...]` | An option `value` that is not a role key | Use the role key as `value`; keep the wording in `label` |
| `Milestone N asks or sends nothing through event type M.` | A wrong `event_type_id` in `setup_update_milestone_copy` | Take it from that milestone's conditions in `setup_get_milestone` |
| `options: A journey is personalized by this question's answers (…); keep them, as a single choice.` | The edit drops an answer a pipeline routes on, or changes the question type | Keep those options and `radio`; changing the routing is done in the dashboard |
| `No contact role 'x' exists for this company. Its roles: …` | An unknown key in `role_keys` | Use one of the keys listed |
| `role_ids: A form that captures the role is asked before the contact has one…` | `role_keys` on a form with a `captures_role` question | Leave that form for every role |
| `requires: Only a tracked or outbound message milestone can have requirements.` | `requires` on a form | Remove it |

## After publishing

| Symptom | Check | Fix |
| --- | --- | --- |
| Nobody received the message | `setup_list_board`: `draft_change` `added` → never published. `list_account_activity` on one account: did it reach that place on the board? Is it outside business hours? | Publish; otherwise it goes when they get there and the rules allow |
| A WhatsApp message fails for everyone | WhatsApp is not set up, or the template was rejected | Hand off: channels and templates are managed in the dashboard |
| The message waits forever on some accounts | It has `requires: ["responsible"]` and those accounts have no executive | Assign one in the dashboard, or drop the requirement with `setup_update_milestone` |
| Contacts get the old words | `setup_get_milestone`: `has_unpublished_changes` true | `setup_publish` with the milestone in `milestone_ids` |
| A contact got two welcomes, or none | Two messages whose audiences overlap or leave a gap | Pair `countries` on one with the same list in `excluded_countries` on the other |
| Accounts stall on a form | It is required and unanswered | `setup_update_placement` with `is_required=false` so contacts can skip it, or shorten it |
| An optional form still demands an answer | Its questions have `required` true | Make the question optional: `setup_update_milestone` with the form's whole `conditions` list and that question at `required_count` 0 (`blar-milestones`), then publish |
| Answers do not change what Blar says | No question is marked `captures_expectations` | Mark the goal question with `setup_update_milestone_copy` |
| The form is asked to every teammate | It is about the business but not `account_scoped` | `setup_update_milestone` with `account_scoped=true` |
| The message or form vanished after a board edit | Its last placement was removed, which deletes it | Recreate it. Next time move it with `setup_update_placement` |
| The nudge says something wrong | Not a fixed message: the milestone's objective or the feature's documents | "Change what a nudge says" in `SKILL.md` |

## When to stop and hand off

- WhatsApp setup, template approval, business hours and message spacing: Blar's dashboard.
- Personalizing a pipeline by a form's answer: Blar's dashboard.
- A refusal not listed above whose message does not say what to change: report it verbatim and
  call `send_feedback` (`tool_error`).
