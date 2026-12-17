# AiSDR

Plan and launch personalized email and LinkedIn outreach from Claude. Describe the buyers you want to reach
and what would make them need your product now. AiSDR finds matching prospects, drafts a sequence and shows
you the messages before you decide whether to launch.

Use the same conversation to review replies, troubleshoot a stalled campaign or decide what to test next.

## Get started

1. Use an AiSDR account on Solo or higher with MCP access. Pay-as-you-go accounts are not eligible.
2. Install the plugin, open the AiSDR connector and sign in to AiSDR through OAuth.
3. On the consent screen, keep **Also allow changes** ticked to run lead searches, spend credits or change
   campaigns, and **Also allow sending replies** to answer leads from the chat. Untick both for read-only access
   to existing campaigns and reports.

The plugin connects to the AiSDR MCP server at `https://api.aisdr.com/mcp`. It includes no credentials.

### Install in Claude Code

```text
/plugin marketplace add aisdrapp/aisdr-plugins
/plugin install aisdr@aisdr-plugins
```

## Try it

- “Use my campaign history to suggest three new audiences and a buying signal for each.”
- “Find ten heads of sales at US software companies hiring their first SDRs. Show me the plan and cost first.”
- “Build an email campaign for those leads. Show me the messages and wait for my approval before launching.”
- “Compare this week’s results with last week’s. Which campaign needs attention, and what should I change?”

## Approvals and credits

- **Review the plan first.** Before a change or a paid action, AiSDR shows what will happen and any credit cost.
  The action runs only after you confirm that plan.
- **Approve the launch separately.** Creating a draft does not start outreach. Once you approve the launch,
  AiSDR schedules messages using the campaign’s sending window and connected senders. An active campaign
  does not mean an email has already been delivered.
- **Confirm each reply.** A reply to a lead is sent only after you see the recipient, the sender and the whole text
  and say yes. Each reply needs its own confirmation.
- **Use existing credits.** Lead searches and enrichment use your company’s MCP credits. Mailbox and domain
  orders use separate infrastructure credits and cannot be undone once confirmed. You cannot purchase
  additional credits in Claude. If the balance is too low, the action stops.

## Skills

| Skill | What it helps you do |
| --- | --- |
| `outreach-ideas` | Choose audiences, buying signals and messaging angles based on your product and past results. |
| `choose-lead-source` | Decide whether to use an existing list, CRM records, social signals or a new search. |
| `find-buyers` | Review a search plan and cost, find prospects and fill in missing work emails or LinkedIn profiles. |
| `conference-to-sequence` | Turn an event’s speakers, sponsors or attendees into outreach drafts or a campaign. |
| `lookalike-won-deals` | Find companies similar to customers you recently won. |
| `campaign-messaging-sections` | Identify which messaging rules affect a step and preview edits before saving. |
| `sending-infrastructure` | Check mailbox health, review domain and mailbox options, and manage orders, warm-up and recovery. |
| `launch-campaign` | Create an inactive draft, preview the sequence and launch after separate approval. |
| `weekly-campaign-review` | Compare two periods and prioritize three improvements. |
| `campaign-review-and-fix` | Diagnose performance problems and compare proposed edits with the current messaging. |
| `relaunch-non-responders` | Reach people who did not reply to past campaigns with a new campaign and a different angle. |
| `monitor-to-campaign` | Turn monitor signals, such as job changes, into a campaign that keeps adding new matches. |
| `import-list` | Bring in your own list or CRM records, fill in missing work emails and build a campaign from it. |
| `inbox-replies` | Review replies that need an answer, draft responses, send them after you confirm the text, and choose whether AI answers replies itself. |

## Your data

AiSDR receives the inputs needed for each tool request, such as audience criteria, campaign IDs, settings and
message text. The connector uses the signed-in user’s workspace permissions and the access granted during sign-in.

Claude can display campaign results, replies, message drafts and business contact details. Lead results can include
a name, job title, employer, company website, city or country, professional profile URL and work email.

**Contact data in Claude.** The AiSDR connector for Claude excludes personal email addresses and phone numbers
from lead results, including chat responses, result cards and CSV downloads. The sources below describe data
available to AiSDR across its platform. For example, a provider may supply phone numbers for use in the AiSDR
app without exposing them through Claude.
Messages are shown as written, so a reply can include contact details its sender put in it, such as a signature.

**Campaign safeguards.** AiSDR automatically recognizes opt-out replies and checks suppression lists before each send.
Customers can enable an unsubscribe link for every email in a campaign. Recipients can also reply directly to the
sender’s named mailbox.

This plugin is for users aged 18 and over. See the [AiSDR privacy policy](https://aisdr.com/privacy/) for details
on MCP data processing and retention.

## Data sources, legal basis and opt-out

### Where the data comes from

AiSDR returns business contact details from licensed third-party B2B data vendors, public professional sources and
customer-provided records:

- Lead and company search: Crustdata, The Swarm, Exa (public web search) and Ocean.io (company lookalikes).
- Work email and business/direct-dial phone numbers: Findymail, FullEnrich, Surfe and Wiza.
- Publicly visible LinkedIn posts and profiles.
- The customer's own CRM lists and uploaded files.

### Business-contact data: lawful basis and roles

AiSDR makes business-contact data (name, job title, company, work email, professional profile URL) available from
third-party data providers, including The Swarm. For sourcing and providing this data, AiSDR acts as an independent
controller and relies on legitimate interests (GDPR/UK GDPR Art. 6(1)(f)) in enabling relevant B2B prospecting, limited
to business-context data. When customers use this data in campaigns, the customer is the controller and AiSDR acts as
its processor under our DPA. Customers rely on their own lawful basis, typically legitimate interests, and obtain
consent where local e-marketing rules require it.

### Privacy requests and removal

Anyone whose business-contact data is available through AiSDR can email **privacy@aisdr.com** to request access,
correction or deletion, or to object to its use for prospecting. Please include the email address or professional
profile concerned so we can identify the relevant records.

We respond without undue delay, normally within one calendar month. If a legally permitted extension is necessary,
we explain the reason and revised deadline within that initial period. Where AiSDR processes data on a customer's
behalf, we coordinate the request with that customer.

More information: https://aisdr.com/privacy/ and https://trust.aisdr.com/.

## Opt-outs in outreach

Every message sent through AiSDR includes an easy way to object. Recipients can stop outreach by replying "stop" or
"unsubscribe", or by using the unsubscribe link when one is included. AiSDR stops further outreach to opted-out
contacts and honors objections through permanent suppression in the sending workspace's suppression list, which
excludes them from that workspace's future campaigns. Customers can add their own do-not-contact emails and domains
with `manage_suppression_lists`.

Suppression prevents outreach; it does not by itself remove the contact from search results or stored records. To
request removal from AiSDR's data, email **privacy@aisdr.com** as described above.

## Disconnect

In AiSDR, go to **Settings → Integrations → Connected AI assistants** and select **Disconnect**.
You can also remove the connector in Claude.

## Troubleshooting

- **Read-only connection:** Reconnect AiSDR and keep **Also allow changes** ticked if you want to run searches or edit campaigns.
- **Insufficient credits:** The action did not run. Ask your workspace admin to check the available balance.
- **Missing tools:** Check your plan and workspace permissions, then reconnect. Contact support if tools are still missing.

## Support and legal

- Support: [help@aisdr.com](mailto:help@aisdr.com) · [Help Center](https://help.aisdr.com/)
- Privacy requests: [privacy@aisdr.com](mailto:privacy@aisdr.com)
- [Privacy policy](https://aisdr.com/privacy/) · [Trust Center](https://trust.aisdr.com/) · [Terms of service](https://aisdr.com/terms/)
