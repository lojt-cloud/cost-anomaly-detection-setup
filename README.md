# Lab M7.06 - Cost Anomaly Detection Setup

## What I Did
- Set up a second AWS CLI profile for the teacher-provided IAM user, after resolving a console-credentials-vs-API-key mismatch and a mid-rotation lockout
- Created and confirmed an SNS topic and email subscription for anomaly alerts within a shared training account
- Identified and reused two pre-existing shared anomaly monitors (all-services DIMENSIONAL and EC2-scoped CUSTOM) instead of creating duplicates, after discovering the account is shared across the cohort
- Added my email to the existing shared `ec2-daily-digest` subscription without disrupting other subscribers; left the SNS-based `all-services-immediate` subscription untouched since it already covered me
- Safely demonstrated frequency toggling (DAILY <-> WEEKLY) on a disposable personal test subscription rather than mutating the shared one, then deleted it
- Reviewed the console dashboard, including real detected anomalies, and confirmed configured thresholds correctly suppress noise from small, statistically dramatic but financially trivial anomalies
- Documented the alert flow and a response runbook, distinguishing the lab's fictional-company severity scale from this training account's actual observed scale

## Key Findings
- Console sign-in credentials (username/password) and CLI credentials (Access Key ID + Secret Access Key) are two entirely separate credential types — a username/password only gets you into the browser console; the CLI needs its own generated key pair, even for the same IAM user.
- Secret credentials should never be pasted into any chat or text channel, regardless of how private it seems — the standard response to exposure is immediate rotation, not just being more careful going forward. Rotation order matters too: create and verify the new key before deleting the old one, not the reverse — deleting an active credential mid-session locks out the very session using it to authenticate.
- Working in a shared AWS account demands the same discipline as a shared codebase: check for existing resources before creating your own, to avoid hitting account-wide limits or duplicating (and double-notifying on) someone else's work. When you need to safely test something mutable, spin up an isolated, disposable copy rather than experimenting directly on shared infrastructure — the same instinct as branching before merging to main.
- IAM policies alone don't grant access to billing/cost data. A separate, account-wide "IAM user and role access to Billing information" toggle — controllable only by the root user — gates calls like `ce:GetCostAndUsage` independently of whatever an IAM policy allows.

## Screenshots

![Anomaly history](screenshots/anomaly-history.png)
*Detected anomalies (6) in this shared training account — all below the configured $5/$10 alert thresholds, confirming the thresholds correctly suppress statistically dramatic but financially trivial noise. Note the "Access denied — Activate IAM Access is not enabled" banner: this IAM user lacks `ce:GetCostAndUsage`, a separate account-wide billing-access permission independent of its IAM policy.*

![Cost monitors](screenshots/cost-monitors.png)
*Both monitors: `ec2-cost-monitor` (CUSTOM, cost-category-managed) and `Default-Services-Monitor` (DIMENSIONAL, AWS-managed, all services).*

![Alert subscriptions](screenshots/alert-subscriptions.png)
*All three subscriptions: `all-services-immediate` ($10, individual alerts, 1 recipient via SNS), `ec2-daily-digest` ($5, daily summaries, 3 recipients including me), and the AWS-auto-created `Default-Services-Subscription`.*
