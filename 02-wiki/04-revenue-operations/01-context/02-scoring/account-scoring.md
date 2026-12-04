---
status: emergent
scope: company
description: "How well an account fits, on a scale you can compare"
last-reviewed: 2026-11-26
tags: [revops]
related: []
---

# Account scoring

<!-- ground-default: observed: 2026-11-26 | status: active | trust: trusted | weight: 0.75 | source: 01-foundations/02-audience/01-icp/icp.md · 05-projects/complete-your-brain/history.md -->

**How well a manufacturer fits Compri, from 0 to 100, read from its registry data, its website, its LinkedIn page and its job ads, with nobody on a call.** The weights are ours, written on 2026-11-26 from the ICP and Compri's three published customers, and are re-derived once 20 deals have closed, won and lost.

## The rows

<!-- source: https://www.compri.ai/en/customers · https://www.compri.ai/en/news/compri-seed-round · https://www.manpower.it/it/annuncio-lavoro/engineering/acquisti/impiegatoa-ufficio-acquisti-junior/1065544 -->
| # | Row | Sweet spot | Adjacent | Zero |
|---|---|---|---|---|
| 1 | Geography | Italy, north and centre, **10** | The seven other markets Compri sells in, **5** | Outside them, **0** |
| 2 | Industry | Industrial machinery, packaging, aerospace, defence or energy, **5** | Pharma, automotive, construction materials, food and beverage, transport, **3** | Not a manufacturer, **0** |
| 3 | Size | €25M to €200M revenue, **25** | €10M to €25M or €200M to €1B, **13** | Under €10M or over €1B, **0** |
| 4 | Their customers | OEMs, primes or brands that hold them to delivery dates and certificates, **10** | Distributors and wholesalers, **5** | Consumers only, **0** |
| 5 | The role that opens the door | A head of purchasing in the seat under twelve months, **10** | A head of purchasing in the seat longer, **5** | No head of purchasing on LinkedIn, **0** |
| 6 | The technographic tell | Buyer job ads that ask for an ERP and Excel and list "sollecito fornitori" and "conferme d'ordine", with no procurement suite named, **20** | An ERP named in the ads with a supplier portal or a suite in place, **10** | No ad and no ERP found, **0** |
| 7 | Momentum | Owned by a private equity fund or acquired in the last 24 months, **10** | Revenue growth over 10% in the last filing, **5** | Flat or falling, **0** |
| 8 | Hiring into the function | Two or more buyer roles open, **10** | One, **5** | None, **0** |

## Where each row is read

| Row | Read from |
|---|---|
| Geography | The registered office in the company registry, the LinkedIn headquarters |
| Industry | The ATECO code in the registry, the products on the website |
| Size | The revenue in the last filed accounts, the LinkedIn headcount when no filing is found |
| Their customers | The customer and sector pages of the website |
| The role that opens the door | LinkedIn: the head of purchasing's title and start date |
| The technographic tell | The company's buyer job ads on LinkedIn, Indeed and the agencies' sites |
| Momentum | The registry's shareholders, the press on acquisitions, the year-on-year revenue |
| Hiring into the function | The open purchasing roles on LinkedIn and the company's careers page |

## The bands

| Band | Score | Meaning |
|---|---|---|
| **High fit** | 80 and above | strong on the rows that matter, work it now |
| **Medium fit** | 55 to 79 | one or two rows sharp, the rest thin |
| **Low fit** | under 55 | misses the profile, nurture |

## When a row is unread

1. **A missing observable scores 0 and the score is provisional**: a field the list left empty, a site that did not answer.
2. **An account whose size cannot be read is not scored** until it is read.
3. **A killed account is not scored**, [[01-foundations/02-audience/01-icp/exclusion-rules.md]].
4. **A provisional score is labelled as one.** A score computed from a batch with gaps is overwritten by one computed on verified data, and the record says which one it holds.

## Related documents

- [[01-foundations/02-audience/01-icp/icp.md]], the criteria each row is drawn from
- [[01-foundations/02-audience/01-icp/exclusion-rules.md]], the gate that runs before the score
- [[02-wiki/04-revenue-operations/01-context/02-scoring/account-tiering.md]], the tier the band feeds
- [[02-wiki/02-demand-generation/01-context/02-signals/signal-taxonomy.md]], the technographic tell of row 6

<!-- CTA -->
---

## Want the weights derived from your deals?

The weights above are our reading of what predicts a fit. Your closed-won and closed-lost deals show which rows separate the accounts you win from the ones you lose.

gaja runs that comparison on your pipeline, row by row, and sets the weights from it. Get in touch.

- Gianluca D'Auria, co-founder of [gaja](https://www.trygaja.com), gianluca@trygaja.com, [LinkedIn](https://www.linkedin.com/in/gianlucadauria-gaja/)
- Pietro Acerbis, co-founder of [gaja](https://www.trygaja.com), pietro@trygaja.com, [LinkedIn](https://www.linkedin.com/in/pietroacerbis-gaja/)
