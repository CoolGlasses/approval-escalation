# Deployment Approval Escalation

GitHub environment approvals wait in silence. A deployment job parks
on an environment's required reviewers, GitHub notifies them **once**,
and then nothing happens — no reminder, no escalation, no org-wide
view of what is stuck — until the run **automatically fails 30 days
later**. Teams hand-roll per-repo cleanup workflows to cope. This app
is the cross-repo version nobody sells:

- **Remind** the required reviewers when an approval has waited too long.
- **Escalate** to a fallback team when it waits longer still.
- **Auto-reject** at a configured expiry (opt-in), so dead runs stop hanging.
- **Digest** the week: approvals that waited, the median wait, expiries.

Approvals themselves stay human. The app never approves anything.

> **Hosted status, December 20, 2026:** the public app at
> <https://github.com/apps/deployment-approval-escalation> records
> pending approvals from webhooks, but the hosted sweep timer is not
> scheduled yet, so timed reminders, escalations, and digests are not
> being delivered by the hosted service today. A free Marketplace
> listing was submitted December 15 and is still in review. This note
> comes off when the timer is running and proven on a real waiting
> approval. The sales page carries the same notice:
> <https://approvals.scoutcreate.com/>

## How it works

Two halves share one JSON store:

1. **Webhook server** (`src/server.js`) — receives `workflow_run` and
   `workflow_job` events. When a run or job looks parked, it asks the
   API what is actually pending for that run
   (`GET /repos/{owner}/{repo}/actions/runs/{run_id}/pending_deployments`)
   and tracks each pending deployment: environment, required
   reviewers, waiting-since.
2. **Sweep** (`src/sweep.js`, cron) — the timer wheel. It first
   *reconciles* every installed repo against the API (so missed
   webhooks self-heal, and deployments GitHub stops reporting are
   closed out as resolved), then evaluates every waiting row against
   the repo's policy and acts.

### Actions

| Tier | Default | What happens |
|------|---------|--------------|
| Remind | 4h waiting | A comment on the repo's single tracking issue ("Deployment approvals waiting") @mentioning the pending reviewers for that run. One comment per run per tier — never a drip. |
| Escalate | 24h waiting | A new comment on the same issue @mentioning the configured `escalation_mentions`. Subsumes a missed reminder. That list is empty by default, so without a policy file the comment mentions nobody. |
| Auto-reject | off | Only when `auto_reject_after_hours` is set: the pending deployment is rejected via the pending-deployments review endpoint, the row is closed as `auto_rejected`, and the rejection is noted on the tracking issue. |
| Digest | weekly | One digest issue per repo per ISO week, created once and updated in place: approvals that waited and resolved, median wait, auto-reject count, and what is still waiting. |

When a run leaves waiting — approved, rejected, or completed — its
rows close out with the outcome recorded for the digest.

## Per-repo policy

Optional file `.github/approval-escalation.yml` in each repo (read via
the Contents API; absent or broken = defaults):

```yaml
remind_after_hours: 4          # default 4
escalate_after_hours: 24       # default 24
escalation_mentions:           # users and/or org/team slugs
  - acme/release-leads
  - alice
auto_reject_after_hours: 48    # default: unset = off
digest_weekday: Monday         # default Monday
```

## The hosted GitHub App

The app is registered and public:
<https://github.com/apps/deployment-approval-escalation>. ScoutCreate
runs the hosted service; support is manual, by email to
coacha810@gmail.com or through this repository's issues, with no
uptime guarantee. See [PRIVACY.md](PRIVACY.md) and [TERMS.md](TERMS.md).

- **Permissions (as registered):** Actions: read · Issues: write ·
  Contents: read · Metadata: read. GitHub has no one-file Contents
  permission, but the code only fetches
  `.github/approval-escalation.yml`.
  - ⚠️ Auto-reject is not proven for the hosted app. GitHub's docs
    describe the pending-deployments **review** POST as an endpoint
    required reviewers can use, and the registered app holds neither
    Actions write nor Deployments write. The code path exists and is
    unit-tested with a mocked client; a live test on a real waiting
    deployment still has to settle whether GitHub will accept the
    rejection from an app at all.
- **Events:** `workflow_run`, `workflow_job` (installation
  bookkeeping rides the standard app events).
- **Webhook URL:** the service serves `/webhooks`, `/setup`, and
  `/health` at its root.

## Deployment notes

Zero-dependency Node ≥ 18. If you self-host it, the webhook server
alone is not the product — the sweep is the timer, and nothing reminds
anyone until both cron lines below are actually installed:

```bash
cp .env.example .env   # APP_ID, PRIVATE_KEY_PATH, WEBHOOK_SECRET, PORT=8933
npm start              # webhook server on :8933
```

Put the server behind HTTPS however you normally would, and give the
sweep the same environment the server gets (`APP_ID`,
`PRIVATE_KEY_PATH`, and the store path if you overrode it). Cron:

```cron
*/15 * * * *  cd /opt/approval-escalation && node src/sweep.js
30 7 * * *    cd /opt/approval-escalation && node src/sweep.js digest
```

The digest line runs daily on purpose: the sweep checks each repo's
`digest_weekday` itself, so a Monday-only cron line would silently
ignore any repo that chose another day.

State lives in `data/store.json` (override with
`APPROVAL_ESCALATION_STORE`). The server and the sweep share it
safely: every mutation is a lockfile-held transaction that reloads
from disk and writes back atomically.

## Development

```bash
npm test   # node --test; policy engine, store race regression,
           # webhook signatures, reconciler parsing (fixtures, no
           # network — the GitHub client is mocked throughout)
```

## License

No license file has been added to this repository yet.
