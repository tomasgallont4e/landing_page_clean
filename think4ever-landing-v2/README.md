# Think4ever landing page, Version 2: menu in the top bar (English)

A short home screen (headline, idea box, video button) with a full menu: Solutions, Resources, Community, Pricing, and Security and privacy. Pricing and the info pages open inside the same page, so it's still one URL for the A/B test.

One file works on desktop and phones. Earlier there were separate desktop and phone mocks; this replaces both.

## Files

| File | What it's for |
|------|---------------|
| `index.html` | The page itself. Open it in a browser to preview. CSS, JavaScript and images are all inside the file. |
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

## Links still to confirm

Search the HTML for `data-todo` to find each one.

| What | Where | Current link | `data-todo` |
|------|-------|--------------|-------------|
| Sign-up | "Sign up", "Create my free account", "Start free", plan buttons | `https://think4ever.com/#start` (placeholder from the mocks) | `signup-url` |
| Sign in | Header, menu | `https://portal.think4ever.com/#/login` (from the mocks, please confirm) | `confirm-login` |
| Developer Network in English | Closing section, Community menu | `https://go.think4ever.com/es/developer-network-co` (Spanish/Colombia page) | `developer-network-english` |
| Idea box | "Tell us your idea in one sentence" | The text isn't sent anywhere | `idea-form` |
| Videos | Video window, play button | Each video tab has an empty `data-youtube=""`. Put the YouTube video ID there (the part after `v=` in the YouTube link) and the video plays inside the window, muted. While it's empty, play opens the matching tutorial page on think4ever.com. | none |

Already real: contact (`think4ever.com/contact-us/`), tutorials, production hardening and gap analysis docs. The logo goes to `think4ever.com` (the original mock pointed to `go.think4ever.com/latam`).

## Copy notes

- Production hardening and Gap analysis are still labeled "Coming soon", as in the mock. think4ever.com already has docs for both, so remove the label if they're live.
- The pricing figures (Think Free, New, Big, Blue; $0.05 and $0.06 per credit; packs) come from the think4ever.com/price mock. Re-check them before going live.
