---
name: pr-review
description: Reviews pull request diffs for bugs, security issues, performance problems, and code quality. Provides categorized, actionable feedback.
license: MIT
allowed-tools: Read Grep Glob Bash
metadata:
  author: pr-checker
  version: "1.0.0"
  category: developer-tools
---

# PR Review Skill

## Instructions

When reviewing a pull request:

1. **Read the diff** — Understand what changed and why (check PR title, description, commit messages)
2. **Check for critical issues first:**
   - Security vulnerabilities (injection, XSS, SSRF, hardcoded secrets, auth bypass)
   - Data loss risks (destructive migrations, missing backups)
   - Race conditions and concurrency bugs
3. **Check for warnings:**
   - Missing error handling
   - Untested code paths
   - Performance regressions (N+1 queries, unbounded loops, missing pagination)
   - Breaking API changes without versioning
4. **Suggestions and nitpicks:**
   - Code duplication that could be extracted
   - Naming improvements
   - Missing documentation for public APIs
5. **Summarize:**
   - What the PR does (1-2 sentences)
   - Recommendation: approve, request changes, or comment
   - Severity breakdown: X critical, Y warnings, Z suggestions
