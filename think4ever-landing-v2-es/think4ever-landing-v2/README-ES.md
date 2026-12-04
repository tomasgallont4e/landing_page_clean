# Spanish version (for the /latam A/B test)

| File | What it's for |
|------|---------------|
| `hubspot-template-es.html` | Paste into HubSpot Design Manager as a page template. Shows up as **Think4ever landing V2 (ES)**. |
| `index-es.html` | The same page, to open in a browser and preview. Sign-up runs in preview mode there. |

What's different from the English files:

- All page text is in Spanish, in the same "tú" voice as go.think4ever.com/latam. Wording that already exists on /latam is reused word for word, including the headline.
- `<html lang="es">`, so the sign-up window shows Spanish and sends `lang=es` to the portal.
- The chat button is "Chat with us - Landing ES" (`jjidx3eh`).
- `VARIANT` is `landing-v2-es`. Every event carries it as `flow_variant`. Sign-ups without their own campaign get it as `utm_campaign`.
- New event `landing_view`, sent once per page load with `flow_variant`, so GA4 can count visits per version.
- Pricing and plan texts follow think4ever.com/es/price, moved to "tú". The testimonial stays in English, as it does on that page. The phone plan tab "Free" stays as the plan name.
- The cost estimate shows Spanish texts; numbers keep the site format ($0.05, 2,000).

In HubSpot, set the page title and meta description in Spanish. Suggested:

- Title: `Think4Ever: diseña y construye tu app sin programar`
- Meta description: `Describe tu app con tus palabras. Think4Ever te pregunta lo que falta, la diseña contigo y le da a tu IA el plan para construirla. Gratis para empezar, sin tarjeta.`
