# Moriz for accounting firms: a vertical landing page

> **Every client, task and loose end on one smart dashboard.**

A landing page that takes Moriz, a general-purpose AI agent for business operations, and sells it to one vertical: accounting firms where a handful of accountants serve dozens or hundreds of clients.

**Live page:** https://ohsezim.github.io/B2B-accounting-landing/landing-buhgalteria.html

![Hero of the accounting landing page](docs/preview.png)

| | |
|---|---|
| **Product** | Moriz, an AI agent and smart dashboard that works on top of the tools a firm already uses |
| **Market** | CIS, accounting and bookkeeping firms |
| **Buyer** | The firm’s owner or managing accountant |
| **Price point** | From $89 per month, billed annually |
| **Input** | Interviews with business owners, September 2026 |

## Why a separate page for accountants

The general Moriz pitch talks about “where your business leaks time and money”. For an accounting firm, that’s too abstract. Their day is made of specific, repeating pains:

- clients who haven’t sent documents, and nobody remembers who asked last;
- client questions that sit unanswered because it’s unclear whose turn it is;
- agreements that live in one accountant’s head and vanish when they go on holiday;
- one accountant drowning while another has spare capacity.

The page names those pains in the firm’s own vocabulary (reconciliation statements, VAT returns, 1C exports) and shows Moriz solving each one with a product screen, not a feature list.

## Messaging

| Block | Message | Job it does |
|---|---|---|
| Hero | Every client, task and loose end on one smart dashboard | Says what it is in one line |
| Growth hook | You can take on more clients. Moriz makes sure none slip through the cracks | Turns the tool into a revenue argument |
| Differentiation | A spreadsheet only knows what someone typed in. Moriz catches what nobody did | Separates it from spreadsheets and CRMs |
| Trust | Nothing goes out without your “yes” | Handles the main objection to an AI agent writing to clients |
| Offer | One call. We handle the rest | Removes the fear of a long setup |
| CTA | Book a free workflow review | Low-commitment next step |

## Page structure

1. **Hero** with a morning dashboard: 7 clients haven’t sent documents, 3 are waiting for a reply, 2 accountants are overloaded
2. **Today vs. with Moriz:** the same six jobs, before and after
3. **What the agent did while you were reading:** client statuses, “who’s waiting on whom” lists, client agreements with their sources, workload by accountant, each with its own product screen
4. **Scenarios** split by topic: what the agent does, what the person decides
5. **Just ask:** questions in plain language, answers with sources
6. **Comparison** with spreadsheets, reporting services and CRMs
7. **Testimonials** from customer interviews, published with consent
8. **Security:** role-based access, activity log, approval before anything is sent
9. **Onboarding, pricing, FAQ** and a contact form

## Terms a non-CIS reader may not know

| Term | Meaning |
|---|---|
| 1C | The standard accounting software across the CIS. Moriz reads its exports instead of replacing it |
| amoCRM, Bitrix24, MoySklad | CRM and inventory tools widely used by CIS small businesses |
| LLP | Limited liability partnership, a common company type in the region |
| Reconciliation statement | A document where a firm and its client confirm their mutual balances, usually every quarter |

## Tech

One static HTML file with inline CSS and JS, hosted on GitHub Pages. No build step.

Product screens use demo data. The contact form and the WhatsApp button are placeholders and don’t send anything.
