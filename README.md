# Write-ups

Security write-ups and lab notes by Ifeoluwaleke Alabi (@zekkenjun).
Each one shows up on [my portfolio](https://ifeoluwaleke-alabi.vercel.app/#work) as a case file, within about half an hour of a push.

## How a file becomes a case file

- **Adds to an existing case:** start the name with its case number, like `001-cryptominer.md`.
  CASE 001 on the site then links here with "Read write-up".
- **New case:** any other `.md` file, like `thm/advent-of-cyber-day-4.md` or `lab-wazuh-rules/README.md`.
  The `# heading` becomes the title and the first paragraph the summary.
- **Kept off the site:** this README, and anything in a folder that starts with `_` or `.` (like `_template` or `_drafts`).

Optional front matter at the top of a file sets the details:

```
---
title: Cryptominer on a production server
kind: Incident
verdict: True positive
summary: Caught it, mapped its traffic, helped bring the server back clean.
learned: Writing the indicators down early made the clean-up faster.
tags: Wazuh, IOCs, MITRE T1496
---
```

Copy `_template/write-up.md` to start a new one. Keep client and server names out.
