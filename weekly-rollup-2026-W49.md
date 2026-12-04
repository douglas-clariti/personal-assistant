---
week: "2026-W49"
date_range: "2026-11-30 to 2026-12-06"
author: "douglas-clariti"
days_covered: 5
days_expected: 5
days_missing: []
tags:
  - project-surf
  - super-bmad
  - bmad
  - bmad-v7
  - workflow-engine
  - civcheck
  - code-review
  - temporal
  - postgresql
  - roadmap
  - ci
  - bun
  - keycloak
  - authentication
  - steerco
  - hiring
  - telemetry
  - cdi
  - component-system
  - soc-2
  - claude-code
  - hrun
  - sprint-13
  - devops
---

# Weekly Rollup — 2026-W49

**2026-11-30 to 2026-12-06** | **5/5 days covered**

## Themes & Focus Areas
- **Project Surf delivery & CivCheck unblock**: Douglas got the large PR #5206 merged on Monday so CivCheck could proceed. Review fixes were moved to follow-up PRs, and nothing goes to production until CivCheck is tested. On Friday he reproduced and fixed the hrun / Claude-native completion failure that Marnix Faes hit (PR #6012).
- **super-bmad stability & release**: A bug in the new super-bmad version was worked around on Tuesday by temporarily disabling checks. Douglas validated a telemetry harvest fix with Onildo Aguiar and tested install versions 0.3.284 → 0.3.292. Refactor regressions held up the release through midweek. He also pushed back on removing context-artifacts-design.md and sbmad-ui.
- **Keycloak & sign-in architecture**: Douglas volunteered to own the Keycloak setup, synced with Dipak Parmar on Wednesday, and on Thursday opened the realm design discussion (options A/B/C). The team agreed work and personal accounts stay independent. Whether to use one realm per environment is still open. Sprint 13 starts the Keycloak migration, with Douglas in the DevOps squad.
- **BMAD v7 & dev process**: Douglas continued the BMAD v6→v7 migration and shared v7's Program → Initiative → Epic → Story hierarchy, which the team received well. He set up the Surf PRD cleanup for pause week, approved Timothy Meyer's roadmap.yml feature (it still needs super-bmad integration), and agreed to review PR #5973 (phases → steps).
- **CI efficiency & telemetry/cost tracking**: Douglas consolidated the scoped Bun install fix into PR #5848 (~1.6 GiB saved in a local trial). He defended the custom telemetry/cost store over Grafana and PostHog, and is reworking Surf telemetry so the cost numbers match.
- **Hiring & company events**: Douglas ran a Senior Software Engineer interview (Patrick Muller) with Craig Stickel and attended the CDI Build Priority Squad SteerCo and CDI Session 2 ("Live in Months, not Years").

## Key Accomplishments
- Merged project-surf PR #5206, unblocking the CivCheck team's deadline while keeping production gated on CivCheck review.
- Shipped the hrun / Claude-native completion fix in project-surf PR #6012 after reproducing Marnix's failure locally.
- Unblocked #project-surf-build from the new super-bmad version bug with a temporary check bypass.
- Consolidated the scoped CI/Docker Bun install work into one story (PR #5848), with a ~1.6 GiB saving demonstrated locally.
- Got the team to agree that work and personal accounts stay separate, which keeps offboarding to the work account only. Found that the architecture doc's one-Portal-account-per-email-per-city rule needs correcting.
- Proposed building validation and input masks into the component system for text, email and phone fields.
- Approved Dipak's PR #5983 (operator access for SOC-2 story 0.72, Cloudflare-only origin).
- Introduced the BMAD v7 multi-PRD hierarchy to the Surf team and shared the `/bmad-prd` command for the pause-week PRD cleanup.
- Cleaned up the Surf board and handed stories 14.3 and 113.25 to Ryan Huang / William Veldhuis.

## Decisions Made
**Project Surf delivery**
- **Merge PR #5206 before full review**: Too large to review line by line. Merging unblocks CivCheck, and fixes land in smaller follow-up PRs.
- **No production release until CivCheck is tested and reviewed**: Keeps the risk on dev. Craig Stickel wants follow-ups done before the next staging release.
- **Ship the hrun fix via PR #6012**: The failure was reproduced locally and fixed directly.
- **Hand off stories 14.3 and 113.25**: There isn't capacity alongside the super-bmad release and Keycloak work.

**super-bmad & process**
- **Temporarily disable some super-bmad checks**: Unblocks the build team until the root fix lands.
- **Items 17-45 can be removed**: Already cleaned up in Surf PR #1495.
- **Approve roadmap.yml on Surf**: Unblocks Timothy Meyer; it still needs super-bmad integration.
- **Run the Surf PRD cleanup during pause week**: Agreed at SteerCo.

**Keycloak & architecture**
- **Douglas owns Keycloak setup**: It is on the priority list with Samuel Couture Brochu. Implementation was pushed behind the super-bmad release.
- **Work and personal sign-ins stay independent**: Offboarding affects only the work account. This matches the current email-decoupled identity design.
- **Field validation belongs in the component system**: Use shared input variants with masks instead of per-field handling.

**CI & telemetry**
- **One story for scoped Bun installs (PR #5848)**: Each CI job or image installs only the workspaces it needs. The duplicate thread was closed.
- **Keep the custom telemetry/cost store**: Grafana and PostHog can't calculate cost per story or skill, and the store also holds third-party integration data.

## Open Loops (End of Week)
- Marnix Faes's root-cause investigation for `civcheck-web-load-user-from-api`: confirm whether it is still needed after PR #6012, then close the case file.
- Keycloak sync with Onildo Aguiar and Justin LaBrash next week, to check whether Douglas's architecture decisions affect Sprint 13 stories.
- Timothy Meyer to ping Douglas to review the pause-week document. Justin asked for V7 BMAD training before the retro/pause week.

## Carried Into Next Week
- ⚠️ **Stale: PostgreSQL 18 upgrade** (PR #5780; carried from W48 PR #5748), still waiting on Dipak Parmar's Temporal update. Re-test once it merges.
- ⚠️ **Stale: super-bmad release**. It was pending in W48 and still blocked midweek by refactor regressions. The checks disabled Tuesday need re-enabling, and Onildo's telemetry harvest fix (`t3/fix-archive-zip-issue`) needs confirming.
- Follow-up PRs for the #5206 review comments (Marnix Faes), due before the next staging release. Craig's question about broken functionality in the meantime is unanswered.
- Keycloak: settle realm-per-environment vs. per-cell (Onildo, Dipak), update the architecture doc's Portal account/email rule, and start implementation.
- Review PR #5973 (phases → steps).
- Component validation proposal: waiting on Karan Kapoor and Timothy Meyer.
- Proposal to remove context-artifacts-design.md, the manifest.yaml records, sign-offs and sbmad-ui is unresolved and was meant for the daily.
- Start the PR #5848 Bun install work, including rerunning shards 5 and 9 on a standard Linux runner, and fix the Bun install size on CDI.
- Integrate roadmap.yml into super-bmad. Timothy to run `/bmad-create-story` for that work.
- Finish the Surf telemetry rework. SpendHound's OpenAI connection is down and the admin-keys page won't load (with Colin John).
- Share the pair-programming findings from the session with Onildo (the AI bypasses existing CLI commands) in #project-surf-build.
- Plan the move of Surf "journeys" onto BMAD v7 epics and initiatives, and continue the v6→v7 migration.
- Close Sprint 12 QA items before Timothy closes the sprint on Monday.
- Confirm the Greenhouse scorecard for Patrick Muller was submitted.
- Not mentioned this week, so status unknown: the W48 carry-overs (Record claim 503 on REC-2026-0064, template-picker 503, API error-schema rewrite, DEV API remediation / Container Insights, Sentry alert split, Sowmiyaa hiring decision).

## Meetings & Collaboration
- 13 meetings attended (Mon 5, Tue 3, Wed 3, Thu 2, Fri 0). Douglas was also invited to Thursday's stand-up but attendance isn't confirmed. He declined or missed several stand-ups, Tuesday's Progress Check-In, Friday's Sprint Planning and Friday's 1:1 with William.
- Key collaborators: Timothy Meyer, Dipak Parmar, Samuel Couture Brochu, Onildo Aguiar, Marnix Faes, Ankit Mittal, Simone Giacomel, Justin LaBrash, Ryan Huang, Craig Stickel, Karan Kapoor, Colin John

## Data Source Coverage
| Day | Calendar | Gmail | Slack | Drive |
|-----|----------|-------|-------|-------|
| Mon | ✅ | ❌ empty | ✅ | ❌ empty |
| Tue | ✅ | ❌ empty | ✅ | ❌ empty |
| Wed | ✅ | ❌ empty | ✅ | ❌ empty |
| Thu | ✅ | ❌ empty | ✅ | ❌ empty |
| Fri | ✅ | ❌ needs re-auth | ✅ | ❌ not configured |

**Systemic gaps:**
- Gmail returned no data all week; Friday reports the connector needs re-authentication. This is the second week in a row.
- Google Drive returned no data all week because `google_drive.local_path` is empty in config.yaml.
- Every daily was marked `quality: partial`.
- The daily summaries are still pushed to separate `claude/*` branches instead of `main`. This rollup was built from those branches.
