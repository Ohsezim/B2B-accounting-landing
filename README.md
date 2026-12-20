# Moriz — landing page for accounting firms (draft)

A draft landing page for **Moriz**, an AI agent and smart dashboard for accounting firms. It shows the status of every client: whose documents are stuck, who hasn't received a reply, and which accountants are overloaded. It works on top of the tools the firm already uses (1C exports, amoCRM, Bitrix24, email, Google Sheets).

**Live page:** https://ohsezim.github.io/landing-buh/landing-buhgalteria.html

> This is a draft for discussion. The copy is still in progress, product screens use demo data, and the contact form doesn't submit anything.

## What's on the page

- **Hero:** value proposition and a sample morning dashboard with demo clients
- **Today vs. with Moriz:** the same routine tasks before and after
- **What the agent does:** client statuses, the “who is waiting on whom” lists, client agreements and their sources, and workload by accountant
- **Scenarios:** what the agent does and what the person decides, grouped by topic
- **Ask in plain language:** example questions to the agent, with sources
- **Comparison:** Moriz vs. spreadsheets, reporting services and CRMs
- **Testimonials** from interviews with business owners (published with consent)
- **Security:** role-based access, activity log, nothing is sent without the user's “yes”
- **Onboarding, pricing, FAQ** and a contact form

## Tech

A single static HTML file with inline CSS and JS, no dependencies or build step. Hosted on GitHub Pages.

## Status

- Copy and positioning are being tested
- No WhatsApp number yet: the button scrolls to the form
- The form is a prototype and doesn't send data
