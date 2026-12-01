---
date: "2026-12-01"
weekday: "Tuesday"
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
  - ci
  - bun
  - keycloak
  - steerco
  - hiring
  - telemetry
---

# Daily Summary — Tuesday, December 1, 2026

## Summary

A bug-heavy day on super-bmad with a full afternoon of meetings. Unblocked the Project Surf build team from a new super-bmad version bug, proposed taking on the scoped Bun dependency-install fix and the Keycloak setup, shared the PRD cleanup command for pause week, and ran a Senior Software Engineer technical interview with Craig Stickel.

- Attended Project Surf Stand-up (organizer: Timothy Meyer), 12:30–1:30 PM EST (transcript available).
- Attended CDI Build Priority Squad SteerCo (organizer: Aman Bhalla), 2:00–3:00 PM EST (transcript available).
- Conducted a technical interview with Craig Stickel for the Senior Software Engineer role (candidate Patrick Muller), 3:00–4:00 PM EST (transcript not available).
- Declined own recurring "Progress Check-In" (1:30 PM) with Samuel Couture, Justin Labrash and Ankit Mittal due to the bug/meeting load.
- Posted in #project-surf-build a single story (PR #5848) to scope CI/Docker Bun installs per workspace, citing ~1.6 GiB savings in a local Back Office trial, and offered to own it.
- Suggested to Marnix Faes using `turbo prune` / `bun install --filter` for scoped installs and agreed to close the duplicate thread since PR #5848 covers it.
- Unblocked #project-surf-build from the new super-bmad version bug by temporarily disabling some checks, and asked Simone Giacomel to rebase/merge `origin/develop` to verify.
- Sent Onildo Aguiar a read-only replay procedure to validate the super-bmad telemetry harvest fix on branch `t3/fix-archive-zip-issue`, plus the `super-bmad#0.3.292` install command.
- Shared in #project-surf-build the `/bmad-prd` Update command to clean up the Project Surf PRD during pause week (as agreed at SteerCo) and asked Timothy Meyer to run it.
- Asked Dipak Parmar and Simone Giacomel in #team-devops whether they had concerns with him taking on Keycloak setup (after prioritizing with Samuel Couture Brochu) and sent a connect invitation.
- Asked Timothy Meyer to fix merge conflicts on the remaining open PR in their DM thread.
- Shared feedback with Craig Stickel after the interview that the candidate struggled to structure answers in STAR format (Situation, Task, Action, Result).
- Deferred a conversation with Ankit Mittal to tomorrow due to bugs and meetings.

## Decisions & Rationale

- **Temporarily disable some super-bmad checks**: Unblock the Project Surf build team from the new-version bug until a proper fix lands.
- **Consolidate the dependency-install fix into one story (PR #5848)**: Each CI job / Docker image installs only the workspaces it needs from the shared Bun lockfile, saving disk space; duplicate thread with Marnix Faes closed.
- **Volunteer to own Keycloak setup**: Keycloak is on the priority list discussed with Samuel Couture Brochu; pending no objection from DevOps.
- **Run Project Surf PRD cleanup during pause week**: Agreed in SteerCo; command shared in #project-surf-build so it isn't forgotten.

## Open Loops

- Simone Giacomel to confirm the build works after rebasing/merging `origin/develop` with checks disabled.
- Onildo Aguiar to report replay results (installed vs fixed) for the super-bmad telemetry harvest fix and whether `sbmad setup test --execute` passes.
- Dipak Parmar / Simone Giacomel response on Keycloak ownership in #team-devops.
- Team feedback on taking PR #5848 (Dipak Parmar, Simone Giacomel, Marnix Faes).
- Timothy Meyer to fix merge conflicts on the pending PR and confirm running the PRD cleanup during pause week.
- Interview scorecard for Patrick Muller to be submitted in Greenhouse (not confirmed in sources).

## Blockers

- Bug in the new super-bmad version under Claude (checks temporarily disabled as a workaround; root fix outstanding).
- super-bmad telemetry harvest failing with "occurrence token windows do not reconcile; refusing duplicate identity" until the `t3/fix-archive-zip-issue` fix is verified.

## Next Steps

- Fix the underlying super-bmad bug and re-enable the disabled checks.
- Review the telemetry replay results and merge `t3/fix-archive-zip-issue` if fixed shows 0 failures.
- Start the scoped Bun install work in PR #5848, including rerunning shards 5 and 9 on a standard Linux runner.
- Connect with DevOps and start Keycloak setup once agreed.
- Talk with Ankit Mittal tomorrow.

## Transcript Source (Cleaned)

Today I spent most of the morning fighting a bug in the new super-bmad version. I unblocked the Project Surf build team by temporarily disabling some checks and asked Simone to rebase onto develop to confirm it works. I also sent Onildo a careful read-only replay procedure to validate the telemetry harvest fix on the `t3/fix-archive-zip-issue` branch, along with the install command for super-bmad 0.3.292.

On CI, I wrapped up the dependency-install fix into a single story, PR #5848, so each CI job and Docker image installs only the workspace dependencies it needs from the shared Bun lockfile — a local Back Office trial saved about 1.6 GiB. I pointed Marnix to `turbo prune` and `bun install --filter`, and we closed the duplicate thread. After talking priorities with Samuel, I also offered to take on the Keycloak setup and asked Dipak and Simone in #team-devops if they had concerns.

In the afternoon I attended the Project Surf stand-up and the CDI Build Priority Squad SteerCo. Following SteerCo, I posted the `/bmad-prd` command for cleaning up the Surf PRD during pause week and asked Tim to run it. I skipped my own Progress Check-In and pushed a chat with Ankit to tomorrow because of the bug load. I closed the day interviewing a Senior Software Engineer candidate with Craig, and shared afterwards that the candidate had trouble structuring answers in the STAR format.
