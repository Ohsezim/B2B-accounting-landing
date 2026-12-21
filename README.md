# Selling an AI agent to accountants in their own words

**TL;DR.** Moriz is a general-purpose AI agent for business operations. To sell it to accounting firms, I researched competitors, the market and customer reviews to find the pains accountants actually describe, ran keyword research for search, then built the page architecture and wrote the content. The page is live.

**Live page:** https://ohsezim.github.io/B2B-accounting-landing/landing-buhgalteria.html

![Hero of the accounting landing page](docs/preview.png)

| | |
|---|---|
| **Product** | Moriz, an AI agent and smart dashboard that works on top of the tools a firm already uses |
| **Market** | CIS, accounting and bookkeeping firms |
| **Buyer** | The firm’s owner or managing accountant |
| **Price point** | From $89 per month, billed annually |
| **My role** | Research, SEO keywords, page architecture, copy |
| **Outcome** | Page published |

## Problem

The general Moriz pitch, “see where your business leaks time and money”, is too abstract for an accounting firm. An owner with a few accountants and a hundred clients doesn’t think about “operations”. They think about the client who still hasn’t sent a bank statement. A vertical page had to speak that language, or it would read like every other AI tool.

## Research

**Competitors and the market.** I looked at how reporting services, CRMs and accounting software pitch to firms: what they promise, what they leave out. The gap was clear: they help file reports and store data, but nobody shows the firm owner the state of the work itself — who’s waiting on whom, what’s stuck, who’s overloaded.

**Voice of the customer.** I went through customer reviews to collect the words accountants use for their own problems. The recurring pains:

- clients who haven’t sent documents, and nobody remembers who asked last;
- client questions that sit unanswered because it’s unclear whose turn it is;
- agreements that live in one accountant’s head and vanish when they go on holiday;
- one accountant drowning while another has spare capacity;
- fear of growing: taking on new clients feels risky when you can’t see how much work current ones take.

**Search demand.** Keyword research showed how firms search for help, which shaped the H1, the section headings and the FAQ.

## From research to page

Each pain became a section, and each section shows Moriz solving it on a product screen rather than in a feature list.

| Pain | How the page answers it |
|---|---|
| The owner has to ask around to know where a client stands | Hero dashboard: 7 clients haven’t sent documents, 3 are waiting for a reply, 2 accountants are overloaded |
| Clients forget to send documents, and nobody follows up | “Who’s waiting on whom” lists with a ready-to-send reminder |
| Client agreements live in one accountant’s head | Client card with agreements and where each one came from |
| Taking on new clients feels risky | Workload by accountant and client, framed as “You can take on more clients” |
| Distrust of an AI writing to clients | “Nothing goes out without your ‘yes’”, plus an activity log |
| No appetite to migrate off 1C | Works on top of 1C exports, amoCRM and email, no migration |

**Messaging**

| Block | Message |
|---|---|
| Hero | Every client, task and loose end on one smart dashboard |
| Growth | You can take on more clients. Moriz makes sure none slip through the cracks |
| Differentiation | A spreadsheet only knows what someone typed in. Moriz catches what nobody did |
| Trust | Nothing goes out without your “yes” |
| Offer | One call. We handle the rest |
| CTA | Book a free workflow review |

## Terms a non-CIS reader may not know

| Term | Meaning |
|---|---|
| 1C | The standard accounting software across the CIS. Moriz reads its exports instead of replacing it |
| amoCRM, Bitrix24, MoySklad | CRM and inventory tools widely used by CIS small businesses |
| LLP | Limited liability partnership, a common company type in the region |
| Reconciliation statement | A document where a firm and its client confirm their mutual balances, usually every quarter |

## How it’s built

One static HTML file with inline CSS and JS, hosted on GitHub Pages. No build step. Product screens use demo data. The contact form and the WhatsApp button are placeholders and don’t send anything.
