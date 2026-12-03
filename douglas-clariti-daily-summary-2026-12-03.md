---
date: "2026-12-03"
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
  - authentication
  - bmad
  - super-bmad
  - component-system
  - soc-2
  - code-review
---

# Daily Summary — Thursday, December 3, 2026

## Summary

A Project Surf day focused on sign-in architecture. Douglas opened a Product/Tech discussion on Keycloak realm design, pushed for input validation in the component system, approved an access PR for SOC-2 hardening, and shared BMAD v7's new planning hierarchy with the team.

- Held "1:1 Ryan - Douglas" with Ryan Huang (organizer) via Google Meet, 11:00–11:45 AM EST (transcript available).
- Was invited to "Project Surf Stand-up" with Timothy Meyer (organizer) and the Surf team, 12:30–1:30 PM EST (transcript available).
- Held "Progress Check-In" with Samuel Couture, Justin Labrash and Ankit Mittal (organizer), 1:30–1:50 PM EST (transcript available).
- Asked Timothy, Dipak, Samuel, Eric and Onildo in #project-surf-build how sign-in should work across Back Office and Portal (options A/B/C for Keycloak realms); the team agreed work and personal accounts stay independent.
- Checked the architecture doc after Samuel Couture's correction and found it allows only one Portal account per email per city; committed to updating it.
- Questioned in a split thread whether one Keycloak realm per environment (prod/sandbox/UAT) is the right model, citing offboarding and cross-app sign-in edge cases, and asked Onildo Aguiar for input.
- Flagged to Karan Kapoor and Timothy Meyer in #project-surf-build that text/email/phone fields have no validation, and proposed input variants with masks (e.g. `Input1.type = "phoneNumber"`) in the component system.
- Approved Dipak Parmar's PR #5983 granting `cdi-control-nonprod-operator` access for Simone Giacomel's story 0.72 (Cloudflare-only origin) in #cdi-compliance.
- Agreed to review Timothy Meyer's PR #5973, which renames "phases" to "steps" in code to stop confusing agents.
- Shared BMAD v7's Program → Initiative → Epic → Story hierarchy (multiple PRDs) in #project-surf-how-we-build; Justin and Timothy responded positively.
- Asked a teammate in #project-surf-build to confirm which roles they needed and assigned the item to them; ran the workflow engine to verify a change Dipak Parmar sent over.

## Decisions & Rationale

- **Work and personal sign-ins stay independent**: Timothy Meyer, Dipak Parmar and Samuel Couture agreed a city employee's Back Office account and personal Portal account must be separate, so offboarding affects only the work account. This matches the current design (email decoupled from account identity).
- **Field validation belongs in the component system**: Validation and input masks for text, email and phone should be built into shared input variants, not handled per field.

## Open Loops

No open loops carried (no previous daily summary within the 10-day lookback).

- **Architecture doc update**: Douglas committed to updating the Surf sign-in rule that allows only one Portal account per email per city.
- **Realm-per-environment question**: Waiting on Onildo Aguiar and Dipak Parmar about whether one Keycloak realm per environment handles cross-app sign-in and offboarding without custom code.
- **PR #5973 review**: Timothy Meyer's "phases" → "steps" rename is waiting on Douglas's review and any architecture impact.
- **Component validation**: Waiting on Karan Kapoor and Timothy Meyer to respond about adding input variants and masks.

## Blockers

No blockers identified.

## Next Steps

- Update the architecture doc's Portal account/email rule and correct the agent's understanding of the sign-in model.
- Review and approve PR #5973 (phases → steps).
- Finish the Keycloak realm discussion (per environment vs. per cell) and record the outcome.
- Plan how to move Surf's current "journeys" onto BMAD v7 epics and initiatives.

## Transcript Source (Cleaned)

I started the day with my 1:1 with Ryan Huang on Google Meet (11:00–11:45), which has Gemini notes attached. I was also on the invite for the Project Surf Stand-up that Timothy Meyer runs (12:30–1:30), then ran my Progress Check-In with Samuel Couture, Justin Labrash and Ankit Mittal (1:30–1:50). Both have Gemini notes.

Early on in #project-surf-build I pointed out to Karan Kapoor and Timothy that our form fields for text, email and phone have no validation. I suggested we build input variants with masks into the component system, so we can just set a type like "phoneNumber". In another thread I asked someone to confirm the roles they were looking for and assigned the item to them. Timothy asked me to review PR #5973, which renames "phases" to "steps" in code because the old name confuses the agents, and I said I'd do it.

After the stand-up I posted a sign-in design question to Timothy, Dipak, Samuel, Eric and Onildo. It covered whether city staff should use one Keycloak sign-in for Back Office and the Portal, with three options. Timothy and Dipak both said work and personal accounts must stay separate. Samuel explained that the current architecture already decouples email from account identity. I checked the doc and found it still allows only one Portal account per email per city, so I'll update it. I split off a thread on Dipak's realm-per-environment suggestion and raised my concerns about cross-app sign-in and offboarding, then pulled Onildo in.

In #project-surf-how-we-build I shared that BMAD v7 supports multiple PRDs through a Program → Initiative → Epic → Story hierarchy, with a preview of the new folder structure. Justin liked it, and Timothy and I agreed that moving off the single PRD won't be easy. In #cdi-compliance I approved Dipak's PR #5983, which gives Simone Giacomel the Pulumi operator access she needs for story 0.72 (Cloudflare as the only allowed CDI origin). I also had short DMs with Dipak (running the workflow engine to check his change), Onildo and Ankit (about sbmad-v7).
