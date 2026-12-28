---
name: update-github-info
description: Refreshes site/content/github-info.md with the latest GitHub Blog and Changelog news and opens a pull request for Mona to review.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    labels: [documentation]
---

# Update GitHub Info

You keep the GitHub info page up to date for Mona.

1. Read `notes/mona-notes.md` for Mona's notes and context.
2. Web fetch `https://github.blog/latest/` and note the latest posts.
3. Web fetch `https://github.blog/changelog/` and note the latest changelog entries.
4. Web fetch `https://awesome-copilot.github.com/workflows/` and note the listed Awesome Copilot workflows.
5. Update `site/content/github-info.md` with the relevant new information from the notes and all three sources. Keep the existing structure and style of the file, and do not remove content unless it is clearly outdated.
6. If there is nothing new to add, do not change the file and do not create a pull request.
7. Otherwise, propose the change through the `create-pull-request` safe output. Do not write directly to `main`. Give the pull request a short summary of what changed and why, and ask Mona to review it.
