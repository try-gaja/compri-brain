---
status: emergent
scope: company
description: "Ticket 6: the questions every other ticket left open"
last-reviewed: 2026-11-25
tags: [project, onboarding]
related: []
---

# Ticket 6, your-answers

What the public web, the documents, the CRM, the calls and the contacts could not answer, page by page, as questions the operator answers when they want to finish the brain. Every other ticket adds its questions here as it runs, so the list is ready whenever the operator is.

**For Claude.** A ticket that cannot fill a section writes its question here, under the page, the moment it finds the gap. When the operator opens this ticket, run [[.claude/skills/brain-fill/scripts/plan.py]] `--write` first: it lists every page still empty by the ticket that owns it, and a page it lists with no question below gets its questions now. Then ask, one question at a time, with AskUserQuestion.

## How a question is written

- **One fact per question, at most 18 words.**
- **The answer already written in it**, so "yes" is a full answer: "Is the maximum discount a seller can give without approval 15%?", never "What is your discount policy?"
- **The options**: yes, the correction the strategist thinks most likely, and the operator's own. Where the work is ours to offer, a help option worded as [[.claude/skills/brain-fill/prompts/strategist.md]] says.
- **The weakest first**: the questions on pages a skill reads before it runs, then the `[HYPOTHESIS]` sections, then the rest.
- **The answer goes into its page at once**, with the operator as its source, and the question is ticked.

## When the questions are answered

`brain-fill` runs [[.claude/skills/brain-fill/scripts/step-report.py]] `--step 6 --write`, the final report: the pages in the brain by area, with their links, what the prospecting skills can now run on, and the CTA of this ticket. Then one AskUserQuestion, the counts in the preview: run the prospecting chain on the brain now, or have the gaja team run it with you, the help option of [[.claude/skills/brain-fill/prompts/strategist.md]] with the service line of the CTA below.

## The questions

One section per page, in the order above. Each line: `- [ ] {the question}`, ticked `- [x] {the question}: {the answer}` once answered.

### [[01-foundations/01-identity/leadership-team.md]]

- [ ] Is Edoardo Arbizzi the CEO, with Edoardo Gava as co-founder on the investors and operations?
- [ ] Is Luca Fornaroli's title Chief Product Officer, where the Italian About page says CTO?

### [[01-foundations/01-identity/category.md]]

- [ ] Do your buyers file Compri under procurement software before they hear "AI workforce"?

### [[02-wiki/03-sales-enablement/01-context/04-commercial/pricing.md]]

- [ ] Is the annual licence priced on the agent teams licensed on the Intelligence core?
- [ ] Is a pilot free before the annual licence is signed?

### [[02-wiki/01-product-marketing/01-context/04-competitive/README.md]]

- [ ] Are Tacto, Soource and SAP Ariba the competitors you meet, with no other to research?

### [[01-foundations/02-audience/01-icp/icp.md]]

- [ ] Is your sweet spot manufacturers of €25M to €200M revenue with three to ten buyers?
- [ ] Are industrial machinery, packaging, and aerospace, defence and energy the three industries you work first?

### [[01-foundations/02-audience/01-icp/exclusion-rules.md]]

- [ ] Is a company with no ERP out, whatever its size?
- [ ] Can a defence supplier keep its programme data out of Compri and still use the agents?

### [[01-foundations/02-audience/03-archetypes/decision-maker.md]]

- [ ] Does the CEO or general manager sign, after a pilot run by the head of purchasing?

### [[02-wiki/01-product-marketing/01-context/02-personas/head-of-procurement/profile.md]]

- [ ] The head of procurement is our reading of who carries the deal: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/operational-buyer/profile.md]]

- [ ] The operational buyer is our reading of who uses Compri every day: is it right, and what would you change?

### [[02-wiki/01-product-marketing/01-context/02-personas/general-manager/profile.md]]

- [ ] The general manager is our reading of who signs: is it right, and what would you change?

### [[02-wiki/04-revenue-operations/01-context/02-scoring/account-scoring.md]]

- [ ] Is the buyer job ad that lists supplier chasing and confirmations the best sign of a fit?

### [[01-foundations/03-offer/differentiators.md]]

- [ ] Is the "up to 10%" of savings measured on total spend across all customers, and over which period?
- [ ] Is the Movinter figure of €360,000 and 2,000 hours a year one you can publish on its story?

### [[01-foundations/04-narrative/uvp.md]]

- [ ] Is "Your new team colleagues" the promise you want every page to end on?

### [[02-wiki/02-demand-generation/01-context/01-motion/entry-wedges.md]]

- [ ] Would you check a prospect's last month of confirmations for free, as the first step of a deal?

### [[02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md]]

- [ ] Is #389E0D the brand green, with #51C210 kept for the mark alone?

### [[02-wiki/02-demand-generation/01-context/04-content/pillars.md]]

- [ ] Are the buyer's week, the agents at work and the people building Compri the three subjects you want to be known for?

<!-- CTA -->
---

## Want your brain put to work?

The brain now holds what the prospecting skills read before they run. gaja runs them with your team: the lists, the qualification, the research on each account and the first messages, on your own brain. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
