---
name: commit-message
description: Write a conventional commit message for the staged changes. Use when committing.
---

Read `git diff --staged`, then write one conventional commit message:
`<type>(<scope>): <summary>`, summary under 72 characters, imperative mood.
Add a body only when the reason for the change is not obvious from the diff.
