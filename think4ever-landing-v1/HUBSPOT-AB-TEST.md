# Run Version 1 vs Version 2 as an A/B test in HubSpot

This guide uses the `hubspot-template.html` file from each zip:

- `think4ever-landing-v1.zip` → Version 1 ("everything on one page")
- `think4ever-landing-v2.zip` → Version 2 ("menu in the top bar", with a pricing page)

Both pages are in English. Each one is a single file that works on desktop and on phones. Both have the LiveAgent chat button ("Chat with us - Landing EN") and the same in-page sign-up window as go.think4ever.com/latam built in.

## Before you start

- **Plan:** HubSpot A/B tests on pages need **Content Hub Professional or Enterprise**.
- **Permissions:** you need *Design tools* (to create templates) and *Marketing Access with Edit and Publish* (to run the test).
- **One variable vs whole page:** HubSpot recommends testing one change at a time. Here you are comparing two whole designs. That's fine; just know the result tells you which page wins, not which detail made the difference.
- **Language:** if your page belongs to a multi-language group, HubSpot runs one test per language. This test covers the English page only.

---

## Part 1: Upload the two templates (once)

1. In HubSpot, go to **Content > Design Manager**. If you don't see *Content*, click **More** first.
2. In the left panel (the finder), open the **File** menu and choose **New file**.
3. In "What would you like to build today?" choose **HTML + HubL**.
4. Under "What are you building?" choose **Template**, and set **Template type** to **page**.
5. Name it `think4ever-landing-v1` and click **Create**.
6. Delete the sample code HubSpot puts in the file. Open `hubspot-template.html` from the V1 zip, copy **everything**, and paste it in.
7. Click **Preview** (top right) > **Live preview with display options**. Check it on desktop and on a phone size.
8. Click **Publish changes**.
9. Repeat steps 2–8 with the V2 zip. Name it `think4ever-landing-v2`.

The templates appear in HubSpot as **"Think4ever landing V1 (EN)"** and **"Think4ever landing V2 (EN)"**.

> The template already includes everything HubSpot requires: the `templateType: page` header, `{{ standard_header_includes }}` and `{{ standard_footer_includes }}`. It also reads the page title and meta description from the page settings. Don't remove those lines.

---

## Part 2: Put Version 1 on your page (this becomes "Version A")

> **Heads up:** switching the template on your **current live page** changes what visitors see as soon as you publish. To keep the current page untouched until the test starts, do this on a new page instead: **Content > Landing Pages > Create > Landing page**, pick **Think4ever landing V1 (EN)** (look under **Other** if it isn't in your theme), and give it the URL you want.

10. Go to **Content > Landing Pages** (or **Content > Website Pages**, wherever your page lives) and click the page name.
11. In the editor, click **Settings** (top right) > **Template** (left menu) > **Use different template**.
12. Choose **Think4ever landing V1 (EN)** and click **Select template**.
13. Still in **Settings**, fill in the **Page title** and **Meta description**. The template shows them in the browser tab and in Google.
14. Click **Publish**. HubSpot only runs A/B tests on published pages.

---

## Part 3: Create the A/B test with Version 2 as "Version B"

15. Open the page again in the editor.
16. In the left sidebar, click the **Test** icon, then **A/B test**. You can also use **File > New > Run A/B test**.
17. Name the two variations, for example `V1 – one page` and `V2 – top menu`, then click **Create variation**.
18. Use the **variation menu** in the top left to switch to the **V2** variation.
19. In that variation, click **Settings > Template > Use different template**, choose **Think4ever landing V2 (EN)** and click **Select template**.
    *Coded templates without drag-and-drop areas can be swapped for each other, and both of these templates are that kind.*
20. Preview each variation. Each one has its own preview URL; the live URL is shared.
21. Click **Publish** > **Publish now**.

From now on, HubSpot shows each version to half of your visitors. A visitor keeps seeing the same version for the rest of their visit.

> If HubSpot doesn't let you change the template on the variation (step 19), stop there and let us know. Both versions can be combined into one template with a switch that you flip per variation.

---

## Part 4: Read the results and pick a winner

22. Go to **Content > Landing Pages** (or Website Pages), hover over the page and click **Performance**.
23. Open the **Test results** tab and choose a **Date range** and **Frequency**.
24. Give the test time before deciding. A rough guide (ours, not HubSpot's): at least two weeks and a few hundred visits per version.
25. Hover over the better version and click **Choose as winner**. That version becomes the only live page; the other goes back to draft.

---

## Make the results meaningful

- **Publish on go.think4ever.com.** The sign-up window only talks to the portal when the page is on think4ever.com or a subdomain, like /latam. HubSpot preview links (and any other domain) run it in preview mode: you can click through every step, but nothing is sent. Test the real sign-up once the page is published.
- **Count sign-ups in GTM / GA4, split by version.** Sign-ups now happen inside the page, so they don't show up as HubSpot form submissions in HubSpot's Test results. Instead, every event carries `flow_variant`: `landing-v1` or `landing-v2`. Compare `google_clicked` + `signup_submitted` (your `sign_up_start` trigger) and `auth_completed` between the two values. If `flow_variant` isn't already a GTM data layer variable passed to GA4, add it.
- **The portal can tell them apart too.** When the visit has no `utm_campaign`, sign-ups arrive with `utm_campaign=landing-v1` or `landing-v2`.
- **Check that GTM loads on the page.** On go.think4ever.com it comes from HubSpot's site header, as on /latam. Open the published page and confirm the `GTM-…` container is there.
- **Only one chat bubble.** Both pages load LiveAgent. If HubSpot's own chat (chatflows) is switched on for this page's URL, turn it off so visitors don't see two chat buttons.
- **Don't edit one version mid-test.** If you change something, change it in both, or restart the test.

## Sources

- HubSpot: [Run an A/B test on a page](https://knowledge.hubspot.com/website-pages/run-an-a-b-test-on-your-page)
- HubSpot: [Build a custom coded template](https://knowledge.hubspot.com/design-manager/build-a-custom-coded-template)
- HubSpot: [Swap and edit your blog or page template](https://knowledge.hubspot.com/design-manager/swap-and-edit-your-blog-email-or-page-template)
- HubSpot developers: [Templates overview](https://developers.hubspot.com/docs/cms/building-blocks/templates) (which templates can be swapped for which)
