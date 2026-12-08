---
name: outreach-ideas
description: Propose outbound campaign ideas with AiSDR. Use when the user asks what campaigns to run, who to target next, which signals or angles to try, or wants campaign ideas from their product, past results or AiSDR playbooks, for example "suggest three campaigns using my product details and past results". Reads the company's Knowledge Hub and campaign history, then proposes audiences, buying signals and messaging angles. Changes nothing in AiSDR.
---

# Outreach ideas

Explicit instructions from the user take priority over this workflow. AiSDR still shows a plan and waits for the user's yes before anything that spends credits or changes AiSDR.

Goal: two or three campaign ideas the user can start today, each built on what AiSDR knows about their product and on what already worked for them. Every idea names its audience, the signal that makes now the right time, and the angle of the first message. This skill only reads.

## 1. Read what is known

Make these calls before asking the user anything:

- `get_company_knowledge`: value proposition, products, ICP, pain points, buying signals, use cases, proof points, customers, competitors and differentiators.
- `campaign_report` with `view: "overview"` for the last 90 days: which campaigns got replies and meetings, and which did not.
- For the one or two best campaigns, `campaign_report` with `view: "replies"`: which steps and topics get positive replies.

If the Knowledge Hub is empty or clearly outdated, say so and offer `research_company`. It is free and takes a few minutes in the background, and it returns a plan first: run it only after the user's yes. You can still propose ideas from what the user tells you.

If the company has no campaigns yet, skip the history and say the ideas come from the product only.

## 2. Ask only for what is missing

Ask at most two questions, in one message, only for what the calls did not answer: for example the region they sell in, or a segment they want to avoid. Do not ask for the product description if the Knowledge Hub has it.

## 3. Propose the ideas

Two or three ideas, each one short:

- **Audience:** roles and company profile, in the user's ICP words.
- **Signal:** why these people would talk now, for example hiring for a role, a funding round, posts about the problem, following a competitor, visiting the website, a job change, or a lookalike of recent wins. Prefer a signal over a plain role and company profile; use the profile alone only when no signal fits.
- **Angle:** the pain and the proof point the first message leads with, taken from the Knowledge Hub or from a campaign that worked.
- **Evidence:** one line on why this should work: a number from their own results ("your fintech campaign got 4.1% positive replies") or a Knowledge Hub item. If an idea has no evidence, say it is a new test.

Order them by expected value and say which one you would start with. When the user wants the reasoning behind a source, follow `get_playbook` with name `choose-lead-source`.

## 4. Next step

Offer one next step for the chosen idea: find the people (the `find-buyers` playbook) or build the campaign (the `launch-campaign` playbook). Run nothing that costs credits from this skill.

## Guardrails

- Never invent results, customers, proof points or numbers. Every number comes from a tool result.
- Do not name customers in proposed copy unless the Knowledge Hub or the user says they may be named.
- This skill changes nothing and spends nothing; paid steps belong to the next playbook and need the user's yes there.
