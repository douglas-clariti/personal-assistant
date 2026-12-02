---
date: "2026-12-02"
weekday: "Wednesday"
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
  - super-bmad
  - keycloak
  - telemetry
  - cdi
  - postgresql
  - bmad-v7
---

# Daily Summary — Wednesday, 2026-12-02

## Summary
- Douglas held a Keycloak sync with Dipak Parmar (Google Meet, organizer) to review Keycloak ahead of implementation (transcript available).
- Douglas attended "Session 2: Live in Months, not Years" from the Four Weeks of CDI series on faster customer go-lives (transcript available).
- Douglas posted an async stand-up update in #project-surf-build covering Keycloak review, the super-bmad release, the BMAD v6→v7 migration, the PostgreSQL 18 upgrade and the Bun install size issue on CDI; the Project Surf Stand-up was on the calendar, but he said he could not join (transcript available).
- Douglas ran the Progress Check-In with Samuel Couture, Justin Labrash and Ankit Mittal (organizer, transcript not available).
- Douglas cleaned up his Project Surf board, moved and tested technical QA items, and asked Ryan Huang or William Veldhuis in #project-surf-build to take over stories 14.3 (Supervisor Records Queue view) and 113.25 (Portal applicant dashboard).
- Douglas shared Surf PR #1495 (removal of obsolete design bundles) with Ankit Mittal in #pod-superbmad and confirmed that items 17-45 can be removed because he had already cleaned up the project.
- Douglas pushed back in #pod-superbmad on a request that would remove context-artifacts-design.md, its manifest.yaml records, the sign-offs and sbmad-ui, and suggested discussing it at the daily.
- Douglas asked to push a #pod-superbmad item to later today.
- Douglas explained in #team-devops that he had already evaluated Grafana and PostHog before building a custom store, because story/skill cost calculation and third-party integrations require a custom hook beyond telemetry.
- Douglas told Colin John (DM) that he is reworking Project Surf telemetry to match the cost numbers, and reported that the OpenAI connection in SpendHound is down and the admin-keys page loads indefinitely.
- Douglas was listed as optional on "CDI - All Modules Overlap" (Timothy Meyer), a kickoff on how CDI modules fit together (transcript not available).

## Decisions & Rationale
- **Hand off stories 14.3 and 113.25 to Ryan Huang / William Veldhuis**: Douglas does not expect to have time to close them alongside the super-bmad release and Keycloak work.
- **Keep the custom telemetry/cost store instead of Grafana or PostHog**: Those tools can't calculate cost per story/skill and the store also covers third-party integration data, not just telemetry.
- **Items 17-45 in the super-bmad thread can be removed**: Douglas had already done the matching cleanup in the project (see Surf PR #1495).
- **Push back the Keycloak implementation start**: Likely tomorrow; finishing the super-bmad release comes first.

## Open Loops
- PostgreSQL 18 upgrade is waiting on Dipak Parmar to finish the Temporal update.
- The proposal to remove context-artifacts-design.md, its manifest.yaml records, the sign-offs and sbmad-ui is still unresolved; Douglas wants to discuss it at the daily.
- SpendHound's OpenAI integration is down and the OpenAI admin API key may not be available to the team (with Colin John).
- Stories 14.3 and 113.25 need Ryan Huang or William Veldhuis to confirm they will take them.
- Douglas still needs to read the remaining super-bmad stories Ankit Mittal flagged.

## Blockers
- PostgreSQL 18 upgrade is blocked on the Temporal update (Dipak Parmar).
- Recent refactors broke parts of the new super-bmad version, which is holding up its final tests and release.

## Next Steps
- Finish the super-bmad release and fix the issues introduced by the recent refactors.
- Resolve the findings from the pair-programming session with Onildo Aguiar (the AI was bypassing existing CLI commands and rebuilding them, which adds work and agent cost) and share the full details in #project-surf-build.
- Start the Keycloak implementation (likely tomorrow).
- Continue the BMAD v6 → v7 migration.
- Fix the Bun installation size issue on project CDI.
- Finish the Project Surf telemetry rework so cost numbers match.

## Transcript Source (Cleaned)
I started the day with a Keycloak sync with Dipak to review it before implementing; Gemini notes are attached. At noon I joined Session 2 of the Four Weeks of CDI series, "Live in Months, not Years," about getting customers live faster. I couldn't make the Project Surf daily, so I posted my update in #project-surf-build: Keycloak review, final tests on the new super-bmad version after some refactors caused issues, the BMAD v6→v7 migration, findings from my pairing with Onildo where the AI bypasses existing CLI commands, the PostgreSQL 18 upgrade that's still waiting on Dipak's Temporal update, and the Bun install size issue on CDI. My priorities are the super-bmad release and the Onildo findings, with Keycloak implementation probably starting tomorrow.

I cleaned up my Surf board and asked Ryan or William to pick up stories 14.3 and 113.25, since I won't have time to close them. In #pod-superbmad I pointed Ankit to Surf PR #1495, which removed the obsolete design bundles, and told him 17-45 can go. I pushed back on a request that would delete context-artifacts-design.md, its manifest records, the sign-offs and sbmad-ui, and suggested we talk about it at the daily.

On telemetry, I told the #team-devops thread I'd already tested Grafana and PostHog before building our own store, because they can't do story/skill cost and we also store third-party integration data. I DMed Colin that I'm reworking Project Surf telemetry to match the numbers and that SpendHound's OpenAI connection is out and the admin-keys page won't load. I ran the Progress Check-In with Samuel, Justin and Ankit, and was optional on Timothy's "CDI - All Modules Overlap" kickoff at 4 PM.
