---
name: catch-up
description: Catch me up on the current work and surface what needs my attention. Use when the user says "catch me up", "what did I miss", "what needs my attention", or asks for questions they should have been asked earlier.
disable-model-invocation: true
---

Catch me up. Assume I stopped following closely at some point and need to know what changed, what is waiting on me, and what I should have been asked.

## Gather

Check these before writing anything, and skip any that do not apply:

1. This conversation, including earlier summaries.
2. Background work: subagents, board cards, delegated threads, scheduled or running jobs, and their final reports.
3. Repository state: uncommitted changes, unpushed commits, the current branch, and open PRs.
4. Loose ends: things left untested, decisions made without me, assumptions, warnings or errors that went unmentioned, side effects, and promises not yet kept.

Verify claims against the current state instead of repeating what was said earlier. If something cannot be checked, say so.

## Report

Use these sections in this order. Leave out a section that has nothing in it. Put each item in exactly one section.

1. **Needs you:** decisions, approvals, access, or actions only I can take. Give each a recommended answer.
2. **You may have missed:** findings, risks, untested work, and decisions made on my behalf that I may want to revisit.
3. **State:** done, in progress, and not started, in a few lines.

Keep each item to one or two lines and lead with the most important ones. If nothing needs me, say so plainly.

## Questions

Then ask the questions I should have been asked earlier, one at a time, most important first. Give your recommended answer with each. Skip any question the code, the conversation, or a quick check can answer. Stop when the remaining questions would not change anything, and tell me so.
