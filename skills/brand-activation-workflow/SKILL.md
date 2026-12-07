---
name: brand-activation-workflow
description: >
  Example/portfolio skill demonstrating a brand activation workflow for a fictional
  subscription cross-promotion marketplace (Loopline). Given raw notes from a sales demo call,
  generates three coordinated outputs (a tailored follow-up email, a brand-side setup checklist
  and an internal action checklist), branching on which affiliate platform the brand partner
  uses. When a brand is accepted on its affiliate platform, builds the brand's live marketplace
  profile, copying an earlier mock profile when one exists, and logs it to the client log sheet.
  Fictional company and fictional data throughout, built to demonstrate the workflow architecture
  rather than any real business's process.
---

# Brand Activation Workflow (Example Skill)

Turns raw demo notes into a complete post-demo activation package: a tailored follow-up email, a brand-side checklist, and an internal action checklist. Demonstrates a three-path branching structure (a fully integrated platform, a platform mid-integration, and an unsupported platform) that keeps the deal moving in all three cases. Once the brand is accepted, it also builds and logs the brand's live profile (Step 3a).

## Step 1 — Parse the demo notes

Notes may arrive in any format, structured or freeform. Extract:

- **Brand name**
- **Primary contact name and title**
- **Affiliate platform** (Primary Platform, Secondary Platform, other/unknown, or none)
- **Existing landing page?** (yes / no / unknown)
- **Offer or discount discussed** (e.g. 20% off, free trial, exclusive bundle)
- **Decision maker present on call?** (affects follow-up tone)
- **Open questions or objections from the call**
- **Additional stakeholders introduced** (names and titles)
- **Platform settings discussed?** (Allow Sales, Enable Offers, auto-accept vs. manual review)

If a field is missing, flag it at the end of the output rather than blocking on it upfront.

## Step 2 — Determine the activation path

Route on the affiliate platform field:

**Path A — Primary Platform (fully integrated)**
Full activation flow. Generate all three outputs with complete next steps.

**Path B — Secondary Platform (integration in progress)**
Same flow as Path A, substituting Secondary Platform references. Flag the in-progress status clearly in the email and position it as days or weeks away, so the deal keeps moving.

**Path C — Unsupported or unknown platform**
Still generate all three outputs. Acknowledge their current platform, note that network coverage is actively expanding, set a soft two-week timeline, and keep the deal warm. Standing house policy: resolve any pending integration cleanup on already-supported platforms before opening new ones. This affects sequencing, not whether the deal moves. Never present an unsupported platform as a hard blocker.

## Step 3 — Generate the three outputs

Read `references/activation_process.md` for full step detail, settings explanations, and tone guidelines before generating anything.

### Output 1 — Post-demo follow-up email

Tone: warm, human, peer-to-peer. Write as a helpful colleague summarizing next steps.

Structure:
1. Brief warm opener referencing the call specifically
2. Recap what was agreed (offer, tier, platform)
3. Confirm account credentials have been set up (or will be)
4. Clear primary next step for the brand, almost always: send a partnership request using the assigned Partner ID
5. Landing page guidance if relevant
6. Address any open questions or objections from the call directly
7. Plain-English explanation of the Allow Sales / Enable Offers settings
8. Offer a follow-up call once they're connected
9. Clean close, warm and not gushing

Personalize to the specific brand, contact name, offer, and platform. Avoid generic filler ("as per our conversation," "please don't hesitate to reach out").

### Output 2 — Brand-side activation checklist

Short, scannable, plain-language. Assume the reader isn't technical. One action per item, one outcome each.

Standard items:
- [ ] Log into the brand account using the credentials provided
- [ ] Review and customize the brand profile and perks page
- [ ] Send a partnership request through [platform] using Partner ID {{partner_id}}
- [ ] Confirm the landing page: existing page (~5 min setup) or custom subscriber-specific page (~25 min)
- [ ] Ensure the landing page includes: an evergreen offer, a headline customized for partner subscribers, a clear subscriber-exclusive discount or benefit
- [ ] Review perks page settings: confirm Allow Sales and Enable Offers are both enabled for maximum distribution
- [ ] Choose auto-accept vs. manual review for incoming partner requests
- [ ] Share the finished landing page URL once ready

Adjust based on what was already discussed or completed during the demo.

### Output 3 — Internal action checklist

Everything the seller's team needs to do to support activation. Be specific about who does what, where possible.

Standard items:
- [ ] Create the brand's account and send login credentials to [contact name and email]
- [ ] Build the brand profile and perks page in the live app (Step 3a: copy the mock profile if one exists)
- [ ] Research active public offers to anchor a reasonable discount range before setup
- [ ] Accept the partnership request once the brand sends it
- [ ] Verify the tracking link is live and not expired
- [ ] Confirm the subscriber flow: landing page → offer page → checkout → discount auto-applied
- [ ] Check platform settings: confirm Allow Sales is enabled, flag Enable Offers if not
- [ ] Flag any open questions from the call that need resolution before launch
- [ ] Schedule a follow-up call to review the account together and go live

Add or remove items based on what the demo notes show is already done.

## Step 3a — Live profile (client log)

Run this when the user asks for a brand's live profile, when a brand is accepted on its affiliate platform, or when the internal checklist calls for building the profile. Live and mock profiles use one shared format, kept in a separate profile-format document. Read it every time; it holds the field rules and says which defaults apply.

1. Look for the brand in the collateral log, tab **Mock Profiles** (profiles built earlier as sales collateral). If it is there, copy every field from that row, since mock profiles move into the live app as they are, and check prices and URLs for anything stale. If it is not there, build the profile fresh in the same format.
2. The only new content a live profile adds is the affiliate tracking link. Leave it as the placeholder [INSERT TRACKING LINK] until the rep pulls it from the brand's affiliate platform. Leave the app's Affiliate System field blank, and record the brand's actual network and commission separately. Flag any network other than the Primary Platform for the account lead.
3. Output the fields in the app's order, each labeled and ready to paste, then the flags the format document lists.
4. Log it to the client log sheet, tab **Profiles**, using the columns in that tab's header row, including Setup status and Missing info. If the brand is already in column A (case-insensitive), replace that row in place; otherwise add it on the first empty row. Never touch other rows, and never write to the collateral log. If the sheet can't be reached, say so in one line and carry on.
5. A brand that is ruled out (no recurring subscription, one-time purchases only, or regional-only delivery the team decides against) goes in the same sheet's **Not a fit** tab with the reason, instead of Profiles.
6. When the profile is built before any contact with the brand (for example right after its partnership request is accepted), skip the follow-up email and the brand-side checklist. Output the profile, the internal checklist and Missing info.

## Step 4 — Flag missing information

After the outputs, add a short "Missing info" section listing any fields from Step 1 that were absent and would affect the outputs. One line per gap, no explanation needed.

## Step 5 — Format

Present outputs in this order, with no commentary between them:
1. Post-demo follow-up email (copy-paste ready, [brackets] for remaining variables)
2. Brand-side activation checklist
3. Internal action checklist
4. Missing info (if any)

For a live profile built before any contact (Step 3a, item 6): the profile, the internal checklist, then Missing info.
