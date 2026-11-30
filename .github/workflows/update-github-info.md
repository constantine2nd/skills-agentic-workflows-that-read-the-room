---
name: update-github-info
description: Refresh the GitHub Info page with practical, sourced updates from GitHub Blog, Changelog, and Awesome Copilot workflows.
intent: Keep Mona's GitHub Info page current with practical, accurate guidance backed by official sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
model-routing: false
engine:
  id: copilot
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "Update GitHub Info: "
    base-branch: main
    reviewers:
      - mona
    draft: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Keep Mona's GitHub Info page useful, practical, and current. Follow these steps:

1. Read `notes/mona-notes.md` and `site/content/github-info.md`.
2. Use the web-fetch tool to read these sources:
   - GitHub Blog: https://github.blog/latest/
   - GitHub Changelog: https://github.blog/changelog/
   - Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/
3. Identify recent, relevant developments and useful workflows that help developers use GitHub more effectively. Verify details against the fetched pages; do not invent facts or include items without a clear practical benefit.
4. Update only `site/content/github-info.md`. Keep summaries short and practical, preserve Mona's editorial angle, and link each new item to its original source.
5. If any required source cannot be fetched, do not make a partial update; report the task as incomplete. If there are no useful new developments or no meaningful file change, call `noop` with a brief reason.
6. When the page has a meaningful update, use the configured `create-pull-request` safe output to open one pull request for Mona to review. Include a concise summary and the source links in the PR description.

Do not write directly to the repository's default branch or use any GitHub write mechanism other than the configured safe output. The pull request may change only `site/content/github-info.md`.
