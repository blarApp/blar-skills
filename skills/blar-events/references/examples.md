# Event examples

Ids and names are illustrative.

## Contents

- Happy path: make an event count for a milestone
- Guarded variant: classifying sign-up and churn
- Failure recovery: the event belongs to another feature
- Anti-pattern and correction: building on an event nobody owns

## Happy path: make an event count for a milestone

The pipeline needs "Issue your first invoice", counted on the product's `inv.new`.

1. `list_event_types` returns:

   ```json
   {"event_type_id": 43, "key": "inv.new", "name": "inv.new", "feature": null,
    "link_level": "contact", "is_registration": false, "marks_account_lost": false,
    "counts_for_milestones": false}
   ```

2. **Arrives?** `get_condition_completion {"events": [{"event_type_id": 43, "count": 1}]}` returns
   132 accounts with `met_at` set. It arrives.
3. **Name it**, after the user's yes:

   ```json
   setup_update_event_type {"event_type_id": 43, "name": "Invoice created"}
   ```

4. **Attach it.** `list_features` shows "Invoicing" (id 12, `published`). `get_feature
   {"feature_id": 12}` shows `event_types` with ids 44 and 45. Send the whole list:

   ```json
   replace_feature_event_types {"feature_id": 12, "event_type_ids": [44, 45, 43]}
   ```

   `list_event_types` now shows event 43 with `feature` "Invoicing", status `published`, and
   `counts_for_milestones` still **false**: the feature has not been published with it yet.
5. **Publish the feature:**

   ```json
   publish_feature {"feature_id": 12}
   ```

6. **Confirm.** `list_event_types`: event 43 has `counts_for_milestones` true. It is ready for
   `setup_create_milestone` (`blar-milestones`).

## Guarded variant: classifying sign-up and churn

The user says "`user.signup` is our sign-up and `subscription.cancel` is when they leave."
Both settings change what happens to real accounts, so confirm each with its consequence:

> I will mark **user.signup** as the sign-up event. From now on each one creates the contact and
> their account in Blar and starts activation for them. I will mark **subscription.cancel** as a
> churn event at account level. From now on each one closes every pipeline that account has open.
> Is a cancellation final, or can an account come back from it?

Only after a yes, and only if a cancellation is final:

```json
setup_update_event_type {"event_type_id": 40, "name": "User signed up", "is_registration": true}
setup_update_event_type {"event_type_id": 47, "name": "Subscription cancelled",
  "link_level": "contact_company", "marks_account_lost": true}
```

If a cancelled account can be recovered (a failed card, a pause), do not set `marks_account_lost`.
Use the event as a pipeline's exit instead, or leave it unmarked.

## Failure recovery: the event belongs to another feature

```json
replace_feature_event_types {"feature_id": 12, "event_type_ids": [44, 45, 43]}
```

Refused with: `event_type_ids: One or more EventTypes are already selected by another Feature.`
Nothing changed.

1. `list_event_types` shows event 43 with `feature` `{"id": 9, "name": "Quotes", …}`.
2. Do not detach it yourself. Tell the user: "Invoice created is counted as use of **Quotes**.
   Which feature does creating an invoice really show?"
3. If they say Invoicing: read feature 9 with `get_feature`, call `replace_feature_event_types` on
   feature 9 with its list minus 43, then on feature 12 with its list plus 43, then `publish_feature`
   for each published one.
4. If they say Quotes is right: the milestone already counts for contacts who hold Quotes. Leave
   it.

## Anti-pattern and correction: building on an event nobody owns

**Wrong:** `list_event_types` shows "Customers imported" with `counts_for_milestones` false. The
agent creates a milestone on it, places it as required in `set_up` and publishes. The milestone
applies to nobody, so it never appears on a checklist and nobody notices until the stage's numbers
look empty.

**Right:** stop at step 4 of the workflow. Attach the event to a feature first (create "Customer
import" with `create_feature`, give it documents, generate its context), publish the feature, then
confirm `counts_for_milestones` is true, and only then create the milestone.
