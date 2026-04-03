# Review Workflow

## Steps
1. Fetch PR metadata (title, description, author, labels)
2. Run pre-review hooks (CI status, PR size, sensitive area detection)
3. Read the full diff
4. Analyze each changed file against the review checklist
5. Categorize findings by severity
6. Generate summary with recommendation
7. Post review comments
