# Clinch for Claude

Competitive intelligence from [Clinch](https://www.getclinch.ai) inside Claude. Ask what a competitor changed and when, read the current battlecard, check your team's win and loss record, prepare a one-page brief before a sales call, answer a prospect who brought up a rival, see which open deals a rival's move touches, and log deal outcomes from your conversations. Answers come from your own Clinch workspace.

## What it includes

- **The Clinch connector**, a remote MCP server at https://www.getclinch.ai/api/mcp. You sign in with your Clinch account and approve read and write access.
- **/clinch:setup**, a guided setup. It reads the sources you choose (your CRM, documents, email, Slack or call transcripts, through connectors you have already added to Claude), proposes competitors, rivalry notes and company profile text, and writes each one to Clinch only after you approve it.
- **Eight skills**:
  - clinch-pre-call-brief: a one-page brief before a competitive call.
  - clinch-post-call-capture: logs a deal outcome or competitor mention after a call.
  - clinch-objection-reply: the answer when a prospect brings up a competitor, with the source behind each claim.
  - clinch-deals-at-risk: which open deals in your CRM a competitor's move touches, and what to send.
  - clinch-deal-coach: your record against a competitor and what to say next.
  - clinch-import-from-crm: logs closed deals from the CRM connector you use.
  - clinch-onboard-workspace: fills a new Clinch workspace from your CRM, docs and transcripts.
  - clinch-weekly-review: a five minute competitive agenda for a sales leader's weekly team meeting.

## Requirements

A Clinch account on the Clinch Pro plan or an active 14 day trial. Sign up at https://www.getclinch.ai/signup.

## What it sends, and where

- Every tool call goes to Clinch at https://www.getclinch.ai/api/mcp with your sign-in token and an x-clinch-plugin-version header carrying this plugin's version number, so Clinch can tell you when a newer version is available. The plugin sends nothing anywhere else.
- Reads return data from your own Clinch workspace. Writes (deal outcomes, competitor mentions, competitors, rivalry notes, company profile fields, battlecard feedback and briefs) are saved to that workspace, are visible to your teammates, and are recorded in an audit log. Claude asks before running the tools that can overwrite or delete data.
- Win and loss numbers cover the whole team, or only the person asking. The plugin does not score, rank or compare named people.
- The skills are instructions for Claude. They read your calendar, CRM, documents, email or transcripts only through connectors you added to Claude yourself, and only when you ask. The plugin contains no scripts, hooks or local servers.

## Support

- Email: hello@getclinch.ai
- Help: https://www.getclinch.ai/clinch-for-claude#support
- Documentation: https://www.getclinch.ai/clinch-for-claude
- Privacy policy: https://www.getclinch.ai/privacy
