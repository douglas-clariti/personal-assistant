---
week: "2026-W50"
date_range: "2026-12-07 to 2026-12-13"
author: "douglas-clariti"
days_covered: 5
days_expected: 5
days_missing: []
tags:
  - project-surf
  - super-bmad
  - superbmad
  - bmad-v7
  - workflow-automation
  - keycloak
  - workos
  - iso-27001
  - pto
  - iam
  - file-uploads
  - devops-access
  - hiring
  - onboarding
  - sprint-planning
  - sentry
  - google-oauth
  - aws-secrets-manager
  - release-process
  - temporal
  - sign-in
  - auth
  - t3-code
  - thread-groups
  - out-of-office
---

# Weekly Rollup — 2026-W50

**2026-12-07 to 2026-12-13** | **5/5 days covered**

## Themes & Focus Areas
- **Keycloak / dev auth rollout**: The pooled-dev Keycloak deploy failed on Tuesday because Douglas's CDIDeveloper role can't use KMS or Secrets Manager. That broke dev and stopped sales-int updates. On Thursday he got Google OAuth client access to register callback URLs (Story 115.21), and Simone agreed to create the service-account secrets. Friday went to a sign-in/MFA fix on dev with Onildo, and it may still be broken.
- **Project Surf uploads & tenant isolation**: PR #6156 restored KMS access for the upload holding bucket. Tenant isolation moved to Shrey's follow-up PR #6162. This surfaced an IAM inline-policy limit of about 27 tenants per pooled cell worker role.
- **Super-BMAD / BMAD v7**: Douglas confirmed that BMAD v7 = Super-BMAD v1.0.0 and framed super-bmad as a product that needs KPIs, tests and labs. He onboarded Marnix and Wilbur, joined the BMAD v7 discussion, and proposed auto-grouping T3 Code Thread Groups through t3-cli. The workflow automation gate stays paused behind the v7 migration.
- **Team management & process**: Douglas reset delivery-velocity expectations with William Veldhuis, held 1:1s with Sam, William and Ryan, and started a Sentry bug-triage process with Timothy, Craig and Aseem. He also set conventions: PRs go through `pr.yaml`, Sentry issues get closed after merge, and workflow readiness updates run async through Temporal.
- **Hiring**: Douglas ran a technical interview with Ahmad Atiya (Senior SWE, went well) and with Adrian Winkler (Senior MLOps), then joined the Adrian Winkler debrief.
- **PTO handoff**: Douglas announced he'd be out from Dec 11. By Friday he was sick, and his calendar now shows out of office Dec 11 – Jan 4.

## Key Accomplishments
- Scoped the holding-bucket fix (PR #6156 now, tenant allowlist + regression test in PR #6162). Dev uploads were unblocked without dropping the isolation rule, and Dipak agreed.
- Got scoped Google Auth Platform access in `clariti-cdi-dev-2026` and confirmed it works. This unblocks the Keycloak Google sign-in callbacks for Story 115.21.
- Handed off the pooled-dev Keycloak secrets through Rpass, and Simone agreed to create them. This gets around his missing Secrets Manager/KMS permission.
- Ran the `record-exception` (copy_exception) release workflow on `release/0.1`, which unblocked Simone's Story 0.54 RDS Proxy staging deploy.
- Resolved the BMAD v7 versioning confusion (v7 = Super-BMAD v1.0.0) in #project-surf-how-we-build.
- Onboarded Wilbur Ferreira (GitHub invite, Super-BMAD session, first Sentry fix merged) and walked Marnix through `/sbmad-setup` and `/sbmad-bump`.
- Set clear delivery-velocity expectations with William Veldhuis. His tasks will be moved into the correct sprint and assigned to him.
- Got a Sentry bug-triage process meeting started with Timothy, Craig and Aseem.
- Completed the technical interview with Ahmad Atiya, which went well, and took part in the Adrian Winkler interview and debrief.
- Introduced T3 Code Thread Groups to the team and helped Eric and Shrey enable it.

## Decisions Made
**Project Surf / infra**
- **Tenant isolation for the holding bucket goes in PR #6162, not PR #6156**: Dev uploads come back now and the isolation rule is still met.
- **Douglas doesn't act as runner for his own dev infra changes**: He holds approval authority. DevOps (Dipak, Simone) handles provisioning.
- **Workflow readiness updates run async via Temporal**: The API commits first, then sends an event, so the response isn't blocked.
- **Fix sign-in on dev the same day rather than roll back**: The team was warned ahead of time.

**Super-BMAD / tooling**
- **Super-bmad is treated as a product**: It needs KPIs, tests and labs, and bmad-customize stays the implementation path.
- **BMAD v7 = Super-BMAD v1.0.0**: This settles the versioning question.
- **The automation gate goes in `project-context` for now**: The SBMAD skills already read it. PRD automation strengthening is deferred because product has no bandwidth, possibly until next year.
- **Super-bmad will auto-group T3 Code threads once Thread Groups leaves Labs**: The group structure (e.g., by skill) still needs agreement.

**Process / team**
- **PRs are opened via `pr.yaml`, not personal accounts**: This keeps the process consistent, since agents were skipping the step.
- **Sentry issues are marked fixed once the fix merges.**
- **William Veldhuis's tasks get re-homed in the correct sprint and assigned to him**: This gives visibility into delivery velocity, with a weekly analysis job planned.
- **Out of office Dec 11 – Jan 4.**

## Open Loops (End of Week)
- Sign-in on the Project Surf dev environment (backoffice.dev.clariticdi.com) may still be broken. Aseem Gupta and Timothy Meyer are waiting for a fix or ETA.
- Whether MFA is mandatory or optional is still open with Onildo Aguiar.
- Thread Groups structure for super-bmad automation is still open (Shrey suggested grouping by skill).
- Simone Giacomel to create the pooled-dev Keycloak secrets and return the ARNs (`enrollmentSecretId`, `credentialsSecretId`). Requested Thursday; the access problem goes back to Tuesday.
- PR #6162 (tenant allowlist + regression test): not confirmed merged. Uploads on develop and sales-int not yet verified.
- IAM inline-policy-limit story (about 27 tenants per pooled worker role): no answer from Dipak or Simone.
- Justin LaBrash's PR: still needs reopening via `pr.yaml`, plus a screenshot of the error.
- Sentry triage process: the meeting outcome still needs to become a defined process.
- ⚠️ **Stale: QA stories waiting on testers**: 109.24 Portal Review & Submit (38d as of Monday), 14.3 Supervisor Records Queue (32d), 113.25 Applicant dashboard (17d). Timothy hasn't confirmed the sprint task removals either.
- ⚠️ **Stale: Keycloak implementation**: carried from W49 (realm decision, architecture doc) and still not running on pooled-dev.

## Carried Into Next Week
Douglas is out of office until Jan 4, so these need an owner or will wait until he's back.
- Finish or hand off the dev sign-in fix, then tell Aseem and Timothy in #project-surf-build.
- Wire the Keycloak secret ARNs into the pooled-dev config, register the DEV redirect URIs on the Google OAuth client, and test Back Office Google sign-in (Story 115.21).
- Merge PR #6162 and verify uploads on develop and sales-int.
- Settle the MFA policy with Onildo, and follow up on his async Temporal readiness implementation.
- Add the automation/workflow question to `project-context` in SBMAD, and add the setup step that cleans up leftover metadata files.
- Move William Veldhuis's tasks into the correct sprint, and set up the weekly velocity-analysis job.
- Submit or confirm the Greenhouse scorecards for Ahmad Atiya and Adrian Winkler.
- Continue the BMAD v7 migration.
- ⚠️ **Not mentioned this week, so status unknown**: W49 carry-overs including the PostgreSQL 18 upgrade (PR #5780), the super-bmad release, #5206 review follow-up PRs, PR #5973, the PR #5848 Bun work, roadmap.yml integration, and the Surf telemetry rework.

## Meetings & Collaboration
- 19 meetings attended (Mon 3, Tue 5, Wed 6, Thu 5, Fri 0). Douglas was also invited Monday to the ISO 27001 / SOC 2 tabletop exercises as Craig Stickel's alternate. He declined Wednesday's End of Sprint Demo, and his OOO block auto-declined Friday's stand-up and CDI session.
- Key collaborators: Dipak Parmar, Simone Giacomel, Onildo Aguiar, Timothy Meyer, Samuel Couture Brochu, Justin LaBrash, Ankit Mittal, William Veldhuis, Ryan Huang, Wilbur Ferreira, Marnix Faes, Craig Stickel, Aseem Gupta, Shrey Kumar

## Data Source Coverage
| Day | Calendar | Gmail | Slack | Drive |
|-----|----------|-------|-------|-------|
| Mon | ✅ | ❌ empty | ✅ | ❌ empty |
| Tue | ✅ | ❌ empty | ✅ | ❌ empty |
| Wed | ✅ | ❌ needs re-auth | ✅ | ❌ not configured |
| Thu | ✅ | ❌ empty | ✅ | ❌ empty |
| Fri | ✅ | ❌ empty | ✅ | ❌ empty |

**Systemic gaps:**
- Gmail returned no data all week, and Wednesday reports the connector needs re-authentication. This is the third week in a row.
- Google Drive returned no data all week because `google_drive.local_path` is empty in config.yaml.
- Every daily was marked `quality: partial`.
- The daily summaries are still pushed to separate `claude/*` branches instead of `main`. This rollup was built from those branches.
