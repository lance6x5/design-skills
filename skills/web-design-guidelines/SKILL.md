---
name: web-design-guidelines
description: Review UI code for Web Interface Guidelines compliance. Use when asked to "review my UI", "check accessibility", "audit design", "review UX", or "check my site against best practices".
argument-hint: <file-or-pattern>
---

# Web Interface Guidelines

Review the given files against the rules in [references/command.md](references/command.md).

1. Read `references/command.md` in full before every review. Do not fetch rules from the network.
2. Read the files or pattern the user named. If none were given, ask which files to review.
3. Check each file against every rule. Where the rules say `$ARGUMENTS`, use the files the user named.
4. Report findings in the terse `file:line` format that the rules file specifies.

The rules are a pinned snapshot of https://github.com/vercel-labs/web-interface-guidelines (commit 434b7f91364665f2f733b310ec54809bf8f37937, MIT licensed, see `licenses/web-interface-guidelines.LICENSE` in the bundle repo).
