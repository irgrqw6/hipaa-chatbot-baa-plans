# HIPAA Compliant AI Chatbot: What a BAA Really Covers, Which Plans Sign One, and What CloseBot Costs (Full Plan Comparison)

HHS does not certify chatbots, and no badge on a pricing page is a business associate agreement. A chatbot becomes usable with patient data when a signed BAA names the exact product and the exact plan you bought, and when every company that touches the data, the model provider included, sits under one.

CloseBot is a booking and lead-qualification bot for clinics and agencies, built to run inside HubSpot and HighLevel or as a standalone website widget. Its HIPAA support sits on the Growth tier. The free plan gives you 100 messages a month at no cost, and it is not the plan you put patient details into.

Below is the plan-by-plan picture, the BAA terms of the tools you are likely comparing it against, the two technical routes to a covered setup, and the price band each route lands in.

> **Quick pick.** Booking patients through HubSpot or HighLevel and needing a signed BAA? That is the Growth plan, quoted through sales, and CloseBot's healthcare page says HIPAA is available on Growth plans only. Running a website bot that answers hours, insurance and scheduling questions without collecting clinical detail? The free plan covers 100 messages a month at $0.
>
> 👉 [See CloseBot's plans and start free](https://closebot.com/plans?fpr=li87)

## CloseBot's plans, side by side

| Plan | Who it's for | What you get | Price and billing | Start |
| --- | --- | --- | --- | --- |
| **Free** | Small businesses, low volume, no patient data | 100 messages a month included, 15+ templates, basic agent actions | $0, then $0.08 per message over the cap, billed monthly | [Start on the free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | One clinic or business running its own bot | 500 messages included, higher ceilings at bulk rates, overage drawn from a wallet | Monthly base rate plus 500 included messages; overage at 2x the per-message rate | [See Business pricing](https://closebot.com/plans?fpr=li87) |
| **Agency** | Agencies reselling done-for-you bots | White-label client portal, unlimited team seats, unlimited training uploads, re-bill all costs | $0.012 per message billed to you, re-billable to clients at your markup, monthly | [Open the Agency plan](https://app.closebot.com/settings?tab=subscription&plan=agency&toggle=monthly&fpr=li87) |
| **Growth (HIPAA)** | Clinics and agencies handling PHI | HIPAA-compliant deployment with signed BAAs, quarterly audits, priority support, 99.998% priority uptime (their figure) | Quoted; sales sets up the trial | [Ask about the Growth plan](https://closebot.com/plans?fpr=li87) |

Three things in that table matter more than the rest.

Message counting is per segment, and unlocking the Agent Node's "unlimited potential" moves you onto token-based billing instead, so a chatty agent with many tools can cost more than the message count suggests. CloseBot also does not support bring-your-own-key; the models run on its side, which the company frames as a security decision. That is the opposite of the self-hosted route described further down, and it shifts your due diligence onto CloseBot's own vendor chain.

The Business plan's monthly base rate is not listed on the pages reviewed here, so confirm it with sales before you budget. Prices above were checked in December 2026.

## What has to be true before a bot can touch patient data

No chatbot is HIPAA compliant on its own. It can be part of a compliant setup when six things hold:

1. A BAA with every vendor that touches PHI, including the company running the language model.
2. Access controls that decide who sees which conversation.
3. An audit trail covering both conversations and admin actions.
4. Encryption in transit and at rest.
5. A retention period you set, with deletion on request.
6. A "minimum necessary" design, so the bot does not ask for what it does not need, plus hosting you can account for.

The BAA has to name the product and the plan, not just the parent company. A vendor that signs for its enterprise tier while you run the starter tier has given you nothing. The channel counts too: a covered tool plugged into an uncovered channel is not a covered workflow.

## BAA coverage, tool by tool

This is where most buying decisions actually get made, because the answer is rarely a clean yes.

| Tool | What it is | Signs a BAA? | Conditions |
| --- | --- | --- | --- |
| Intercom | Website chat and support | On one plan | Expert plan only; the compliance features and the BAA exist at that level |
| Zendesk | Support, chat, messaging | On specific plans | Requires Advanced Compliance, bought separately or bundled, on Suite Professional, Enterprise or Enterprise Plus; covers Chat and messaging |
| HubSpot | CRM and marketing | On specific plans | Enterprise subscription, Sensitive Data switched on, HubSpot's BAA accepted |
| Drift | Website chat | No | Its terms bar using the platform for data covered by HIPAA |
| ChatGPT | AI assistant | On named products | ChatGPT for Healthcare, ChatGPT for Enterprise with Regulated Workspace, ChatGPT FedRAMP, ChatGPT for Clinicians, and the API with Modified Retention. No BAA for ChatGPT Business |
| Claude | AI assistant | On named products | First-party API, Claude in Microsoft Foundry, and HIPAA-ready Claude Enterprise, once the BAA is accepted. Excludes Claude Console, Cowork in the cloud and beta features. A standard Enterprise plan needs the Primary Owner to act first |
| Gemini | AI assistant | Through Workspace | Gemini app and Gemini in Google Workspace via a Workspace account; Gemini in Google Chrome is excluded |
| Microsoft Copilot | AI assistant | On business accounts | Work or school accounts on Office 365 Commercial or GCC; web search queries are not covered |

Two patterns fall out of that table. Consumer tiers are never covered: free, Plus and Pro ChatGPT plans carry no BAA, and neither does ChatGPT Business, which is the tier most small practices gravitate to. And add-ons sit outside the agreement even when the core product is covered. Zendesk states plainly that marketplace apps and other third-party services are not covered by its BAA, which means the bot layer you bolt on needs its own paperwork.

OpenAI's own description of its healthcare offering lines up: PHI stays under the organization's control, with data residency options, audit logs, customer-managed encryption keys and a BAA, and content shared inside ChatGPT for Healthcare is not used to train models. Anthropic's version is narrower and requires an action from an account owner before coverage starts. Neither company promises a compliant chatbot; both promise a covered model endpoint.

## Two routes: a model under someone else's BAA, or a model you host

Route one is a cloud deployment where the chatbot vendor holds BAAs with every platform it runs on, including the model provider. You sign with the vendor, the vendor signs with everyone upstream, and you ask to see the paperwork.

Route two keeps PHI inside your own environment. The chatbot runs on a dedicated or self-hosted deployment, and the language model is served through an OpenAI-compatible endpoint such as Ollama or vLLM. No patient data leaves your infrastructure, and there is no model-provider BAA to chase because there is no model provider. This route costs more in engineering time and puts patching, uptime and key management on your team.

CloseBot is route one. Its changelog describes the HIPAA rollout as having BAAs signed with all the platforms it uses to run the product, and its healthcare page states that it does not train AI on your data and that third-party BAAs are in place. Since bring-your-own-key is not allowed, you cannot substitute your own model or your own OpenAI agreement. Your question to CloseBot is therefore specific: send the BAA, and confirm it names the Growth plan and the widget, HubSpot and HighLevel paths you will actually use.

## What a HIPAA-capable chatbot costs, by practice size

Published prices across this category run from about $20 per user per month to $800 a month, and the gap is mostly about what the tool does rather than how compliant it is.

| Product | Price | Billing | Notes |
| --- | --- | --- | --- |
| BastionGPT | $20 / $45 / $75 per user | Monthly | BAA included on every plan, including the 7-day trial; redline BAA is an add-on on Professional Plus for 50+ users and included on Ultra; chat and document workspace only |
| CompliantChatGPT | $19.99 / $35.99 / $63.99 per user | Annual | Standard BAA on paid plans; PHI Guard tokenizes identifiers before text reaches the model; Starter caps you at 2 patient workspaces a month, Pro at 5; EHR and Zoom integrations only on the top plan |
| Hathr | $47 | Monthly, unlimited use, no seat minimum | BAA signed within 24 hours, single practitioners included; Claude running in an AWS GovCloud environment the company describes as FedRAMP High; does not act inside your inbox, calendar or payer portals |
| Caspio (portal build) | From $800 total | Monthly, one-year HIPAA term | $300 plan plus a $500 HIPAA add-on; unlimited users, 14-day trial, AI available on every plan |

Those are four different products. The first three are chat workspaces where a clinician drafts and thinks. Caspio is a portal builder where the chat agent answers patients inside a login. CloseBot belongs to a third category again: an agent that books appointments and qualifies leads inside a CRM, priced by message volume rather than seats.

Do the message math before choosing a tier. On the free plan, a clinic that generates 800 messages in a month pays $0.08 for each of the 700 over the cap, roughly $56, and that is the point where a paid plan with included volume usually wins. An agency billing clients at a markup has a different calculation: $0.012 per message is the floor, and the margin is whatever you charge on top.

## If the bot sits in a patient portal

Portal deployments fail in recognizable ways, and a better model fixes none of them. Four conditions have to hold:

- A signed BAA covers the platform and the AI path behind the chat.
- Only authenticated users reach the bot, and role permissions govern every answer.
- Answers come from approved content and selected data, not general knowledge.
- Scope excludes clinical questions, with symptoms, medications and results routed to the care team.

The four ways this breaks: someone pastes a widget from a general AI service onto a portal page, and the first insurance ID typed in creates an exposure; the bot answers beyond your approved documents because it fills gaps with general knowledge or a stale knowledge base; the bot has no idea who is asking, so it either cannot see appointment data or is wired straight to the database and sees too much; and scope drifts until a logistics bot is answering questions about dosages.

CloseBot's widget is a website widget, which puts it in the first failure mode by default if you drop it on a patient-facing page without a BAA and without instructions to avoid clinical detail. On the free and Business tiers, keep it to hours, insurance, location and booking, and route anything clinical to the front desk.

## Ten questions to put to any vendor

Ask these in writing and keep the answers:

1. Do you sign a BAA, and on which plan?
2. Which company runs the language model, and is it covered by a BAA or hosted in my environment?
3. Where is the data stored, and can I pick a region or run it in my own cloud account?
4. Is data encrypted in transit and at rest, and who holds the keys?
5. Is every conversation and admin action in an audit trail I can export?
6. Can I set a retention period and delete one patient's data on request?
7. Are my conversations used to train anyone's model?
8. What stops the bot from collecting PHI it does not need, and what happens when a patient shares it anyway?
9. Can staff accounts use roles and two-step verification?
10. How does a human take over a conversation, and is the handoff recorded?

CloseBot answers several of these on its healthcare page already: no training on your data, third-party BAAs, US-based support staff with background checks. The rest, especially audit export and retention controls on the Growth plan, are worth confirming before the first patient types anything.

## Which setup fits your situation

Booking and lead qualification inside HubSpot or HighLevel, with patient contact details in play: the Growth plan is the only CloseBot tier that fits, and you should have the BAA in hand before the widget goes live. 👉 [Ask sales to set up the Growth plan trial](https://closebot.com/plans?fpr=li87)

A public website bot answering service, insurance and scheduling questions with no clinical detail: the free plan covers 100 messages a month, and the instruction to refuse personal and clinical questions is the control that keeps it out of PHI territory. 👉 [Start free and watch your message count for a month](https://app.closebot.com/a?fpr=li87)

An agency building done-for-you bots for clinics: the Agency plan at $0.012 per message is built for re-billing, but each client's BAA and each client's model chain is a separate conversation, so quote the compliance work into the retainer.

Two things to confirm before you pay: that the BAA names the plan and products you are buying, and that your conversations are excluded from model training in writing. Get both before the first patient detail goes in, not after.

👉 [Compare CloseBot's plans and pick your tier](https://closebot.com/plans?fpr=li87)
