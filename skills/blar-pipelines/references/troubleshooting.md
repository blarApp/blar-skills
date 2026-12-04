# Pipeline troubleshooting

## Contents

- Missing tools
- Refused calls
- A published pipeline that misbehaves
- When to stop and hand off

## Missing tools

The connector lists a connection only the tools it can call.

| What is listed | Cause | Do |
| --- | --- | --- |
| No `setup_` tool | The connected member is not an admin, or the company is not approved | Tell the user; an admin has to connect. Stop |
| Only `setup_list_…` and `setup_get_…` | The connection was approved without the activation setup permission | Ask the user to disconnect, reconnect and approve it. Stop |
| No `replace_feature_event_types` or other feature tools | The feature permissions were not approved | Same, for the feature permissions |

## Refused calls

A refusal means nothing was changed. Fix the cause and call again; never repeat the same call.

| The tool answers | Cause | Do |
| --- | --- | --- |
| `Activation setup access requires an active admin of an approved company.` | The connected member is not an admin, or the company is not approved | Tell the user; an admin has to connect. Stop |
| `This action needs the 'mcp:activation:write' permission…` | The connection was approved without the activation setup permission | Ask the user to disconnect, reconnect and approve it. Stop |
| `name: A pipeline with this name already exists.` | Names are unique per company | Read `setup_list_pipelines`; reuse that pipeline or pick another name |
| `…: Event type N is not one of this company's active event types.` | A wrong id, or an event Blar does not receive | Take ids from `list_event_types` (`blar-events`) |
| `exit_event_type_ids: An event cannot both start and end the same pipeline.` | The same event in both lists | Choose a different terminal fact for the exit |
| `entry_event_type_ids: The primary pipeline starts on sign-up…` | Another pipeline was given a sign-up event while the primary starts on registration | Give the primary entry events of its own, start the other on another fact, or put its milestones on the primary. See the failure-recovery example |
| `rule_overrides: The primary pipeline runs on the company rules; only lost_after_days can be set here.` | Other overrides on the primary | Send only `lost_after_days`; the rest is set in the dashboard |
| `rule_overrides: Unknown rule: X.` | A key other than `lost_after_days`, `max_followups_default`, `stage_health_thresholds` | Remove it |
| `rule_overrides: … at_risk_days must be less than off_track_days.` | A stage row out of order | Fix the row |
| `excluded_countries: Name the countries a pipeline is for, or the ones it is not for — not both.` | Both lists sent | Keep one |
| `countries: The primary pipeline is every account's activation…` | Countries on the primary | Narrow placements by `audience` instead (`blar-milestones`) |
| `Name the pipelines or milestones, or ask for everything explicitly.` | `setup_publish` or `setup_discard_changes` with nothing named | Name the ids. Use the `_all` flag only on the user's request |
| `No pipeline with id N exists for this company.` | A stale or wrong id | Read `setup_list_pipelines` again |

## A published pipeline that misbehaves

| Symptom | Check, in order | Fix |
| --- | --- | --- |
| Nobody enters the pipeline | In order: `has_contact_milestones` false → the contact board is empty or unpublished, or holds nothing for these contacts' product, segment, country or role. The contact is in another pipeline, the primary included, and waits in the queue. The exit event already happened on the account. The entry event does not arrive (`blar-events`). The contact was in this pipeline before. The contact's country is outside `countries` | Publish a contact board that applies to them; for a pipeline that should run before activation, give the primary its own entry events; choose an exit that cannot precede the entry; the rest is by design, explain it |
| Everyone sits at `hand_off` on the primary | `setup_list_board`: nothing published for contacts, or a required form nobody answers | Publish the board; make the form optional so contacts can skip it (`blar-messages`) |
| Accounts are marked lost too early | `effective_rules.lost_after_days` | `setup_update_pipeline` with a longer `lost_after_days` |
| Healthy accounts read as at risk | A stage's milestones take longer than its `at_risk_days` | Move or lighten the milestone, or raise the stage's thresholds |
| Accounts stall in one stage | `get_condition_completion` with `stage`; `get_nudge_funnel` by milestone | Lower a threshold or offer an alternative (`blar-milestones`). Making a milestone optional only lets contacts decline it; it still holds until they do |
| A new milestone never shows on an account | The account already left that stage; or the milestone's event has `counts_for_milestones` false | By design for stages left; otherwise `blar-events` |
| Contacts completed the pipeline right after the first stages | `setup_get_milestone` on the later stages' milestones: no conditions, or events no feature they hold owns | A stage with nothing that applies is passed through. Those contacts do not come back; fix the milestones before more enter |
| An automation never starts for this pipeline's accounts | It is not the primary | Automations run on the primary only; use a fixed message or the milestone's description instead |
| Pending features stayed pending after `publish_all` | `setup_publish` never publishes features | `publish_feature` for each |
| `setup_publish` returns boards still pending | They belong to pipelines you did not name | Leave them, unless the user asks for them |
| `setup_publish` is refused naming a milestone | Its `publish_blockers` in `setup_get_pending_changes` | Fix the blocker, publish again |

## When to stop and hand off

Stop and tell the user, rather than working around it, when:

- a permission is missing;
- the fix needs the dashboard or Blar's team (see Hand off in `SKILL.md`);
- an event the pipeline needs does not arrive: the company's developers have to send it;
- a refusal is not in the tables above and its message does not say what to change. Report the
  message verbatim and call `send_feedback` (`tool_error`).
