---
description: Review code changes, then commit codes if user agree
---

Perform a comprehensive code review using subagents for key areas and commit codes:

- code-reviewer
- git-commit-summarizer

Instruct code-reviewer to only provide noteworthy feedback. 

Provide feedback using inline comments for specific issues.
Use top-level comments for general observations or praise.
Keep feedback concise.

Then ask user if code changes can be committed using agent git-commit-summarizer

---
