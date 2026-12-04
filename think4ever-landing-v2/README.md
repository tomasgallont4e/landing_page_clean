# Think4ever landing page, Version 2: menu in the top bar (English)

A short home screen (headline, idea box, video button) with a full menu: Solutions, Resources, Community, Pricing, and Security and privacy. Pricing and the info pages open inside the same page, so it's still one URL for the A/B test.

One file works on desktop and phones. Earlier there were separate desktop and phone mocks; this replaces both.

## Files

| File | What it's for |
|------|---------------|
| `index.html` | The page itself. Open it in a browser to preview (sign-up runs in preview mode there). CSS, JavaScript and images are all inside the file. |
| `hubspot-template.html` | The same page, ready to paste into HubSpot's Design Manager as a page template. It adds HubSpot's required lines and reads the page title and meta description from HubSpot. |
| `HUBSPOT-AB-TEST.md` | Step-by-step: upload both versions to HubSpot and run them as an A/B test. |

## Layout

- **Desktop:** blue top bar with dropdown menus. The Solutions items open the video window at the matching video.
- **Phone and tablet (under 1100 px):** white top bar with a menu button that opens a full-screen menu.
- **Pages inside the page:** `#pricing`, `#how-it-works`, `#your-ai`, `#faq` and `#security` switch views without leaving the URL. The browser Back button works.

## LiveAgent chat

Both files load LiveAgent's own script for the button **"Chat with us - Landing EN"** (button ID `1ob0lvi5`, account `think4everinc.ladesk.com`), just before `</body>`. LiveAgent draws the button. Its look and corner position are set in LiveAgent: **Configuration > Chat > Chat buttons > Chat with us - Landing EN**. If it doesn't show bottom right, change the position there; the page doesn't need to change.

For the Spanish version later, use the button **"Chat with us - Landing ES"** (button ID `jjidx3eh`). Only the ID in `LiveAgent.createButton('…', e)` changes.

If the chat button doesn't appear when you open the file from your computer, check the published page instead. LiveAgent's button settings can limit where it shows.

## Sign-up window (same as go.think4ever.com/latam)

Every sign-up button opens a sign-up window inside the page, so visitors never leave to register. That covers "Sign up", "Start free", "Create my free account", "Bring your code", the plan buttons and the menu button. It's `<dialog data-modal="signup">` near the end of the page.

- **Google:** a link to `https://portal.think4ever.com/?login=google` with the visit's UTMs. It's built when the window opens and again on click.
- **Email:** a required checkbox for the EULA (`portal.think4ever.com/legal.html`) and an optional one for product news. It sends `POST https://portal.think4ever.com/api/auth/register?lang=en` with `credentials: 'include'`.
- **Account already exists (409):** the page sends a sign-in code instead (`/auth/login-code`) and moves to the code screen in sign-in mode.
- **6-digit code:** checked with `/auth/verify-email-code`, or `/auth/login-code/verify` in sign-in mode. When it's right, the visitor goes to `https://portal.think4ever.com/`.
- **New code:** at most once every 30 seconds.
- **Two modes, decided per button:**
  - *Design* (`data-signup="design"`): the headline box, header and closing buttons. The idea the visitor typed in the headline box travels with the sign-up, exactly like /latam: `/auth/signup-intent`, then `intent_token`, or `prompt` + `mode=design` on the Google link.
  - *Analyze* (`data-signup="analyze"`): "Bring your code" and every button on the pricing page. The Google link gets `mode=analyze` and `/auth/register` gets `build_mode: 'analyze'`.
  - To change a button's mode, edit its `data-signup` attribute.
- **UTMs:** taken from the URL (or the ones saved for the session). If there's no campaign, `utm_campaign=landing-v2`, so sign-ups from each A/B version can be told apart in the portal too. `ref` and `inv` pass through as `ref_key` and `invite_token`, as on /latam.
- **Preview:** the page only talks to the portal when it's served from `think4ever.com` or a subdomain like `go.think4ever.com`. Opened from a file, GitHub or a HubSpot preview link, nothing is sent: the window walks through the steps and says it's a preview.
- **Texts:** English and Spanish in the `T` dictionary inside the script. The language comes from `<html lang>` or `?lang=es`.

### Events (GTM dataLayer)

Each event carries `flow_variant: "landing-v2"`, plus `from` (which button) and `build_mode`.

| Event | When |
|-------|------|
| `google_clicked` | Visitor clicks "Continue with Google" (counts toward the `sign_up_start` trigger) |
| `signup_submitted` | Visitor submits their email, `method: "email"` (counts toward the `sign_up_start` trigger) |
| `signup_modal_opened` | The window opens. This is not a sign-up start. The buttons don't send `signup_cta_click`. |
| `code_sent`, `code_resent` | Code screen shown or a new code requested |
| `auth_completed` | Code accepted, just before the redirect to the portal |
| `login_link_clicked` | "Sign in" clicked |

For these events to reach GTM, the GTM container has to load on the page. On go.think4ever.com it loads with HubSpot's site header, as it does on /latam.

## Links still to confirm

| What | Where | Current link | `data-todo` |
|------|-------|--------------|-------------|
| Developer Network in English | Closing section, Community menu | `https://go.think4ever.com/es/developer-network-co` (Spanish/Colombia page, the same one /latam uses) | `developer-network-english` |

Now resolved:
- **Sign-up:** opens the window.
- **Sign in:** `portal.think4ever.com/#/login`, the same as /latam.
- **Videos:** Design2Code `4Yxbu3gZNYY` and Code2Design `XtfgRmkqsYw`, the same as /latam. They play inside the video window.
- **Idea box:** its text now travels with the sign-up.

The logo goes to `think4ever.com`. The original mock pointed to `go.think4ever.com/latam`.

## Copy notes

- Production hardening and Gap analysis are still labeled "Coming soon", as in the mock. think4ever.com already has docs for both, so remove the label if they're live.
- The pricing figures (Think Free, New, Big, Blue; $0.05 and $0.06 per credit; packs) come from the think4ever.com/price mock. Re-check them before going live.
