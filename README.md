# Moriz — landing page for accounting firms

> **Every client, every task, every loose end on one smart dashboard.**

A landing page for **Moriz**, an AI agent and smart dashboard for accounting firms. It shows where every client stands: whose documents are stuck, who’s waiting for a reply and which accountants are stretched thin. It works on top of the tools the firm already uses (1C exports, amoCRM, Bitrix24, email, Google Sheets), so nobody has to migrate.

**Live page:** https://ohsezim.github.io/B2B-accounting-landing/landing-buhgalteria.html

> Draft for discussion. Product screens use demo data, and the contact form doesn’t submit anything.

## Context

- **Product:** Moriz, a B2B SaaS AI agent for business operations
- **Market:** Kazakhstan. This page targets one vertical: accounting firms where several accountants serve many clients
- **Positioning input:** interviews with business owners (September 2026). The quotes on the page come from those interviews and are published with consent
- **Language:** the page was written in Russian for the local market. This English version is adapted, not translated word for word: headlines, CTAs and key messages were rewritten in natural English, and local terms are explained

## Messaging

| Block | Message |
|---|---|
| Hero | Every client, every task, every loose end on one smart dashboard |
| Problem | You can take on more clients. Moriz makes sure none slip through the cracks |
| Differentiation | A spreadsheet only knows what someone typed in. Moriz catches what nobody did |
| Trust | Nothing goes out without your “yes” |
| Offer | One call. We handle the rest |
| CTA | Get a free process review |

## What’s on the page

- **Hero:** value proposition and a sample morning dashboard with demo clients
- **Today vs. with Moriz:** the same routine tasks before and after
- **What the agent does:** client statuses, “who’s waiting on whom” lists, client agreements with their sources, and workload by accountant
- **Scenarios:** what the agent does and what the person decides, grouped by topic
- **Just ask in plain language:** example questions to the agent, with sources
- **Comparison:** Moriz vs. spreadsheets, reporting services and CRMs
- **Testimonials** from customer interviews
- **Security:** role-based access, activity log, nothing is sent without the user’s approval
- **Onboarding, pricing, FAQ** and a contact form

## Local terms

| On the page | What it means |
|---|---|
| 1C | The dominant accounting software in Kazakhstan and other CIS countries |
| LLP | Limited liability partnership, the most common company type in Kazakhstan |
| Sole prop. | Sole proprietor (individual entrepreneur) |
| Form 300.00 | Kazakhstan’s quarterly VAT return |
| ₸ | Kazakhstani tenge. Prices are shown in local currency |

## Tech

A single static HTML file with inline CSS and JS, no dependencies or build step. Hosted on GitHub Pages.

## Status

- Copy and positioning are being tested
- No WhatsApp number yet: the button scrolls to the form
- The contact form is a prototype and doesn’t send data
