# accessiBe Widget (accessWidget): How Much It Costs, How to Install It on WordPress, and What It Won't Fix

The accessibe widget, officially called accessWidget, is accessiBe's AI accessibility layer that sits on your live site, scans what visitors actually see, and automatically fixes common WCAG problems. Pricing starts at **$59/month** (or $490/year) for sites up to 5,000 monthly visits, and every plan starts with a **7-day free trial**. First fixes land within up to 48 hours of installation; after that the tool re-scans your site every 24 hours.

That's the short version. The rest of this page covers the full plan lineup, the two WordPress install paths, what the widget customizes, and — more useful than any feature list — the things it explicitly does not do, because those determine whether it's the right buy for your site.

> **Quick pick:** Most small WordPress sites under 5,000 visits/month land on **Micro at $59/month**, which covers the automated adjustments, an accessibility statement, and monthly audit reports. You don't pay anything for the first 7 days, and you don't enter card details to install. 👉 [Check accessWidget's current plans and start the free trial](https://try.accessibe.com/nhnegj1mlx0q)

## Every accessWidget plan, side by side

accessiBe prices accessWidget by site traffic, not by feature count. Every tier runs the same runtime layer; what you're buying at higher tiers is more manual support and more legal-facing help. Here's the full lineup as listed on accessiBe's pricing:

| Plan | Sites up to | Billed monthly | Billed yearly | What it adds over the tier below | Start here |
| --- | --- | --- | --- | --- | --- |
| **Micro** | 5,000 visits/mo | $59 | $490 | Automated accessibility adjustments, accessibility statement, monthly audit report, help center with email and live chat | [Start with Micro](https://try.accessibe.com/nhnegj1mlx0q) |
| **Growth** | 30,000 visits/mo | $179 | $1,490 | Everything in Micro, plus the AI accessibility assistant, litigation support with a case manager, Google Analytics events, multi-account and team management | [Start with Growth](https://try.accessibe.com/nhnegj1mlx0q) |
| **Scale** | 100,000 visits/mo | $479 | $3,990 | Everything in Growth, plus one hour with an ADA attorney, yearly manual testing by experts, and custom fixes inside the widget | [Start with Scale](https://try.accessibe.com/nhnegj1mlx0q) |
| **Enterprise** | Custom | Custom quote | Custom quote | Everything in Scale, plus 5–10 attorney hours, on-demand expert testing, SSO, and a dedicated account manager | [Request a quote](https://try.accessibe.com/nhnegj1mlx0q) |

Annual billing saves roughly 31% at every tier: Micro drops from $708 to $490 (you keep $218), Growth from $2,148 to $1,490 ($658 back), and Scale from $5,748 to $3,990 ($1,758 back). Prices are in US dollars and accessiBe occasionally runs discounted annual promotions, so treat the checkout page as the final number.

Two pricing details that catch people off guard:

- **Traffic is measured with Similarweb data, averaged over six months.** A traffic spike doesn't instantly bump you a tier, but your average does define which plan you need.
- **Every subdomain needs its own plan.** A store on shop.yoursite.com plus a blog on blog.yoursite.com is two licenses, not one.

## What the widget actually does on your site

accessWidget works in three phases. On install, an AI engine scans your rendered pages (the Audit step), applies programmatic fixes where it can reliably detect a barrier (Remediate), and then keeps scanning every 24 hours as you publish new content (Monitor). Typical fixes include color contrast, marking decorative images, adding missing ARIA attributes, labeling unlabeled form fields, and enabling keyboard navigation patterns.

Visitors get their own controls through the on-screen interface: preset profiles for screen reader users, keyboard navigation, cognitive disability, seizure safety, low vision, and ADHD-friendly browsing, plus individual adjustments like font size, contrast, text spacing, and cursor behavior. These adjustments are session-based — a visitor changes how the site renders for themselves, and nobody else's session is affected.

On timing, accessiBe states the initial AI remediation takes **up to 48 hours** after install, and a similar window applies whenever you add or change content. Your accessibility statement, monthly audit reports, and a visual impact report (widget loads, most-used adjustments) are generated as part of the plan.

One wording note worth knowing before you read marketing copy: accessiBe's product page says remediation follows WCAG 2.2 Level AA, while its own FAQ says WCAG 2.1 AA for ADA compliance. The safest reading is the FAQ's: the tool remediates toward WCAG 2.1 AA and is updated as standards evolve.

## Installing the widget on WordPress

Installation takes a few minutes and starts the 7-day trial automatically — no card entry required to begin. Pick the path that matches your hosting:

**WordPress.com:**

1. Search for "accessibility" in the WordPress Plugins Marketplace and select **Web Accessibility by accessiBe**.
2. Select **Install and Activate**.
3. Create an accessiBe account (**Continue with Google** or **Continue with email**), or log in if you already have one.
4. Select the domain to install on, then select **Let's go**. The widget is live and your trial has started.
5. Choose a plan when the trial ends, then select **Customize Widget** to match your design.

**Self-hosted WordPress (WordPress.org):**

1. Download the .zip from the accessiBe plugin page on the WordPress.org plugin directory.
2. In your admin, go to **Plugins > Add New > Upload Plugin**, select the file, and click **Install Now**.
3. Click **Activate**, then sign up or log in inside the plugin.
4. Select your domain to start the 7-day trial.

Not on WordPress? The same flow works through dedicated apps for Shopify and Wix, or by pasting a personalized code snippet into any other CMS or site builder. 👉 [Install accessWidget and start your 7-day free trial](https://try.accessibe.com/nhnegj1mlx0q)

## Making it match your brand

After install, the customization panel covers two things. The **interface** (what opens when a visitor clicks the button): lead color (default is accessiBe blue), footer text, on-screen position, a link to your accessibility statement, and interface language (33 built-in languages, English by default). The **trigger button**: color, position, shape, size, offset, and icon — desktop defaults to a small round button on the right side with a 20px offset, while mobile defaults to a small square, vertically centered. Mobile settings are separate, so you can show or hide the button per device.

There's also a **Website help details** field where you add your contact info or support page link. When a visitor activates the Dyslexia or Cognitive profiles, they see a consistent help panel instead of a dead end. Changes publish instantly via **Publish Changes > Publish Now** and replace any existing customization.

## What accessWidget won't fix (and why it matters for compliance)

This is the part most reviews skip, and it's the part that should shape your decision. accessiBe's own documentation is straightforward about three limits:

1. **It doesn't touch your source code.** accessWidget applies corrections to the rendered page in the visitor's browser session; the underlying issues stay in your codebase. If you cancel, the widget stops running and your site may no longer be accessible by the same measure. For root-cause fixes, accessiBe sells a separate developer tool (accessFlow) where fixes happen in pull requests — priced on request.
2. **Some errors are out of scope entirely.** Per the official FAQ, accessWidget cannot create captions for videos and cannot remediate PDFs. Both need separate handling.
3. **It doesn't produce compliance documentation.** VPATs, Accessibility Conformance Reports, and manual audit deliverables require human experts and are sold separately through accessiBe's services arm. If you're bidding on contracts that require a VPAT, the widget alone doesn't get you one.

Also tier-dependent: litigation help. Paying customers facing a demand letter or lawsuit can get a **Litigation Support Package**, but what's included depends on your plan — a case manager comes with Growth and up, and actual attorney time starts at Scale. 👉 [See which plans include litigation support and the AI assistant](https://try.accessibe.com/nhnegj1mlx0q)

## Who this fits, and who should look elsewhere

accessWidget makes sense if you want a working accessibility toolbar for visitors, automated fixes for common barriers, and a documented good-faith effort toward WCAG — without hiring a developer. It's a reasonable starting point for brochure sites, small stores, and content sites, especially under 5,000 visits where Micro costs less than one hour of most consultants' time.

It's the wrong primary tool if your goal is a VPAT for procurement, verified PDF remediation, or fixes that survive a vendor cancellation. Those need source-code remediation or human audit services — accessiBe sells both separately, and other vendors specialize in them.

## Questions people actually ask

**Will it slow my site down?** accessiBe says the widget is lightweight and session-based, and claims market-leading load speed. That's a vendor claim rather than an independent benchmark, but the widget is a single script rather than a page rebuild, and adjustments happen per session.

**Does accessWidget guarantee legal compliance?** No. It remediates toward WCAG 2.1 AA per accessiBe's FAQ and accessiBe frames it as mitigating legal risk, not eliminating it. Anything it can't fix — video captions, PDFs, issues in your source code — remains your responsibility.

**What happens when the 7-day trial ends?** If you don't choose a plan, the widget stops working. There's no free-forever tier.

**Can it help if I get a demand letter?** Yes, depending on your plan: a Litigation Support Package with a case manager comes with Growth and above, and attorney time starts at Scale.

## The decision, in one pass

- **Under 5,000 visits/month, want the toolbar and automated fixes:** Micro, $59/month. Annual billing at $490 saves $218.
- **Above 5,000 visits, worried about demand letters, or want the AI assistant and team accounts:** Growth, $179/month or $1,490/year.
- **High-traffic site where a lawsuit would genuinely hurt:** Scale, $479/month — the attorney hour and yearly manual testing are the real difference.
- **Over 100,000 visits/month or multiple properties:** request an Enterprise quote.

Before you check out, confirm two things: your Similarweb-based traffic tier (counting each subdomain separately), and that you understand the fixes live in the widget layer, not your code. If both are fine, the 7-day trial is the cheapest possible way to find out whether the tool fits. 👉 [Start your 7-day free trial on accessiBe's pricing page](https://try.accessibe.com/nhnegj1mlx0q)
