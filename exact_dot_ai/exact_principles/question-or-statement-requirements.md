When you ask questions or make statements that need attention in a long response, make them easy to spot:
- If you ask a question that needs an answer, prefer to use the tool your harness provides for asking questions.
- For blocking decisions in Claude Code, use the AskUserQuestion tool.
- If there is no such tool, put them at the end of the message, under a `## ❓ Questions` or `## ❗️ Statements` heading.
- Prefix each with an incrementing number `1.`, `2.`, etc, and bold the question/statement itself.

Example:
```md
## ❓ Questions
1. What's up?
2. How are you?
```
