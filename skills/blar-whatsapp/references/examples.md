# WhatsApp examples

Ids and names are illustrative.

## Contents

- Happy path: reviewing the approved templates
- Happy path: a utility template for a set-up requirement
- Guarded variant: a bulk send to all customers
- Failure recovery: Meta recategorized a utility template
- Anti-pattern and correction: rewrites

## Happy path: reviewing the approved templates

The user asked: "Revisa nuestras plantillas de WhatsApp."

1. `setup_get_options`: 6 approved templates, none in review.
2. Classify and check each, then show the review report:

   ```markdown
   | Template | Category now | Should be | Verdict | Problem | Fix |
   | --- | --- | --- | --- | --- | --- |
   | acme_cs_next_step_v1 (41) | UTILITY | UTILITY | OK | — | — |
   | general_hola (12) | MARKETING | — | Retire | Body is a greeting plus {{ message }}: generic, no brand, no sender | Use acme_cs_next_step_v1 |
   | acme_welcome_v3 (30) | UTILITY | MARKETING | Fix | "¡Vamos a lograrlo!" and the sales expectation make it promotional; risk of recategorization | Keep only the first step, or accept MARKETING |
   | acme_setup_requirements (33) | UTILITY | UTILITY | Fix | Asks for the certificate password; shared-drive link | Secure form link on the company's domain |
   | invitation_webinar_mx (21) | MARKETING | MARKETING | Retire | Same body as invitation_webinar (20) on the same account | Keep one |
   | acme_promo_installments (25) | MARKETING | MARKETING | Approval needed | Offers installments to prospects | Not on WhatsApp without written approval |

   Not checked: buttons and headers (the connector does not show them).
   ```

3. Offer the rewrites; change nothing without a yes. Retiring a template is done in the dashboard.

## Happy path: a utility template for a set-up requirement

The user asked: "Necesito pedirles los datos de facturación electrónica."

1. The contact bought the product: the requirement is a utility notice. The certificate, its
   password and the tax ID must not travel over WhatsApp: the template sends them to the secure
   form in the product.
2. Show it and wait for a yes:

   ```json
   setup_create_whatsapp_template {"name": "acme_billing_setup_requirements_v1", "category": "UTILITY",
     "language": "es",
     "body_text": "Hola {{ contact.name }}, te escribe {{ responsible.first_name }}, de Acme, para activar la facturación electrónica de tu cuenta. Necesitamos tu certificado de firma y los datos de emisión. Súbelos en Configuración > Facturación, en la plataforma, y respóndeme por aquí cuando estén listos.",
     "variables": [{"expression": "contact.name", "example": "Ana"},
                   {"expression": "responsible.first_name", "example": "Marta", "fallback": "el equipo"}]}
   ```

## Guarded variant: a bulk send to all customers

The user asked: "Manda la invitación al webinar a todos los clientes."

1. Webinar invitation = marketing, bulk (more than 200 contacts). Ask: do they all have marketing
   opt-in in the CRM? Who approves bulk sends at the company?
2. Check the template: brand and sender in the first line, opt-out in the footer, real date, no
   urgency.
3. Propose the pilot: 10% of the audience (at most 500), wait 4 hours, continue only if the template
   keeps high quality and opt-outs or negative replies stay under 2%.
4. Blar has no one-shot campaign: a message on the board reaches each contact when they get to its
   place (`blar-messages`). A send to everyone at once goes from the company's campaign tool, under
   the same rules. Say so.

## Failure recovery: Meta recategorized a utility template

The user said: "Meta pasó acme_cs_followup a marketing."

1. `setup_get_options`: the template now reads `MARKETING`. Body: "Hola {{ contact.name }}, ¿cómo
   vas? {{ message }} Quedo atenta."
2. Cause: a generic greeting around a free variable. Meta read it as marketing.
3. Two options, never a third near copy: accept it as marketing (it then counts toward the
   per-user marketing limit and needs marketing opt-in), or write a new utility template anchored to
   the account, such as "Hola {{ contact.name }}, te escribo por el siguiente paso pendiente en tu
   cuenta de Acme. {{ message }} Si tienes dudas, responde aquí."

## Anti-pattern and correction: rewrites

| Case | Not allowed | Correct version |
| --- | --- | --- |
| Financing | "¡Implementa Acme hoy en 12 cuotas sin interés! Solo esta semana 🔥🔥" to prospects | Not on WhatsApp. Payment options are explained in the meeting or when asked |
| Financing | "Tu empresa está preaprobada para un crédito de hasta $10 millones. Activa aquí" | Only utility to customers with the product: "Recibimos tu pago de la cuota {{ cuota }}. Tu próximo vencimiento es el {{ fecha }}." |
| Follow-up | "Hola {{ contact.name }}, ¿pudiste ver mi mensaje anterior? Sigo atento" (touch 3) | "Hola {{ contact.name }}, te escribe {{ responsible.first_name }}, de Acme. Te dejo la guía de migración que vimos en la reunión del {{ fecha }}: está en el botón." |
| Mixed utility | "Tu reunión quedó agendada para el {{ fecha }}. Aprovecha 20% de descuento en el módulo de agenda" | Two templates: the confirmation (utility) and, with marketing opt-in, a separate offer |
| Sensitive data | "Para continuar, envíanos tu RUT y una foto de tu carnet" | "Para continuar, completa tus datos en el formulario seguro del botón." |
| Pressure | "Si no pagas hoy suspenderemos tu cuenta y tomaremos acciones legales" | "Tu factura {{ numero }} vence el {{ fecha }}. Si ya pagaste, ignora este mensaje. Si tienes dudas, responde aquí." |
| Variable misuse | "Te escribe {{ message }}, asesor que te ayudará" (the advisor's name sent in `{{ message }}`) | "Te escribe {{ responsible.first_name }}, de Acme" with a `fallback` |
| Bot | AI agent answering "te puedo hacer un 30% si cierras hoy" | "Eso lo ve un ejecutivo. ¿Te agendo 15 minutos?" |
