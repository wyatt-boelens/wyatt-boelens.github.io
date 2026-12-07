# Wyatt Boelens: GTM Systems Portfolio

This portfolio shows the GTM systems and AI agents I have designed and built for outbound sales, pipeline management and partner activation. Each case study reconstructs a real system with fictional companies, people and data. The architecture, decision rules and reasoning behind each rule are real. The site is live at https://wyatt-boelens.github.io/.

## Case studies

- [Signal Prospecting Tool](https://wyatt-boelens.github.io/signal-prospecting-tool.html): a signal-based outbound system, run by Claude with Apollo and a Google Sheet, that finds dated buying signals, checks each one against ten hard stops, and gives a rep a short list to approve before anything is sent.
- [The Buying Committee Router](https://wyatt-boelens.github.io/buying-committee-router.html): a rules-based agent that classifies each person on a prospect list by function and by likely buying-committee role, flags weak and ambiguous titles, matches a reference customer, and writes a first message suited to that person.
- [The Campaign Decision](https://wyatt-boelens.github.io/the-campaign-decision.html): a layer on top of the Router that decides whether a prospect needs one message or a multi-touch campaign, plus a daily workflow that pre-writes every step of high-intent sequences, with the trade-offs weighed before it was built.
- [The Collateral Builder](https://wyatt-boelens.github.io/collateral-builder.html): a Claude skill that turns a target brand's name into an eight-line collateral profile (competitor, two partner brands chosen from subscriber data, cheapest plan, landing page) and logs it, with the skill source in [`skills/collateral-builder/`](skills/collateral-builder/SKILL.md).
- [Brand Activation Workflow](https://wyatt-boelens.github.io/brand-activation-workflow.html): a Claude skill that turns notes from a sales demo into a follow-up email and two checklists, and builds and logs the brand's live profile once the brand is accepted, with the skill source in [`skills/brand-activation-workflow/`](skills/brand-activation-workflow/SKILL.md).
- [The Continuity Layer](https://wyatt-boelens.github.io/the-continuity-layer.html): a daily pipeline prioritization rhythm with a stage model, partner-platform status, follow-up hygiene and a weekly roll-up, which carries context from one day to the next and defines exactly when a deal counts as closed.
- [Beyond the Battlecard](https://wyatt-boelens.github.io/beyond-the-battlecard.html): a seven-part persona framework, a four-sentence structure for every cold email, and six accuracy rules, with a step that tests every draft against that role's likely objections.

## Public template

The Signal Prospecting Tool is also published as a ready-to-use MIT-licensed template: https://github.com/wyatt-boelens/signal-prospecting-tool

## Contact

LinkedIn: https://www.linkedin.com/in/wyatt-boelens/ · Email: Wkboelens@gmail.com
