---
date: "2026-12-08"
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
  - keycloak
  - iam
  - file-uploads
  - super-bmad
  - devops-access
  - hiring
---

# Daily Summary — Tuesday, 2026-12-08

## Summary
- Douglas held a 1:1 with William Veldhuis (Google Meet, 11:00) (transcript available).
- Douglas attended the Project Surf Stand-up hosted by Timothy Meyer (12:30) (transcript available).
- Douglas flagged in #project-surf-build that PR #6156 restores the API/worker KMS access to the upload holding bucket but leaves out the tenant restrictions, and laid out three remediation paths.
- Douglas set the scope for Shrey's follow-up PR #6162 (tenant allowlist on the holding bucket plus a regression test), which Dipak Parmar agreed to.
- Douglas asked Dipak and Simone Giacomel whether to add a story about the IAM inline policy limit (about 27 tenants per pooled cell worker role).
- Douglas met Dipak about GitHub compliance checks (13:10) (transcript available) and ran the Progress Check-In with Samuel Couture, Justin LaBrash and Ankit Mittal (13:30) (transcript available).
- Douglas conducted a technical interview with Craig Stickel for Ahmad Atiya (Senior Software Engineer) (transcript available), told the recruiting group it went well, and started the Greenhouse scorecard.
- Douglas asked Dipak for scoped access (cdi/dev/keycloak/pooled-dev/ secrets and the pooled-dev KMS key) to provision the Keycloak secrets in cdi-nonprod, after the deploy failed with his CDIDeveloper role.
- Douglas told #project-surf-build he is working on the fix for the broken dev deploy, which is blocking updates to the sales-int org.
- Douglas walked Marnix Faes through super-bmad: `/sbmad-setup` (installs tools and wires hooks using the repo-locked version), `/sbmad-bump` for version upgrades, and committed to adding a setup step that removes leftover metadata files.
- Douglas told Justin LaBrash that super-bmad should be treated as a product with KPIs, tests and labs, while still using bmad-customize for the implementation.

## Decisions & Rationale
- **Handle tenant isolation for the holding bucket in follow-up PR #6162 (Shrey), not in PR #6156**: this restores Dev uploads now and still meets the documented isolation rule. Dipak agreed.
- **Super-bmad is treated as a product**: it needs KPIs, tests and labs, and bmad-customize stays the implementation path.
- **Douglas will not act as the runner for his own dev infra changes**: Dipak said this is because Douglas holds approval authority, unlike day-to-day DevOps access (Dipak, Simone).

## Open Loops
- Keycloak secrets access request for cdi-nonprod pooled-dev is still unresolved with Dipak; if access can't be granted, an operator has to provision the three secrets.
- PR #6162 (tenant allowlist + regression test) was not yet merged at end of day.
- Timothy Meyer still saw uploads stuck on scanning; sales-int gets no updates until the dev deploy (Keycloak) is fixed.
- No answer yet on whether to add a story about the IAM inline policy limit (Dipak, Simone).
- The Greenhouse scorecard for Ahmad Atiya was in progress.

## Blockers
- The dev deploy is broken at Keycloak: Douglas's CDIDeveloper role gets "Access to KMS is not allowed" when creating the bootstrap secret, which blocks the pooled-dev rollout and the sales-int updates.

## Next Steps
- Get the Keycloak secrets provisioned (by Douglas with granted access, or by a designated operator), then deliver the dev deploy fix.
- Review and get PR #6162 merged, then verify uploads on develop and sales-int.
- Submit the Greenhouse scorecard for Ahmad Atiya.
- Add the setup step in super-bmad that removes leftover metadata files.
- Follow up on the IAM policy-limit story decision.

## Transcript Source (Cleaned)
I started the day in a 1:1 with William, then joined the Project Surf stand-up. Before that, I helped Marnix with super-bmad, explaining that /sbmad-setup installs the CLIs and wires the hooks using the version locked in the repo, that /sbmad-bump handles version upgrades, and that I'll add a setup step to clean up leftover metadata files. I also told Justin that super-bmad is a product in its own right and needs KPIs, tests and labs, though we'll still use bmad-customize to implement it.

Around midday I raised a concern in #project-surf-build about PR #6156. It restores KMS access to the holding bucket for virus-scanned uploads, but that bucket doesn't have the tenant restrictions the main Files bucket has. I proposed three paths. Shrey offered a follow-up PR (#6162) with a tenant allowlist and a regression test, and Dipak agreed with the scope I laid out. Dipak noted the per-tenant ARN approach caps a pooled cell's worker role at about 27 tenants because of the inline policy limit, so I asked whether we should add a story to address that.

In the afternoon I met Dipak about GitHub compliance checks, ran the Progress Check-In with Sam, Justin and Ankit, and interviewed Ahmad Atiya for the Senior Software Engineer role with Craig. It went well, and I started filling in Greenhouse. Uploads are still stuck for Timothy's sales-int org because the dev deploy is broken at Keycloak. I'm working on the fix, but my CDIDeveloper role can't use KMS to create the bootstrap secret, so I asked Dipak for scoped access. He explained that because I have approval authority I can't be the runner, so the secrets may need to be provisioned by another operator.
