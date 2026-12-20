# Deployment Approval Escalation — Terms of Service

_Last updated: December 20, 2026_

## The service

Deployment Approval Escalation is a GitHub App that watches pending
deployment approvals in repositories where it is installed. It reminds
required reviewers after a configurable wait, escalates to configured
fallback mentions after a longer wait, and publishes a weekly digest
issue. It doesn't approve or reject deployments.

## Behaviour you are opting into

Installing the App is your decision that this behaviour fits your
repository. In particular:

- Reminders and escalations are comments on a single tracking issue
  the App maintains in the repository, @mentioning the people and
  teams named by the run's required reviewers and by your policy.
- Each tier fires at most once per pending deployment.
- **Auto-reject isn't offered.** GitHub refused the review when we
  tested it on December 20, 2026, because the App holds Actions read
  and isn't a required reviewer. If a policy file sets
  `auto_reject_after_hours` anyway, the App ignores that line and runs
  reminders and escalations normally; the tracking issue notes it.
- The App never approves or rejects a deployment. Both remain human
  acts.

To stop all actions, uninstall the App — the effect is immediate.

## Availability

The service is provided as-is, without uptime guarantees. The operator
may change or discontinue features with notice in the repository.

## Liability

To the maximum extent permitted by law, the operator is not liable for
indirect or consequential damages arising from use of the App.

## Contact

coacha810@gmail.com
