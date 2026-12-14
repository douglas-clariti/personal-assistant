---
date: "2026-12-14"
weekday: "Monday"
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
  - keycloak
  - project-surf
  - epic-115
  - cdi
  - bmad
  - out-of-office
---

# Daily Summary — Monday, 2026-12-14

## Summary
- Douglas was out of office (OOO block Dec 11 – Jan 4) and Google Calendar auto-declined the CDI Retro (Timothy Meyer) and his own Progress Check-In (transcript not available).
- Douglas told Justin L., Timothy M. and Onildo Aguiar in #project-surf-build to finish the remaining Epic 115 Keycloak stories rather than build workarounds, naming Story 115.29 (Back Office temporary password handoff) as the one to put in place.
- Douglas suggested the team ask Claude or Codex which stories must be completed to get what they need, and to create new stories if something is missing.
- Douglas privately told Onildo Aguiar in a Slack DM to finish 115.29 first, flagged that all SSO/Google SSO accounts should be working, and said native accounts still need work.
- Douglas told Onildo in the same DM that he had already created a story to remove his temporary DEV Google auth workaround once Epic 115 finishes.
- Douglas asked Colin John in a Slack DM for help starting studies on BMAD v7, sharing two earlier DM threads with Samuel Couture Brochu as context.
- Douglas replied in a DM with Samuel Couture Brochu, who had shared a link, that it was "just what we discussed".

## Decisions & Rationale
- **Prioritize Story 115.29 over Keycloak migration workarounds**: Douglas judged that finishing the remaining stories would take about as long as workarounds and would be done the right way; Onildo later confirmed 115.29 is the team's priority for native account provisioning.

## Open Loops
- Epic 115 Keycloak work on pooled DEV is in progress under Onildo: 115.29 (native account temporary password handoff), 115.12 (Portal registration/migration), 115.11 (blocked on email gateway stories 11.36–11.38, with 11.36 awaiting DevOps review by Dipak Parmar).
- 41 native DEV accounts have no Keycloak binding, and 10 Google SSO accounts have no matching identity (per Onildo's update in the thread).
- The `platform_admin` role-rank issue in Back Office reported by Aseem Gupta (Story 2.73 QA blocked) is not yet confirmed resolved.
- The BMAD v7 study request to Colin John is waiting on his reply.

## Blockers
- None for Douglas (out of office); the team's email-dependent Keycloak stories are blocked on the SMTP/SES gateway.

## Next Steps
- Douglas will follow up with Colin John on BMAD v7 studies.
- Douglas will review Epic 115 progress (115.29, 115.12, 115.24 realm-topology discussion with Samuel) on returning from vacation.

## Transcript Source (Cleaned)
I'm officially out of office until early January, so Calendar auto-declined today's CDI Retro and my Progress Check-In. I still checked in on Slack. In the #project-surf-build Keycloak thread, the team was working on moving everyone's DEV accounts to Keycloak. I told Justin, Timothy and Onildo to finish the remaining stories instead of chasing workarounds, especially 115.29. I also told them to ask Claude or Codex which stories are needed, and to create new ones if anything is missing. In a DM with Onildo, I explained the same thing in Portuguese. I said Google SSO accounts should all be working, native accounts still need work, and I already created the story to remove my DEV workaround once Epic 115 is done. Separately, I asked Colin John to help me start studying BMAD v7, sharing my earlier discussion with Sam as context.
