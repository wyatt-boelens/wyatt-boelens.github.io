# wyatt-boelens.github.io

Wyatt Boelens's public GTM-systems portfolio, hosted on GitHub Pages at https://wyatt-boelens.github.io/. **This repository is public.** Nothing confidential goes in it.

## What this is

A set of case studies that show GTM-systems design and AI-agent work to RevOps and GTM-systems hiring managers. Each case study is one standalone HTML file. `index.html` is the homepage and links to every page. Each page reconstructs a real system Wyatt built. The architecture, decision rules and reasoning are real. The companies, people and data are fictional.

## Privacy rules (read before adding or editing anything)

The real business data behind these pages (client and brand names, contacts, sheet links, internal rules) stays in Wyatt's private files and never enters this repository.

- Use fictional companies, people, brands and data only. Reuse the fictional names already on the site before inventing new ones (see "Fictional names in use").
- Never paste in a real client, brand, person, partner network, internal skill name, sheet or artifact link, list ID, or any email address other than Wkboelens@gmail.com. This applies to visible text, HTML comments, file names, alt text and commit messages.
- When porting a real skill, write a new genericized version. Never copy the real skill file into this repo.
- Never invent metrics or results. Where a page needs a number Wyatt doesn't have, use a dashed-border `.callout` box saying real numbers will replace the placeholder.
- Apollo, Gmail, Google Sheets, Google Drive, Google Alerts, Claude, LinkedIn, Sales Navigator and ZoomInfo are public tools and fine to name.
- A privacy denylist and a scanner live outside every repo, in Wyatt's local work folder (`privacy-denylist.txt` and `privacy-scan.ps1`). Run the scan on every changed file before showing an update.

## Fictional names in use

- Sellers: Loopline (the subscription marketplace), Northbridge (the B2B seller in the Router).
- Companies: Ironbridge Fabrication, Foundry Metalworks, Crestpoint Capital, Anchor Trust, Fernwood Retail, Havenmark Co., Verdant Kitchen, Northtrail, Stride Coach, Lumen Sleep.
- People: Elena Cross, Ravi Patel, Sam Okafor, Marcus Webb, Priya Nair, Dana Whitfield.
- Platforms: "Primary Platform" and "Secondary Platform" stand in for real affiliate networks.

## Design system (keep new pages visually consistent)

All pages share one CSS design language. Reuse these exact tokens for anything new:

- **Palette**: deep navy background (`#0F1B2E`), navy panels (`#152640`, `#1B3050`), amber accent (`#E3A94A`), soft blue-white text (`#EAF0F8` primary, `#93A8CC` secondary, `#5E7397` muted).
- **Fonts**: Space Grotesk (display and headings), Source Serif 4 (body text), IBM Plex Mono (labels, diagram text, technical annotations), all loaded with a Google Fonts `@import`.
- **Motif**: a faint blueprint grid background (`background-size:32px 32px`), amber-highlighted architecture diagrams in inline SVG, and dashed-border `.callout` boxes for placeholders and scope notes.
- **Structure per case study**: stamp → H1 and subhead → the problem → SVG architecture diagram → numbered architecture rules → why this matters → where this stops → footer.
- One self-contained HTML file per page. CSS and JS inline, no build step, no dependencies other than Google Fonts.

## Writing rules for page copy

- Plain, literal, complete sentences that state the point directly.
- Don't set up a wrong version first in order to correct it.
- Don't announce that something is important. Say the thing.
- Make people the actors in sentences ("The rep approves each row").
- Headers are plain topic labels.
- No metaphors, no runs of sentence fragments, no bolded label followed by a colon as a sentence lead-in, no quotable closing line.

## Existing pages

1. **`signal-prospecting-tool.html`**: The Signal Prospecting Tool. Showcases the public template at https://github.com/wyatt-boelens/signal-prospecting-tool (MIT licensed, v1.1): the hit-to-task flow including the Gmail Sent confirmation step, the three parts (rules, Sheet, Apollo list), the Log columns, eight architecture rules, the ten hard stops and both run prompts.
2. **`buying-committee-router.html`**: The Buying Committee Router (rev. 05). Owns classification and personas: skip-signal check, two independent layers (function decides what the message says; buying-committee role decides delivery), the five functions (Affiliate, Partnerships, Retention, Growth, Executive / Founder) in keyword order with the CMO exception, ambiguous titles flagged, and category-first reference-customer matching. Industry-agnostic framing. Fictional seller: Northbridge.
3. **`the-campaign-decision.html`**: The Campaign Decision. Owns routing and the full campaign: Step 0 routing, the fast-or-full question, the fast path, the full-campaign steps (briefs, classification via the Router, peer and hook brands, research gate, cadence patterns, duplicate check, two output views), how results feed back, and the trade-offs weighed before building it. Includes a "Personalizing sequences already in motion" section: a daily workflow that pre-writes every step of the high-intent sequences contacts are promoted into, tracked in the sales engagement tool's own tasks and lists, opener-only on other people's sequences, never sends.
4. **`brand-activation-workflow.html`** and **`skills/brand-activation-workflow/`**: Brand Activation Workflow. Displays a genericized Claude skill (fictional marketplace: Loopline) that turns demo notes into a follow-up email and two checklists, and builds and logs a brand's live profile once the brand is accepted (Step 3a). The page has a problem section, a two-entry routing diagram, the rendered SKILL.md, why this matters and where this stops. The skill source lives in `skills/brand-activation-workflow/SKILL.md` and `references/activation_process.md`.
5. **`collateral-builder.html`** and **`skills/collateral-builder/`**: The Collateral Builder. A genericized Claude skill (Loopline) that researches a target brand and outputs an eight-bullet collateral profile: competitor, existing-perks check, demographic-checked dream partner, roster partner, cheapest plan, landing page, optional per-contact openers, automatic logging, and mock profiles kept apart from clients. Worked example uses fictional Northtrail, Stride Coach, Lumen Sleep, Verdant Kitchen and Dana Whitfield.
6. **`the-continuity-layer.html`**: The Continuity Layer. A daily pipeline prioritization rhythm for a partnerships pipeline (Loopline): the three-condition rule for "closed", the guiding-logic section (Wyatt's own text, keep as written), a generic stage model, partner-platform status per deal, follow-up hygiene, the soft-no rule, the CRM as source of truth with provisional carried state, routing to the other skill pages, the three daily moments with a fictional sample rundown, and the weekly roll-up and feedback loop.
7. **`beyond-the-battlecard.html`**: Beyond the Battlecard. Owns messaging: the seven-part persona framework, the four-sentence email, the six accuracy and clarity rules, the two quality tests, the five-persona summary grid, and a worked Growth Marketer example. The three outreach pages link to each other instead of repeating content.
8. **`index.html`**: the homepage, one card per page above, newest or broadest first.

## Open items (the remaining update plan)

- Final check: every live page loads, every link works, privacy scan across both repos and git log, CLAUDE.md and README list every page.

## Workflow for updates

Wyatt is non-technical. He reads summaries, looks at previews, and replies "approve" or gives feedback. Work through one update at a time and never start the next until the current one is approved and live.

1. **Build** the change in the local repo. Don't commit yet.
2. **Check** it: run the privacy scan on every changed file; confirm every link on changed pages resolves to a real file in the repo or a real URL; confirm the HTML has no unclosed tags; confirm new pages have a card on `index.html` and entries here and in `README.md`.
3. **Preview**: open each new or changed HTML page in Wyatt's default browser (`start "" "<full path>"`).
4. **Summarize** in this format: Update [number]: [name] / Files changed / What changed, in plain English (3 to 8 bullets) / Privacy scan result / Pages opened / "Type approve to commit and publish, or tell me what to change."
5. **Wait** for his reply. On feedback, make the changes and repeat steps 2 to 5.
6. **On "approve"**: commit with a clear message, author `Wyatt Boelens <wkboelens@gmail.com>`, and no Co-Authored-By trailer or any other email address. Push to `main`. Check the live URL every 30 seconds for up to 5 minutes until it shows the new text.
7. **Report** in one or two lines: committed, pushed, live at [URL].

If anything fails (push rejected, page not live after 5 minutes, sign-in needed), stop and explain in plain English what happened and what Wyatt needs to do.

Deploy is automatic through GitHub Pages once changes reach `main`.
