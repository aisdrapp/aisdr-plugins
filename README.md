# AiSDR

AiSDR helps founders, marketers and sales teams plan and run B2B outbound from their AI assistant. Find the right
buyers with Deep Search, enrich them with work emails and LinkedIn profiles, build personalized email and LinkedIn
campaigns, approve the launch, and use the results to improve the next campaign.

This plugin connects the AiSDR MCP server (`https://api.aisdr.com/mcp`) and adds sales workflows as skills. It holds no
code and no credentials: you sign in with your own AiSDR account through OAuth.

## What it does

- Finds business contacts that match an audience or a signal (AiSDR Deep Search, LinkedIn engagement, your CRM lists).
- Fills in missing work emails and LinkedIn profiles.
- Builds, previews and launches email and LinkedIn campaigns, and reviews their results and replies.
- Sets up and checks sending mailboxes.

## Get started

1. You need an eligible AiSDR account. Sign up at https://aisdr.com.
2. Install the plugin, open its connector and sign in with your AiSDR account.
3. On the consent screen, tick "Allow changes" if the assistant should search for leads, build campaigns or change
   them. Without it the connection can only read.

In Claude Code, install it in one step:

```bash
/plugin install aisdr --marketplace aisdrapp/aisdr-plugins
```

## Try it

- "Suggest three GTM campaign ideas for my business."
- "Build and launch an outreach campaign with my approval."
- "Review my campaigns and recommend what to improve."

## Skills

| Skill                         | For                                                                    | Changes AiSDR       |
| ----------------------------- | ---------------------------------------------------------------------- | ------------------- |
| `outreach-ideas`              | Campaign ideas from your product and past results                      | Never               |
| `find-buyers`                 | Search plan with its cost, leads, missing emails and LinkedIn profiles | After your yes only |
| `launch-campaign`             | Draft, preview, launch on a separate yes, check it runs                | After your yes only |
| `sending-infrastructure`      | Mailbox health, mailbox and domain options, orders, warm-up, healing   | After your yes only |
| `conference-to-sequence`      | An event's speakers, sponsors or attendees to drafts or a campaign     | After your yes only |
| `lookalike-won-deals`         | Recent Closed Won deals to a lookalike campaign                        | After your yes only |
| `campaign-review-and-fix`     | What works in a campaign, a messaging fix shown before and after       | After your yes only |
| `weekly-campaign-review`      | Period over period review with three recommendations                   | Never               |
| `choose-lead-source`          | The right lead source and its fields for an audience                   | After your yes only |
| `campaign-messaging-sections` | Which messaging section each message reads and how to change it        | After your yes only |

## Approvals and credits

- Anything that spends credits or changes AiSDR is shown first as a plan with its cost, and runs only after your
  explicit yes.
- Paid actions only spend credits already on your company's AiSDR account: the monthly MCP credits included in your
  plan, and mailbox and domain credits. Nothing is bought in the chat. When credits are short, the assistant says so
  and changes nothing.
- AiSDR never sends a message from the chat. Approved campaigns send from your connected mailboxes on the campaign's
  schedule, and replies are sent from the AiSDR inbox.

## Your data

- Sent to AiSDR: what the assistant passes to the tools, such as audience criteria, campaign settings and message text.
- Returned to the chat: your AiSDR data needed for the task, such as campaigns and their results, leads with names,
  work emails and LinkedIn profiles, replies and drafts.
- AiSDR processes this data under its privacy policy: https://aisdr.com/privacy/. Not for users under 18.

## Data about the people it finds

**What the tools return.** Business contact details only: name, job title, employer, company website, city or country,
LinkedIn profile URL and work email. Personal emails (gmail.com and the like) and phone numbers are never returned in
the chat, on a card or in a CSV link; when AiSDR has them, they stay in the customer's AiSDR account.

**Where the data comes from.** Licensed B2B data providers (company and business-contact databases), public web pages
and public LinkedIn profiles, and the lists and CRMs the customer connects to AiSDR (CSV files, HubSpot, Salesforce and
other connected tools).

**Legal basis.** AiSDR processes prospects' business contact data on the basis of legitimate interest in B2B
prospecting (GDPR Article 6(1)(f)), limited to business-context data. For lists and CRM data a customer brings, the
customer is the controller and AiSDR processes the data on the customer's instructions.

**How to be removed.** Anyone listed can ask AiSDR to remove their data and stop being contacted: email
privacy@aisdr.com with your name and your work email or LinkedIn URL. AiSDR records the request, removes the data from
its lead database and adds the address to the opt-out list so AiSDR campaigns do not contact it again. Requests are
handled within 30 days. Privacy policy: https://aisdr.com/privacy/.

## Opt-outs in campaigns

- A person who replies that they do not want to be contacted (for example "unsubscribe" or "do not contact me") is
  recognized automatically and added to the company's opt-out list; AiSDR does not contact them again.
- Campaigns can add an unsubscribe link to every email (a setting on the campaign).
- Customers keep do-not-contact (suppression) lists in AiSDR, and every campaign checks them before each send.
- Campaign emails go out from the customer's own named mailboxes, so the recipient always knows who wrote and can
  answer directly.

## Disconnect

In AiSDR: Settings → Integrations → Connected AI assistants → Disconnect. You can also remove the connector in your
assistant.

## Troubleshooting

- "This connection may only read": reconnect AiSDR and tick "Allow changes".
- Not enough credits: the assistant says so and changes nothing. Your AiSDR account admin manages credits.
- The AiSDR tools are missing: your AiSDR plan may not include the MCP server. Contact support.

## Support and legal

- Support: help@aisdr.com, https://help.aisdr.com
- Privacy: https://aisdr.com/privacy/
- Terms: https://aisdr.com/terms/
