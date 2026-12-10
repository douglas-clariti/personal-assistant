---
date: "2026-12-10"
weekday: "Thursday"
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
  - sentry
  - google-oauth
  - aws-secrets-manager
  - release-process
  - temporal
---

# Daily Summary — Thursday, 2026-12-10

## Summary
- Douglas held a 1:1 with Ryan Huang on Google Meet (transcript available).
- Douglas attended "Sentry Bugs - Process" with Timothy Meyer, Craig Stickel and Aseem Gupta, a meeting set up after he raised the need for a process to handle incoming Sentry bugs (transcript available).
- Douglas attended the Project Surf Stand-up, ran his "Progress Check-In" with Samuel Couture, Justin LaBrash and Ankit Mittal, and joined the "Adrian Winkler Debrief" with Marnix Faes and Samiha Nusrat (stand-up transcript available; check-in and debrief transcript not available).
- In #project-surf-build, Douglas asked Dipak Parmar for scoped access to Google Auth Platform → Clients in `clariti-cdi-dev-2026` so he could register the local and pooled DEV Keycloak callback URLs for Story 115.21; Dipak granted it and Douglas confirmed it works.
- In #project-surf-build, Douglas ran the two `record-exception` release workflow commands (copy_exception) on `release/0.1` for Simone Giacomel's Story 0.54 RDS Proxy staging deploy.
- In #team-devops, Douglas asked Simone Giacomel or Dipak Parmar to create the pooled-dev Keycloak service-account secrets (tenant-enrollment and tenant-management) in AWS Secrets Manager, since he has no Secrets Manager/KMS create permission; the secret values were shared via Rpass ("Setup Keycloak Service Account") and Simone agreed to run it and return the ARNs.
- In a DM with Onildo Aguiar, Douglas defined the expected flow for workflow readiness: the API publishes the workflow or updates the database, then sends an event to Temporal to update readiness asynchronously so the API response isn't blocked.
- In a DM with Justin LaBrash, Douglas told him to have his PR closed and reopened through `pr.yaml` rather than his user account (agents sometimes skip this step), and asked for a screenshot of the error he was seeing.
- In a DM with Wilbur Ferreira, Douglas reviewed a fix and told him to approve and merge it, mark the Sentry issue as fixed, add a ✅ to the thread, and use both available AI coding tools (including Codex via Colin).
- Douglas asked Claude in #project-surf-build to restart an investigation, and shared the DEV Keycloak admin console link with Onildo Aguiar.

## Decisions & Rationale
- **Workflow readiness updates run asynchronously via Temporal**: Publish Workflow / Update Record Type and similar APIs commit first, then send an event so readiness recalculation doesn't block the API response.
- **PRs must be opened via `pr.yaml`, not personal accounts**: keeps the PR process consistent; agents have been skipping this step.
- **Sentry fixes are closed out in Sentry once merged**: Wilbur to mark the issue fixed after approval and merge.

## Open Loops
- Simone Giacomel to create the two pooled-dev Keycloak secrets in AWS Secrets Manager and send Douglas the ARNs (`enrollmentSecretId`, `credentialsSecretId`).
- Justin LaBrash's PR: waiting on it being reopened via `pr.yaml` and a screenshot of the error.
- Outcome of the "Sentry Bugs - Process" meeting needs to be turned into a defined triage process (see Gemini notes).

## Blockers
- Douglas lacks permission to create secrets in AWS Secrets Manager/KMS for the `cdi-nonprod` account, which blocks him from finishing the Keycloak service-account setup himself.

## Next Steps
- Register the local and pooled DEV Keycloak redirect URIs on the Google OAuth client and test Google sign-in for Back Office (Story 115.21).
- Wire the Keycloak secret ARNs into the pooled-dev config once Simone provides them.
- Review the Gemini notes from the Sentry process meeting and follow up on agreed actions.
- Follow up with Onildo Aguiar on implementing the async Temporal readiness flow.

## Transcript Source (Cleaned)
I started the day sorting out access for the Keycloak Google sign-in work on Project Surf. I asked Dipak for scoped access to the OAuth clients in the clariti-cdi-dev-2026 Google Cloud project so I could register the local and pooled DEV callback URLs for Story 115.21; he granted it after I sent a screenshot, and it's working now. I also shared the DEV Keycloak admin console with Onildo.

Mid-morning I had my 1:1 with Ryan, then the Sentry bugs process meeting with Timothy, Craig and Aseem, which came out of my raising that we need a process for the Sentry bugs coming in. After that I attended the Project Surf stand-up, ran my Progress Check-In with Samuel, Justin and Ankit, and in the afternoon joined the Adrian Winkler debrief with Marnix and Samiha.

Between meetings I helped teammates. I told Justin to get his PR reopened through pr.yaml instead of his own account, and asked for a screenshot of his error. I walked Wilbur through approving and merging his fix, marking the Sentry issue as fixed, and using both AI coding tools. With Onildo I laid out how workflow readiness should work: the API makes the change, then sends an event to Temporal to update readiness asynchronously so it doesn't block the response.

In #project-surf-build I ran the two copy_exception release workflow commands on release/0.1 for Simone's RDS Proxy staging deploy. In the afternoon I asked Simone and Dipak in #team-devops to create the pooled-dev Keycloak service-account secrets in AWS Secrets Manager, because I don't have permission there. I shared the values through Rpass, and Simone said she'll run it and send me the ARNs.
