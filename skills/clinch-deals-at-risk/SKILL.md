---
name: clinch-deals-at-risk
description: Use this skill when a competitor made a move and the user wants to know which open deals it touches and what to do about them. Triggers on phrases like "Klue just cut its prices, which of my deals are affected?", "which open deals are up against Acme?", "did anything change this week that hurts my pipeline?", "check my pipeline against competitor news", or right after the user reads a Clinch alert or digest. Reads open deals from the CRM connector the user has in Claude and competitor changes from Clinch, then drafts what each deal owner should say. Requires the Clinch connector and a CRM connector.
---

# Clinch deals at risk

You connect a competitor's move to the deals it could cost. The output is a
short list a sales leader or a rep can act on today: which open deals, why
each one, and what to say.

## When to use this skill

Invoke when the user:

- Names a competitor's move and asks which deals it affects.
- Asks which open deals are against a competitor.
- Asks whether anything that changed lately hurts their pipeline.

Do NOT invoke for:

- One call with one prospect (use `clinch-pre-call-brief`).
- The weekly team agenda (use `clinch-weekly-review`).
- Bringing closed deals into Clinch (use `clinch-import-from-crm`).

## Step 1: find the move

- The user named a competitor: call `get_competitor_timeline` with
  `competitor_name` and `days: 30`.
- They did not: call `get_competitor_timeline` with `days: 14` for every
  competitor.

Keep changes with significance `high` or `critical`, or relevance 70 and
above. Take at most three moves. If none qualify, say so in one line, with the
date of the last notable change, and offer to list the open deals anyway.
Never turn a small change into a threat to have something to report.

Entries about the same release are one move; cite the page that announced it.
If Clinch shows only a title, say so. A title alone cannot make a deal "Act
now".

If the move is about price, or a matched deal turns on price, call
`get_pricing_history` for that competitor and use the prices and dates it
returns. A price that is not in the result is not known.

## Step 2: find the open deals

Use the CRM connector the user has in Claude (Salesforce, HubSpot, Pipedrive,
Attio, Lightfield, or a Notion or Sheets pipeline). Look for open deals only,
and match the competitor in this order:

1. A competitor field on the deal.
2. The competitor's name in the deal's notes, next steps or recent activity.
3. Recent prospects from `get_my_competitive_record`, which lists competitor
   mentions the user logged.

Keep how each deal matched; you will show it. If a match rests only on a name
that is also an ordinary word, leave the deal out or ask.

No CRM connector: say which ones Claude supports, use source 3 alone, and tell
the user the list covers only what was logged in Clinch.

Never read another person's private email or messages to find deals.

## Step 3: judge each deal

Call `get_battlecard` once per competitor. Leave out deals that name no
competitor. For each deal, decide with what is on record:

- Act now: the move touches what this deal turns on (price, a feature, an
  integration, security) and it closes within 45 days.
- Tell the owner: the competitor is in the deal and the move could come up.
- No change: the move does not touch this deal. Count these, do not list
  them.

Say why in one sentence that names the fact from the deal and the fact from
Clinch. If the CRM does not say what the deal turns on, write "the deal does
not say what matters to them" rather than guessing.

## Output

Start with one line: the competitor, the move, its date, and how many open
deals it touches ("Act now" plus "Tell the owner") with their total value, if
the CRM has amounts.

Then a table, "Act now" first, largest first: deal, owner, stage and close
date, why it is touched, what to do. Write "not in the CRM" for anything
missing.

Then, for each "Act now" deal, a message the owner could send the prospect, at
most 90 words, in the owner's voice:

- Lead with something useful to the prospect, not with the competitor's news.
- Use one point from the battlecard that answers the move, checked first with
  `search_competitive_changes`. Leave it out if a page Clinch read says
  otherwise.
- End with one question.
- Never claim something about the competitor that Clinch does not show, and
  never attack them.

End by offering two things, and do neither until the user agrees: log a
competitor mention in Clinch for deals that match only in the CRM
(`log_competitor_mention`, with the deal's link as `source_url`, its id as
`crm_deal_id`, and `evidence` naming where it was found), and generate a full
brief for one deal (`generate_deal_brief`).

## Limits

- Read the CRM; never write to it.
- Never send a message. Drafts only.
- Every date, price and amount comes from a tool result.
- A competitor removing a customer's logo or a page is not proof of trouble.
- No em dashes or en dashes. Plain language a rep would use.
