---
name: blar-whatsapp
description: Reviews and writes WhatsApp templates and messages so they follow Meta's policies and keep the company's WhatsApp account healthy, through the Blar connector. Use when asked to "review our WhatsApp templates", "is this template utility or marketing", "can we send this on WhatsApp", "why did Meta reject this template", "Meta changed my template to marketing", "a template was paused", "our number was blocked", "write a follow-up sequence on WhatsApp", "send this to all our customers", or "what should our WhatsApp bot never say", or in Spanish "revisar las plantillas de WhatsApp", "¿esta plantilla es de utilidad o marketing?", "¿se puede mandar esto por WhatsApp?", "Meta rechazó la plantilla", "Meta la pasó a marketing", "nos bloquearon el número", "envío masivo por WhatsApp". Covers categories, prohibited and high-risk content, variables, links, opt-out, follow-up limits, bulk sends, quality pauses and blocks.
---

# WhatsApp on Blar

Blar sends WhatsApp through the company's own WhatsApp Business account. Every template and every
message, whether the company wrote it or Blar's agent did, counts toward that account's quality with
Meta. A bad template does not only get rejected: Meta can recategorize it, pause it, lower the
number's limits or block the account, and the block reaches every number in the same business
portfolio. Review before anything is submitted, and say no when the rules say no.

If the company has its own written WhatsApp policy, ask for it and apply it on top of this skill.
When this skill and Meta's current policy disagree, Meta's current policy wins.

## Workflow

1. **Identify the task:** review existing templates, write a new one, plan a follow-up sequence or
   a bulk send, set the rules for an AI agent, or respond to a rejection, recategorization, pause
   or block.
2. **Read what exists.** `setup_get_options` lists the approved templates (`whatsapp_templates`,
   with `category` and `body_text`) and those still in review (`whatsapp_templates_in_review`,
   with `rejected_reason`). Reuse an approved template before writing a new one.
3. **Classify each template by its purpose**, not by the category the team wants. When in doubt
   pick the more restrictive category and say why (see "Categories").
4. **Check the content** against "Never" and "High risk" below, then the writing rules in
   `references/policy.md`.
5. **Run the checklist** at the end of this file before calling a template ready.
6. **Show the review report**, and for a new template the exact body, category and an example per
   variable. Wait for an explicit yes before `setup_create_whatsapp_template` (the `blar-messages`
   skill covers the call itself). A submitted template cannot be taken back.
7. **When you cannot confirm something is allowed, do not present it as allowed.** Say what is
   unclear and who at the company should decide.

## Categories

| Category | Use when | Valid examples |
| --- | --- | --- |
| `UTILITY` | It answers something the contact did or asked, or is critical to a service they already have, with no promotional intent | Meeting confirmation, invoice issued, the next set-up step of what they bought, a support-hours change, a survey about a specific ticket |
| `MARKETING` | It aims to sell, renew, reactivate, introduce, upsell or build loyalty | Webinar invitation, a new module announced to customers who opted in, an offer to a prospect who opted in |
| `AUTHENTICATION` | One-time codes only | Login code, with a copy-code button and nothing else |

- Never mix utility and promotion in one template. Meta treats mixed content as marketing. Split it
  into a utility template and, only for contacts with marketing opt-in, a separate marketing one.
- A survey is utility only when it names the concrete interaction (the ticket, the meeting).
- "Your request is still pending, finish it here" written to push a purchase is marketing, even if
  the contact started the process.
- A welcome that celebrates, motivates or promises results ("we are thrilled to have you", "let's
  get the most out of it") reads as marketing. A welcome that states the first concrete step of
  what they bought ("to set up your account, confirm X") can be utility.
- A body that is a greeting plus `{{ message }}` and a sign-off is generic. Meta tends to file it as
  marketing and treats it as the typical utility abuse. Anchor utility templates to a concrete
  item: the account step, the ticket, the meeting, the invoice.
- If Meta recategorizes a utility template to marketing, rewrite it or accept it as marketing. Never
  submit a near copy to get around the decision: repeated attempts put the whole account at risk.

## Never

- Offer loans, financing, installments, insurance, discounts or paid promotions in marketing
  templates to prospects or to contacts who did not contract that product. Payment options are
  explained in a call or when the contact asks.
- Name medicines, prescriptions, diagnoses, test results, treatments or any clinical detail. A
  reminder may say date, place and professional, not a sensitive specialty.
- Ask for full national ID numbers, full card or bank account numbers, passwords, certificates or
  photos of documents. Send a link to a secure form instead. The last 4 card digits are fine.
- Sell regulated products (medicines, medical devices, alcohol, tobacco, weapons, adult content),
  or take payments or promotions in crypto.
- Use false urgency ("last chance", "today only") or promise results.
- Threaten legal action, suspension without formal notice, or public exposure.
- Write in the name or voice of another company.
- Send a template whose body is only a variable or a generic greeting.
- Create minimal variations of a template to test or to get around a rejection.
- Write to bought, scraped or imported lists, or to anyone without opt-in or a prior relationship.
- Send bulk campaigns from a number used in the WhatsApp Business app (coexistence). Campaigns go
  by template from the official account.
- Deploy a bot that denies or dodges the option to talk to a person.
- Forward one contact's data to another contact.
- Political or partisan messaging.

## High risk: blocked until the company approves in writing

Financial products (credit, installments, insurance, fintech), health and sensitive data, and
partners promoting their own products. When a request falls here, do not write the template as if
it were approved: say what is missing and who at the company signs off (usually legal plus the
owner of the WhatsApp account).

Allowed with that approval: a utility notice about a product already contracted (installment due,
payment received) with no new offer, and payment options inside a conversation the contact started
and asked about.

When the company's own features are financial or handle sensitive data (financing, credit,
payments, health records), Blar's nudges may talk about them. Teaching a customer how to use a
feature they have is fine; offering credit or financing to someone who has not contracted it is not.

## Limits

| Limit | Default |
| --- | --- |
| Follow-ups without a reply | At most 5 in 30 days per contact, counting every tool that writes on WhatsApp. Then stop |
| Marketing templates active per account | Keep it small (about 10). A new one retires or justifies another |
| Unused or low-quality templates | Archive after 60 days without sends, or after low quality twice |
| Bulk send | Same template to more than 200 contacts in 24 hours, from any combination of tools |
| Marketing bulk send | Pilot 10% of the audience (500 at most). Send the rest only if, after 4 hours, quality holds and opt-outs or negative replies stay under 2% of the pilot |
| Weekly marketing messages per contact | The company sets it. Ask; never invent a number |

These are safe defaults; the company's own policy overrides them. Blar's nudges also use
WhatsApp, so they count toward the same contact's total.

## Blocks and pauses

- **Template paused for quality** (Meta: 3 hours the first time, 6 the second, disabled the
  third): stop the campaign at the first pause and fix the template before resuming.
- **Number or account restricted or blocked:** tell the account owner at once with a screenshot of
  Meta's notice and the affected number. Stop sending from that account. Do not create another
  number or account to keep sending, do not appeal or change settings in Meta alone, and do not move
  the team to other numbers. Work the accounts by call or email meanwhile.
- **A contact asks to stop:** reply once, respectfully, stop writing, and record the opt-out in the
  company's CRM the same day. On Blar, a WhatsApp message that is exactly "No me escriban" (typed,
  or tapped on a quick-reply button) stops Blar's automated WhatsApp for every contact on that
  number. Any other wording ("baja", "stop", "no me escriban más tarde") does not: the team opts the
  contact out by hand.

## Checklist

- [ ] One purpose, and the category Meta would give it.
- [ ] No credit, installments, insurance, medicines, medical products or clinical data, or the
      company approved it in writing.
- [ ] Asks for no ID, card, account, password or document photo.
- [ ] The first line says who is writing, from which brand, and why.
- [ ] Variables in order, no `#`, `$` or `%` inside, not first or last, an example for each, and
      none that changes what the message means.
- [ ] Links go to the company's own domains; buttons say where they lead.
- [ ] Marketing carries an opt-out: «Responde "No me escriban" para no recibir más mensajes» in the
      footer, or a quick-reply button reading exactly "No me escriban".
- [ ] No false urgency, threats, sustained capitals, repeated "!!!" or more than two emojis.
- [ ] No other approved template with the same or almost the same body.

**Review report** (one row per template):

```markdown
| Template | Category now | Should be | Verdict | Problem | Fix |
| --- | --- | --- | --- | --- | --- |
| <name> (<id>) | <UTILITY/MARKETING> | <category> | <OK / Fix / Retire / Approval needed> | <rule broken> | <rewrite or action> |

Not checked: <what the connector does not show, such as buttons and headers>.
```

## References

| Read | When |
| --- | --- |
| `references/policy.md` | Writing a template, a sequence, a bulk send, or rules for an AI agent |
| `references/examples.md` | Before the first review or rewrite |
| `references/troubleshooting.md` | Meta rejected, recategorized, paused or blocked something |
