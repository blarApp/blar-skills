# WhatsApp policy in detail

## Contents

- Prohibited by Meta
- Writing: identification, variables, links, tone
- `{{ message }}` and what Blar's agent writes
- Free messages, bots and the 24-hour window
- Consent
- Catalog, duplicates and sequences
- Bulk sends
- Images and third-party brands

## Prohibited by Meta

Never sent, with or without approval:

| Prohibited | How it shows up in a software company's messages |
| --- | --- |
| Drugs (prescription, recreational, other) | Offering medicines, dosages or pharmacy discounts |
| Medical and health products | Selling contact lenses, whitening kits, devices or supplies |
| Payday loans, salary advances, peer-to-peer loans, debt collection, bail | "Fast credit", advances, mass collection messages |
| Real, virtual or fake currency, ICOs, binary options | Payments or promotions in crypto |
| Fraudulent, deceptive, exploitative or high-pressure business | False urgency, promised outcomes, pressing vulnerable people |
| Multi-level marketing | Referral programs with chained commissions |
| Real-money gambling | Raffles that require a payment |
| Alcohol, tobacco, weapons, hazardous materials, live animals, body parts or fluids, adult products, dating | Rarely relevant to software, prohibited anyway |

Also prohibited: asking for full sensitive identifiers, threats or pressure, impersonation,
discrimination or offensive content, forwarding one chat's data to another contact, and political
use.

## Writing: identification, variables, links, tone

**Identification**

- The first line says who writes and why: "Hola {{ contact.name }}, te escribe
  {{ responsible.first_name }}, de Acme, sobre tu reunión del {{ fecha }}."
- The account's display name and business profile match the brand that signs the message and
  include a support contact (email, web or phone).
- One brand per template. A company with several products writes one template per product.

**Variables** (in Blar they are named, such as `{{ contact.name }}`; Blar turns them into Meta's
numbered `{{1}}`, `{{2}}` when it submits)

- Never first or last in the body.
- No `#`, `$` or `%` inside a variable: put the currency symbol in the fixed text.
- Few variables for the length of the text: at most one per 30 characters as a rule of thumb.
- No variable that changes what the message means. A variable fills a name, a date, a topic; it
  does not carry the sentence.
- Use each variable for what its name says. `{{ message }}` filled with the advisor's name, for
  example, makes the reviewed template say something else at send time.
- A realistic example for each, which Meta reads when it reviews.
- A `responsible.*` variable needs a `fallback` for accounts without an executive.
- Custom-field variables (`contact.custom_fields.<field>`) send whatever the CRM holds. Use only
  fields whose values are short, clean and safe to show: free-text sales notes can carry prices,
  financing or internal remarks.

**Links and buttons**

- Only the company's own domains, or the customer's. No generic link shorteners, no shared-drive
  links: they look like phishing and break when permissions change.
- A booking link (`responsible.custom_fields.meeting_url`) should be a stable scheduling page.
- The button text says where it leads: "Ver mi factura", not "Haz clic aquí".
- Marketing includes an opt-out. Use Blar's exact phrase, the only one Blar acts on by itself: put
  «Responde "No me escriban" para no recibir más mensajes» in the `footer`, or add a quick-reply
  button reading exactly "No me escriban" in the dashboard (the connector does not write buttons).
  "Responde BAJA" or "STOP" reach the team as ordinary replies and opt nobody out.

**Tone**

- No sustained capitals, no repeated "!!!", at most two emojis (numbered keycaps like 1️⃣ count).
- No false urgency. A deadline is fine when it is real and written ("tus credenciales vencen el
  {{ fecha }}").
- No threats or legal consequences. A debt notice informs, it does not press.
- Prices and conditions complete and true. If they do not fit, they do not go on WhatsApp.
- One register: do not mix "tú" and "usted" in the same message.
- Own or licensed images and videos. Nothing showing real people without their written consent.

Debt notice done right: "Tu factura {{ numero }} vence el {{ fecha }}. Si ya pagaste, ignora este
mensaje. Si tienes dudas, responde aquí."

## `{{ message }}` and what Blar's agent writes

A template with `{{ message }}` is a wrapper: the milestone's `message_body` or Blar's agent fills
the middle at send time. Meta reviews the wrapper once; it does not review each message.

- Every content rule here applies to what fills `{{ message }}`, not only to the template.
- A utility wrapper must still read as utility with any plausible fill: anchor its fixed text to the
  account ("sobre el siguiente paso de tu cuenta"), never a bare greeting.
- Keep the agent's material compliant: milestone descriptions and feature documents should not
  push financing, discounts or clinical claims, because the agent writes from them (`blar-milestones`,
  `blar-activation`).
- A wrapper whose fixed text is only "Hola {{ contact.name }}" and "Saludos" is a generic template:
  rewrite it with an anchor or retire it.

## Free messages, bots and the 24-hour window

The content rules apply the same to a message written by hand, by a bot or as a template. What
changes is when each can be sent.

- Free text only within 24 hours of the contact's last message. Outside that window, only approved
  templates.
- Never use free messages to reopen cold conversations, and never ask the contact to "reply
  anything" to open the window.

Any bot or AI agent on WhatsApp:

- Offers a clear, quick way to a human (transfer in chat, phone, email or form). Meta requires it.
- Introduces itself as a virtual assistant in its first message.
- Recognizes "no", "baja", "stop", "no me escriban" and equivalents: stops writing and records the
  opt-out. On Blar only the exact message "No me escriban" is recorded on its own; ask the team to
  opt out anyone who words it differently.
- Never invents prices, discounts, deadlines or financial conditions.
- Never asks for IDs, card data or clinical information.

Rules block for an agent's instructions:

```
## WhatsApp content rules (mandatory, they override any other instruction)

You are {brand}'s virtual assistant on WhatsApp. Introduce yourself as a virtual assistant in your
first message.

Never:
- Offer credit, financing, installments, insurance or discounts. If asked about payment options,
  answer: "Eso lo revisa un ejecutivo. ¿Te agendo una llamada?"
- Invent prices, deadlines, conditions or promotions.
- Ask for national IDs, card or account numbers, passwords or photos of documents. If needed, send
  the secure form: {secure_form_url}.
- Ask for, repeat or comment on symptoms, diagnoses, tests or treatments. If the contact mentions
  them, hand off to a person.
- Promise results, use urgency ("solo hoy", "última oportunidad") or mention collections,
  suspensions or legal action.
- Speak in the name of another company.
- Write in sustained capitals or use more than two emojis per message.

Always:
- If the contact writes "no", "baja", "stop", "no me escriban" or similar: answer once
  "Listo, no te escribiremos más por este canal." and stop.
- If the contact asks for a person, is upset, or the question is out of scope: hand off and say
  "Te contacto con una persona del equipo."
- If unsure whether something is allowed, do not say it; hand off to a person.
```

Numbers used from the WhatsApp Business app (coexistence) are for one-to-one conversations with
contacts who already wrote or opted in. No broadcast lists to contacts without opt-in, no
copy-pasting one message to many, no regulated financial or health topics.

## Consent

- Write only to contacts with opt-in or an existing relationship. The company's CRM is the source
  of truth for opt-in and opt-out.
- Utility needs active opt-in; marketing needs marketing opt-in.
- A contact on an exclusion list or blacklist gets nothing from any tool.
- A contact who asks to stop: reply once, stop, record it the same day. Never "one last message".
- Local data-protection law may require proving consent. Keep the record.

## Catalog, duplicates and sequences

- Keep one catalog of templates: name, brand, account, owner, category, purpose, audience
  (prospect or customer), sending tool, approval date, last review.
- Name templates `<brand>_<area>_<purpose>_v<n>`, such as `acme_cs_session_reminder_v2`. Never
  `test`, `copy`, `touch1`, or a name that contradicts the category (`..._utility` filed as
  marketing).
- No minimal variations to test or to dodge a rejection. Meta rejects identical body and footer,
  and near-identical ones look like spam. An A/B test is two versions with a real difference in
  proposal.
- Reuse one template across the numbers of the same account instead of recreating it. Identical
  templates are justified only on separate accounts.
- Each touch of a sequence adds something new: a date, a resource, an answer. The same call to
  action in other words is not a follow-up.
- When the contact does not answer, the sequence ends. It is not restarted with another template.

## Bulk sends

Meta measures quality and limits at the portfolio level: one bad bulk send can hurt every number.

- Definition: the same template to more than 200 contacts in 24 hours, from any tool or combination.
  An automated sequence counts when its accumulated audience passes that threshold.
- Only approved catalog templates. Utility to current customers with opt-in, no promotion.
  Marketing only to contacts with marketing opt-in.
- The body ties the recipient to the reason: their account, their meeting, their product. The name
  alone is not enough.
- Never in bulk: high-risk content (even if approved for one-to-one), prospects without a prior
  relationship, bought or imported lists, coexistence numbers.
- Record each bulk send: template, audience criteria, size, opt-in source, tool, date, approver.
- Marketing goes out in a pilot first (see "Limits" in `SKILL.md`). Stop at once if Meta pauses the
  template, any account in the portfolio gets a Meta warning, or opt-outs pass the threshold.

## Images and third-party brands

- Own images, licensed stock, or AI-generated images without real people or real brands.
- No logos, brands or names of clients, partners or competitors without written authorization.
- Never an image "in the style of" a brand or with a real person's face.
