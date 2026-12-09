# AiSDR

AiSDR helps founders, marketers and sales teams plan and run outbound from their AI assistant. Find the right buyers
with Deep Search, enrich them with work emails and LinkedIn profiles, build personalized email and LinkedIn campaigns,
approve the launch, and use the results to improve the next campaign.

This plugin connects the AiSDR MCP server (`https://api.aisdr.com/mcp`) and adds sales workflows as skills. It holds no
code and no credentials: you sign in with your own AiSDR account through OAuth.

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
- Paid actions use your company's AiSDR credits: the monthly MCP credits included in your plan, and mailbox and domain
  credits bought in the AiSDR app. Mailbox and domain orders consume existing credits; subscription payments and credit purchases happen in the AiSDR app. When credits run out, the assistant points
  you to the AiSDR app.
- AiSDR never sends a message from the chat. Approved campaigns send from your connected mailboxes on the campaign's
  schedule.

## Your data

- Sent to AiSDR: what the assistant passes to the tools, such as audience criteria, campaign settings and message text.
- Returned to the chat: your AiSDR data needed for the task, such as campaigns and their results, leads with names,
  work emails and LinkedIn profiles, replies and drafts.
- Phone numbers never appear in the chat. They are only in CSV exports, which are deleted within about two days.
- AiSDR processes this data under its privacy policy: https://aisdr.com/privacy/. Not for users under 18.

## Disconnect

In AiSDR: Settings → Integrations → Connected AI assistants → Disconnect. You can also remove the connector in your
assistant.

## Troubleshooting

- "This connection may only read": reconnect AiSDR and tick "Allow changes".
- Not enough credits: buy more in the AiSDR app, then ask again.
- The AiSDR tools are missing: your AiSDR plan may not include the MCP server. Contact support.

## Support and legal

- Support: help@aisdr.com, https://help.aisdr.com
- Privacy: https://aisdr.com/privacy/
- Terms: https://aisdr.com/terms/
