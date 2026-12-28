---
date: "2026-12-28"
weekday: "Monday"
author: "douglas-clariti"
quality: "partial"
sources_used:
  - google_calendar
  - slack
sources_empty:
  - gmail
  - google_drive
open_loops_carried: 0
tags:
  - project-surf
  - clariti-surf-agent
  - github-app
  - out-of-office
  - cdi-iac-shared
---

# Daily Summary — Monday, December 28, 2026

## Summary

- Out of office (Dec 11 – Jan 4); declined "Project Surf Stand-up" (Timothy Meyer, organizer) and my own "Progress Check-In" (transcript not available).
- Replied in #project-surf-build to Wilbur Ferreira's `bun run pr` failure (404 on the `clariti-surf-agent` GitHub app install for project-surf), explaining the app only has access to cdi-iac-shared.
- Advised the team to avoid app updates or changes unless absolutely necessary until everyone is back, and noted I updated the clariti-surf-agent app.

## Decisions & Rationale

- **Avoid non-essential app updates until the team returns**: clariti-surf-agent currently only has access to cdi-iac-shared, so changes risk further breakage.

## Open Loops

- clariti-surf-agent GitHub app not installed on clariti-labs/project-surf, so `bun run pr` fails for the team; awaiting a GitHub org owner (Samuel CB, on vacation) to approve/restore access.

## Blockers

- `bun run pr` fails for the Project Surf team (404 on app installation) until the app is re-enabled on the project-surf repo.

## Next Steps

- Follow up on whether the clariti-surf-agent app access to project-surf is restored.

## Transcript Source (Cleaned)

I'm out of office, so I skipped the Project Surf stand-up and my Progress Check-In. I did jump into #project-surf-build after Wilbur Ferreira reported that `bun run pr` was failing for everyone. I pointed out that the team seemed to be using clariti-surf-agent, which only has access to cdi-iac-shared, and asked everyone to avoid app updates or changes unless absolutely necessary until the team is back. I also noted that I had updated the clariti-surf-agent app.
