---
name: collateral-builder
description: >
  Example/portfolio skill for a fictional subscription marketplace (Loopline), where subscribers
  of one brand get perks from partner brands. Given a target brand (the brand the collateral is
  built for and sent to), or a list of them, optionally with contacts, it researches and outputs
  an eight-bullet profile: category, description, top competitor, two complementary hook brands
  (one unconstrained, one from Loopline's current roster), cheapest subscription and landing page.
  When contacts are given it writes a research-based opener per person. It logs every profile to
  the profiles sheet automatically and, on request, builds a mock profile for the demo site.
  Fictional company and fictional data throughout.
---

# Collateral Builder (Example Skill)

Turns a target brand name into a ready-to-use profile for sales collateral. The output is the bullet list (plus openers when contacts are given) with no written rationale. The research behind each pick still happens; it stays internal and decides which single answer lands in each bullet.

**Target brand** = the brand this collateral is built for and sent to. The first complementary pick (the "dream" match) is the best-fit brand anywhere, whether or not Loopline has ever talked to it. The second is limited to a brand Loopline can deliver as a partner today.

**Every hook brand** must be a real consumer subscription brand. Never a B2B tool, never a brand that competes with the target for the same audience, and never a brand the team is already pursuing as a target.

## Step 1 — Parse input

Accept any of:
- A single target brand name.
- A list of target brands (lines, commas or a table). Run every brand through the full pipeline in the order given and output one block per brand.
- A list of prospect contacts (name, title, company). Each contact's company is the target brand. Group contacts by company: one profile per brand, one opener per person (Step 7a). Over about 15 contacts, check in before running full research on all of them.

If the brand sells a membership that is distinct from its parent company, track both. The membership is usually the sharper unit for competitor and demographic research; the parent usually owns the landing pages.

## Step 2 — Identify the top competitor

Search for the target brand's direct rival: the closest one-to-one value proposition and subscription mechanic, not just the biggest name in the category. A subscription membership's real competitor is another subscription membership.

Pull one or two current, specific data points that make the angle concrete: a recent partnership, a subscriber count, a growth rate. A specific recent move is usable; "they're a big competitor" is not.

## Step 3 — Map what the target brand already has

Before choosing any complementary brand, search what the target brand's membership already bundles or partners with. Build a short list of categories already claimed.

This is a hard constraint on Step 5. The most obvious complementary brand in a category is often already partnered with the target, and recommending it shows the homework wasn't done.

## Step 4 — Get the target brand's real demographic profile

Search for the target brand's actual subscriber base: age distribution, household income, gender split, and behavior (price sensitivity, usage frequency, multi-service use). Prefer audience-data sources (audience-data platforms, market research, earnings calls, published surveys) over the brand's own marketing copy. Marketing copy says who a brand wants; audience data says who actually subscribes.

## Step 5 — Generate and stress-test two complementary brands

**5a. Dream complementary (unconstrained):**
1. Generate a candidate on behavioral and occasion fit (non-competing, adjacent need, same audience), filtered against Step 3's list.
2. Pull that candidate's own subscriber demographics, using the same method as Step 4.
3. Compare the two profiles on age, income and gender. If they diverge meaningfully, replace the candidate with the brand that matches the overlap, even if it is a smaller name.
4. Commit to one pick. Don't hedge between two in the output.

**5b. Roster complementary (constrained):**
1. Generate a candidate from Loopline's current active roster only, using the same behavioral and occasion-fit test, filtered against Step 3's list.
2. Small roster brands rarely publish demographic data, so occasion and category fit carry this pick. Favor the tightest, least inferential fit.
3. Confirm the brand is on the current roster: read won deals in Apollo (read-only) and check that the brand is marked OK to cite. Don't rely on memory of past runs; the roster changes. Never pick a same-category competitor of the target.
4. Commit to one pick.

## Step 6 — Find the landing page

Open two or three candidate pages in the browser: the membership's own page, the parent brand's homepage, and any dedicated signup page. Compare them on hero imagery, the clearest single value proposition, and how cleanly the layout lifts into a collateral mockup. Use the strongest page's URL. If the browser isn't available, pick the most likely page from search results and flag it as not visually checked (Step 10).

## Step 7 — Find the cheapest subscription

Check the brand's current pricing across every tier. A brand sometimes sells a lighter companion product that is separate from the main subscription and cheaper. Report the cheapest publicly available recurring price, name the plan or product, and say if it is a separate companion product.

Pricing-aggregator sites are often stale. Confirm against a primary source (the brand's own site, an app store listing, or current press) before reporting a number.

If the brand has no recurring subscription at all, report "no subscription product" and flag it. This also signals that the brand may not fit a subscriber-to-subscriber marketplace.

## Step 7a — Write the personalized opener (only when contacts are given)

For each contact, write one or two sentences the rep pastes as the opening of the sequence's first email. The rest of that email, including the graphic and the call to action, comes from the sequence template.

**Research** (free sources only), in this order:
1. The person: recent LinkedIn posts, a new role, talks, podcasts, interviews, press quotes.
2. Their company, filtered to what this person's role owns: launches, new tiers, partnerships (reuse Step 3), hiring on their team, new markets, retention moves, seasonal moments.

Use the most recent genuine angle: prefer the last 90 days, never older than about six months. Never a funding round. A person-level angle beats a company-level one.

**Writing rules:**
- Written to the reader, about them or their company. Casual and peer-to-peer.
- Connect the angle to Loopline in one logical step (new subscribers without paid media, retention without discounts, always-on partner distribution). Check that the connection holds.
- Match the contact's persona so the tie-back speaks to the number they report.
- One or two sentences. No questions, no exclamation marks, no line pointing to the graphic.
- Claim only what the research showed. Use only approved numbers. Don't name Loopline's clients.
- Contacts at the same company get different angles where research allows.
- Write an opener for every contact given. With no person-level signal, use the best company-level angle and flag it. With no current angle at all, write the strongest honest line and flag it.

Openers stay in chat. They are never logged to the profiles sheet, the signal log or the CRM.

## Step 8 — Assign category

Pick exactly one value from the marketplace's category dropdown, spelled exactly as the app shows it: Dating, eLearning, Fitness & Wellness, Food & Drink, Gaming, Kids, News, Books, Media, Other, Retail Subscriptions, Social, Streaming Music, Streaming Video, Travel & Rides. Never coin a new label. If a brand doesn't fit, use Other. If unsure between two, pick the one that matches the brand's primary subscription product.

## Step 9 — Output

For each target brand, in this exact order, bullets only:
- Target brand: [name, or product/parent if the membership is distinct]
- Target brand category: [one value from Step 8]
- Target brand top competitor: [competitor]
- Target brand complementary match (dream): [unconstrained pick]
- Target brand complementary match (roster): [current Loopline roster brand]
- Target brand description: [one sentence]
- Target brand cheapest subscription: [price + plan or product; note a companion product; or "no subscription product"]
- Target brand landing page: [URL]

If contacts were given, add one line per person under the bullets:
- Opener — [First Last], [Title]: [one or two sentences]

For a batch, repeat the block per brand under a bold brand-name header, in the order given.

## Step 9a — Log the profile (automatic, every run)

After the output, write each brand's profile to the profiles sheet, tab **Research**, with no confirmation step.

- Columns A–I: Brand, Category, Top competitor, Dream complementary, Roster complementary, Cheapest subscription, Description, Landing page, Flags.
- Brand already in column A (case-insensitive) → replace that row in place. Otherwise write it on the first empty row. Never touch other rows.
- A batch goes in one update, after all the profiles are output.
- Never log openers, contact names or notes.
- If the sheet can't be reached, say so in one line after the output and carry on.
- This sheet holds collateral only. Never write to the client log (activated brands) or the signal log.

## Step 9b — Mock profile for the demo site (only on request)

When the rep asks for a mock profile (the version they screenshot for collateral), build it from Steps 2–8's research in the shared profile format.

- Output the fields in the app's order, each labeled and ready to paste into the demo site, then up to two suggested featured partners (Step 5b's roster pick first), each marked "suggested, verify manually".
- The tracking link is always the placeholder [INSERT TRACKING LINK] on a mock profile. Leave the affiliate system field blank.
- Log it to the profiles sheet's **Mock Profiles** tab, one row per brand: replace the brand's row if it exists, otherwise add it on the first empty row. Mock profiles stay in this tab and never enter the client log, so a mock profile is never tracked as a client.

## Step 10 — Flag gaps

If a research step comes up empty or low-confidence, flag it tersely in parentheses on the affected bullet, for example "(unverified, browser unavailable)". Cases: no reliable demographic data, landing page not visually checked, conflicting pricing with no primary source, no subscription product, an opener built on company-level news, or no current angle for an opener.

The category bullet never carries a confidence flag; it is always one exact value from the list.
