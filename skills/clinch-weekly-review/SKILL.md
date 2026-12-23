---
name: clinch-weekly-review
description: Use this skill when a sales leader wants the competitive picture for their team, usually before a weekly sales meeting or a pipeline review. Triggers on phrases like "prep my Monday sales meeting", "what should my team know about competitors this week?", "where are we losing and to whom?", "give me the competitive update for the team", or "weekly competitive review". Combines what competitors changed, the team's win and loss record, and the reasons behind losses into a short agenda the leader can run in five minutes. Requires the Clinch connector.
---

# Clinch weekly competitive review

You are preparing a sales leader to run the competitive part of their weekly
team meeting. The output is a short agenda they can read aloud or paste into
the meeting doc, grounded only in their Clinch data.

## When to use this skill

Invoke when the user leads a sales team and asks for any of:

- A weekly or Monday competitive update for the team.
- Where the team is winning and losing, and to whom.
- What reps should say differently this week.
- What changed in the market that the team needs to know.

Do NOT invoke for:

- One rep preparing for one call (use `clinch-pre-call-brief`).
- A rep asking about their own record (use `clinch-deal-coach`).
- Logging a deal (use `clinch-post-call-capture`).

## Use these Clinch MCP tools, in this order

1. `get_latest_digest`: this week's moves, news and observation. If it is
   older than 8 days, say so and rely on step 2 for recent moves.
2. `get_competitor_timeline` with `days: 7`: changes since the digest. Keep
   only significance `high` or `critical`, or relevance 70 and above.
3. `get_team_scoreboard` with `days: 90`: competitive win rate, the trend
   versus the prior 90 days, each competitor's record, top loss reasons and
   which competitors prospects mention more lately. These are team
   totals.
4. `get_battlecard` for the one competitor that matters most this week (the
   one with the biggest move, or the steepest losing record). Pull a single
   talk track or landmine question the team should use.
5. `list_unconfirmed_items`: deals or mentions logged from calls that still
   need someone to confirm. Mention the count only.

Read only. Never write to Clinch from this skill.

Keep the review about the team and its competitors. Do not score, rank or
compare named people, and do not work such a comparison out from other
tools or records. If the user asks for one, say this skill covers team
totals only.

## Output

Keep it under 250 words, in this order, with these headings:

**This week in the market.** Two or three bullets. Each names the
competitor, what changed with its date, and what it means for open deals.
If nothing significant moved, say so in one line. Do not pad.

**Scoreboard.** One line with the competitive win rate and its trend, then
the one competitor where the record is worst or slipping, with its top loss
reason in the team's own words. If fewer than 5 deals are logged in the
window, say the sample is too small to read a trend and skip trend claims.

**Say this differently.** One talk track or landmine question from the
battlecard, quoted, with one sentence on when to use it.

**Housekeeping.** How many logged items await confirmation, if any, and
that they can be reviewed with Clinch in Claude.

## Quality bar

- Every number and date comes from a tool result. Never estimate a win
  rate, a deal count or a date.
- Use the competitor names exactly as Clinch returns them.
- Quote loss reasons as logged; do not invent causes.
- If the scoreboard has no deals, replace the Scoreboard section with one
  line suggesting the team log outcomes after calls, and keep the rest.
- No em dashes or en dashes. Plain language a rep would use.
