---
date: "2026-12-11"
weekday: "Friday"
author: "douglas-clariti"
quality: "partial"
sources_used:
  - slack
  - google_calendar
sources_empty:
  - gmail
  - google_drive
open_loops_carried: 0
tags:
  - project-surf
  - sign-in
  - auth
  - t3-code
  - thread-groups
  - super-bmad
  - out-of-office
---

# Daily Summary — Friday, 2026-12-11

## Summary
- Douglas added an "Out of office" block to Google Calendar from Dec 11 to Jan 4. That auto-declined today's "Session 3: Always Getting Better" (CDI series) and "Project Surf Stand-up" (transcript not available).
- Douglas warned #project-surf-build that sign-in might temporarily break while he worked on an auth change. Aseem Gupta and Timothy Meyer asked for an ETA; Douglas said he was trying to fix it today but each change takes time to deploy to dev and test.
- In a Slack DM and huddle, Douglas debugged the sign-in/MFA issue on backoffice.dev.clariticdi.com with Onildo Aguiar. They discussed whether MFA should be optional and confirmed some items were fixed and posted in the channel.
- Douglas announced T3 Code's new feature-flagged "Thread Groups" feature in #project-surf-how-we-build and showed teammates (Eric McClelland, Shrey Kumar) how to enable and use it.
- Douglas proposed having super-bmad auto-group threads once Thread Groups leaves Labs, since t3-cli already has access. Shrey suggested grouping threads by the skill that runs them.
- Douglas replied to Ryan Huang's request to open side chats on subagents, saying he thinks it shipped in the last T3 Code release.
- In a group DM (Colin John, Craig Stickel, Samuel Couture Brochu, Wilbur Ferreira), Douglas reminded the team to use the free weekly ChatGPT allowance to make the most of token usage.
- Douglas told Dipak Parmar he was unwell (fever and headache).

## Decisions & Rationale
- **Go out of office from Dec 11 to Jan 4**: Douglas blocked the calendar, which auto-declined today's meetings (reason not stated; he mentioned being sick).
- **Fix sign-in on dev the same day**: Douglas warned the team ahead of time and kept iterating on dev instead of rolling back.
- **Have super-bmad group T3 Code threads automatically once Thread Groups leaves Labs**: t3-cli already has access, and the team needs to agree on a group structure (for example, by skill).

## Open Loops
- Sign-in on the Project Surf dev environment (backoffice.dev.clariticdi.com) may still be broken. Aseem Gupta asked to be told once it's fixed, and Timothy Meyer is waiting on an ETA.
- Whether MFA should be mandatory or optional is still open with Onildo Aguiar.
- The team still needs to agree on a Thread Groups group structure (Shrey suggested grouping by skill) before super-bmad can automate it.

## Blockers
- Each sign-in/auth fix has to be deployed to dev before it can be tested, which slows iteration.

## Next Steps
- Finish and confirm the sign-in fix on dev, then tell Aseem Gupta and Timothy Meyer in #project-surf-build, or hand it off before the out-of-office period.
- Settle with Onildo Aguiar whether MFA is mandatory or optional.
- Propose a Thread Groups structure for super-bmad automation once the feature leaves Labs.

## Transcript Source (Cleaned)
Today I was feeling pretty rough with a fever and headache, and I set myself out of office on the calendar from today through January 4th. That declined both the CDI "Always Getting Better" session and the Project Surf stand-up. Even so, I spent the day on the Project Surf sign-in work. I warned the team in #project-surf-build that sign-in might break for a while because I was changing things. Aseem and Tim asked when it would be back, and I explained that every change has to go to dev before I can test it. I worked through it with Onildo over DM and a huddle on the dev backoffice, including whether MFA should be optional.

On the tooling side, I shared in #project-surf-how-we-build that T3 Code has a new Thread Groups feature behind a feature flag and helped Eric and Shrey enable it. I suggested that once it leaves Labs, super-bmad could group threads automatically through t3-cli, and Shrey suggested grouping by skill. I also told Ryan I think side chats on subagents shipped in the latest release. Finally, I reminded a few teammates to use our free weekly ChatGPT allowance.
