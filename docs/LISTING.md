# Marketplace listing copy — Deployment Approval Escalation

Submitted December 15, 2026 and still in review as of December 20; the listing is not published yet. **The copy below is corrected; the submitted listing is not.** On December 20 the hosted timer (every fifteen minutes, daily digest check) was proven on a real waiting approval — reminder and escalation on https://github.com/CoolGlasses/approval-escalation/issues/1 — and GitHub refused auto-reject with `403 Resource not accessible by integration`, so auto-reject isn't offered. The submitted listing still advertises optional auto-reject and expiry; editing a listing under review is Robin's decision to make with that result in hand.

- Name: Deployment Approval Escalation
- Short description (no trailing punctuation): "Reminders and escalation for GitHub deployment approvals that wait in silence"
- Primary category: Project management
  - Chosen over "Continuous integration": the buyer is a release /
    platform team managing a people-workflow (who owes a decision),
    and the sibling products already sit in CI. If the listing form
    offers "Deployment tools", that is an equally honest primary —
    decide at submission; do not list under CI just for traffic.
- Secondary category: Continuous integration
- Support URL: https://github.com/CoolGlasses/approval-escalation
- Privacy policy URL: https://github.com/CoolGlasses/approval-escalation/blob/master/PRIVACY.md
- Terms URL: https://github.com/CoolGlasses/approval-escalation/blob/master/TERMS.md
- Contact email (all leads): coacha810@gmail.com
- Free plan: "Free" — $0. Description: "Approval reminders,
  escalation, and a weekly digest for pending GitHub deployment
  approvals."
  Bullets:
  - Reviewer reminders when an approval waits past your threshold
  - Escalation to a fallback team when it waits longer still
  - Weekly digest: approvals waited and median wait

## Intro description

GitHub environment approvals get exactly one notification. After
that, a deployment can sit waiting for days — invisible to everyone
who isn't staring at the run — until GitHub fails it automatically
at 30 days. Deployment Approval Escalation watches every pending
approval across your repositories and gives the wait a lifecycle:
remind the reviewers, escalate to a fallback team, and digest the
week. It can't approve or reject anything itself, and it doesn't
pretend to.

## Detailed description

See README.md in the repository for the full behaviour specification:
the remind and escalate tiers and their defaults (4h / 24h), the
per-repo policy file (`.github/approval-escalation.yml`), the single
tracking issue per repo that reminders and escalations land on, and
the weekly digest issue with approvals waited and median wait. The
hosted timer runs every fifteen minutes with a daily digest check,
and it was proven on a real waiting approval on December 20, 2026:
https://github.com/CoolGlasses/approval-escalation/issues/1. The app
reconciles against the GitHub API on that schedule, so missed
webhooks never lose an approval. Auto-reject isn't offered, because
GitHub refused it for an app with Actions read that isn't a required
reviewer. The free plan is the full reminder and escalation
behaviour.
