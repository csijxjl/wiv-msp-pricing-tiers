# Wiv MSP pricing: what do the MSP and Enterprise plans cost, and where does the $6,000 tier stop? (Full plan table)

Wiv does not publish an MSP price. Its G2 pricing page, last updated July 29, 2026, lists two editions, Enterprise and MSP, and both read “Contact us for pricing” per month. The only public numbers anywhere are three monthly tiers on Wiv's AWS Marketplace listing: **$6,000, $15,000 and $45,000**, banded by managed cloud spend and workflow volume, with no statement about whether Wiv Air sits inside them.

What follows separates the parts that decide your number: what each tier meters, what an MSP actually receives for the money, and three costs that never appear on the quote.

> **The short version.** Place yourself in a spend band first, then negotiate client count. The verified floor is **$6,000 a month for up to $5M in managed cloud spend, 10 workflows and 100 executions**. Past $15M under management, you are in the $15,000 conversation before anyone asks how many customers you serve.
>
> 👉 [See Wiv's current plans and the quote route](https://wivy.ai/?ref=likk)

## The two published editions and the three public tiers

Two catalogues exist in public. The vendor lists two editions on G2, and neither carries a price.

| Edition | Price | Billing | Who it is aimed at | Get a quote |
| --- | --- | --- | --- | --- |
| Enterprise | Contact us for pricing | Per month | Single-organization deployments; most reviewers are 1,000+ employee companies | [ Ask about the Enterprise edition](https://wivy.ai/?ref=likk) |
| MSP | Contact us for pricing | Per month | Multi-client delivery across managed customer accounts | [ Ask about the MSP edition](https://wivy.ai/?ref=likk) |

The second catalogue is the AWS Marketplace listing, which is where the actual figures live.

| Tier | Monthly price | Managed cloud spend, up to | Workflows | Executions per month |
| --- | --- | --- | --- | --- |
| [ Starter](https://wivy.ai/?ref=likk) | $6,000 | $5M | 10 | 100 |
| [ Pro](https://wivy.ai/?ref=likk) | $15,000 | $15M | 20 | 300 |
| [ Premium](https://wivy.ai/?ref=likk) | $45,000 | $50M | 30 | 600 |

These are AWS Marketplace listing figures, quoted as published. Taxes, contract discounts and multi-year terms are not shown, and the listing does not state whether Wiv Air or the AI cost features are bundled into a tier. Nothing public ties the three Marketplace tiers to the two editions on G2, so treat them as separate quotes until Wiv confirms the mapping in writing.

## What the three tiers actually meter

Both dimensions measure capacity. Managed cloud spend is the annualized total across every client account you connect, and workflow volume is how much automation you run against it. A single client spending $4M a year and ten clients spending $400K each land in the same $6,000 band, because the meter reads the portfolio total. You are buying capacity, not seats.

The workflow count caps how many distinct playbooks you can keep live: ten at Starter, twenty at Pro, thirty at Premium. Executions per month caps how often they fire. One hundred a month works out to roughly three a day across the whole portfolio, which disappears once you are running daily idle-resource checks on a dozen clients. Budgeting for execution headroom matters more than workflow headroom for most MSPs, since a single well-built playbook applied to every client will burn executions faster than you expect.

No per-client or per-seat price appears in any public material about the platform. Whether Wiv charges per managed account, per user, or takes a margin on MSP resale is not documented anywhere I could verify.

## What an MSP gets inside those tiers

The multi-tenant layer is the part that justifies an MSP edition existing at all. One view across every customer account, with account-level drill-down so findings stay separated per client. Workflows are built once and reused, while conditions, owners and approval paths can be set per customer, which is the difference between a shared playbook and forcing every client into the same rules. Requests route to customer owners, pending decisions escalate, and eligible actions execute only after authorization. Every customer keeps a history of what was found, what they approved and what it saved, which is the document you want at renewal.

Wiv's MSP page, dated October 13, 2026, puts the partner base at more than 40 global MSPs, with $2.4B in annualized cloud spend under management, $180M in savings identified and 35M+ automated workflow runs across 2,000+ customer organizations. Those are vendor figures, not audited ones. The independent record is thinner: 4.9 out of 5 across 22 G2 reviews, with the reviewer pool skewed heavily toward companies above 1,000 employees. A FinOps director among them described turning dashboards and metrics into executed action at scale, and G2's summary of the pricing feedback cites a reviewer reporting more than 70% less engineering effort.

👉 [Compare the MSP setup against your own client portfolio](https://wivy.ai/?ref=likk)

## Three costs the price list never shows

### Wiv Air enforces after usage is reported

The AI spend product launched October 19, 2026, and it works on reported usage. There is no gateway or proxy in the request path, so nothing is intercepted in real time. Wiv Air restricts premium models when a threshold is crossed and pauses access through the provider's API when a cap is hit, per employee, per team or per API key. Enforcement therefore trails actual spend by however long the provider takes to report it. If a client's requirement is a hard real-time block, that architecture belongs in the conversation before signature, not after.

### The CSP/MSP onboarding mode gives you costs, not inventory

This is the limitation worth reading twice. The Azure onboarding script supports EA, MCA and CSP partner billing accounts, and for CSP partners it offers a “billing export only” mode, which is the default for Microsoft partner agreements. That mode skips the Reservations Reader role and every per-subscription role assignment, precisely because those require rights inside the customer's own tenant.

What you get in return is the full cost picture: every customer's spend, delivered through a daily FOCUS 1.0 export at billing-account scope, named `WivFocusDailyExport`, with a 12-month backfill queued on setup. What you do not get is per-subscription inventory, Azure Monitor metrics or reservation orders. Resource-level rightsizing, idle-VM detection and reserved-instance analysis all depend on data that never arrives in this mode.

The alternative is full onboarding per customer tenant, which needs tenant-level User Access Administrator rights to grant Reservations Reader, and the script stops if that grant is denied. If your service promise includes resource-level optimization across subscriptions, the CSP shortcut and that promise are in conflict. Decide which one you are selling before you price the contract.

### FOCUS goes in, not out, and EU residency is unconfirmed

The platform ingests Azure FOCUS cost exports as daily Parquet files. No FOCUS export function is documented, so if a client contract requires you to hand back normalized billing data in FOCUS format at offboarding, plan for that separately. GDPR compliance is claimed; I could not find an EU hosting option in public documentation. Any client with a data residency clause should have that answered in writing before the deal closes.

## Wiv Air: budget AI spend, priced separately until confirmed

Wiv Air covers OpenAI, Anthropic and Cursor, with budgets at employee, team and API key level, and attribution by provider, model, team, project and user, including input, output and cache token splits. Directory sync through something like Entra ID maps people to teams and departments so chargeback reports line up with how the company actually runs.

It is genuinely useful for the client whose engineers have six AI subscriptions and no consolidated bill. It is also the single most likely line item to be missing from a Marketplace tier quote, because the listing does not say either way.

👉 [Ask whether Wiv Air is bundled into your tier](https://wivy.ai/?ref=likk)

## Who should not buy this

Below roughly $5M in managed spend, with a handful of clients and monthly reporting as the main deliverable, the $6,000 floor is hard to justify against the hours it replaces. G2's own summary notes that smaller teams with basic cost reporting needs face a steeper learning curve before reaching full value, and the reviewer base is dominated by organizations above 1,000 employees. A small MSP producing cost reports for eight clients is better off with native cloud exports and a spreadsheet for another year, and should revisit when review work starts outpacing the team rather than when a demo looks impressive.

The same logic applies at the top end. Premium at $45,000 a month buys $50M of managed spend and 30 workflows. If your portfolio sits at $18M across forty small clients with heavy per-client approval traffic, the number that matters is not the spend band but how much of your delivery you can actually automate. Ask for execution volume in the quote, not just the tier name.

## FAQ

**How much does the Wiv MSP plan cost?**
No public figure. Both the Enterprise and MSP editions are quote-only per G2. The only published numbers are the AWS Marketplace tiers at $6,000, $15,000 and $45,000 a month.

**Is there a free trial?**
G2's own page contradicts itself on this: the page body states a free trial is not available, while an auto-generated FAQ on the same page states one is. Treat it as unconfirmed and get it in writing if a proof of concept depends on it.

**Does the price include Wiv Air?**
Not stated. The Marketplace listing mentions neither Wiv Air nor AI cost features, so confirm it as a separate line item.

**Does Wiv charge per client?**
No per-client or per-seat pricing dimension appears in any public material. The published model bands by managed cloud spend and workflow volume.

**In CSP mode, can I still get per-subscription detail?**
Not from the billing-export-only setup. You get billing-account level FOCUS data covering all customer cost, without per-subscription inventory, Azure Monitor metrics or reservation orders.

**Is there EU data residency?**
Unconfirmed. GDPR compliance is claimed, but no EU hosting option turned up in public documentation.

## Which conversation to open

Under $5M under management with a short list of playbooks: start at the $6,000 tier and ask what happens when you cross $5M mid-term. Many clients and a real need for per-customer approval paths: go straight to the MSP edition quote and skip the Marketplace tiers. AI spend to govern across the portfolio: price Wiv Air as its own line before you compare totals.

Two things to get in writing before signing. First, whether Wiv Air is inside your tier or billed on top. Second, if you onboard in CSP billing-export-only mode, how resource-level data gets filled in, or which parts of your service promise you are dropping.

👉 [Start a Wiv quote with your spend band and client count](https://wivy.ai/?ref=likk)
