# Cost Anomaly Response Runbook

## Severity Levels
| Level    | Impact       | Response Time | Escalation         |
|----------|-------------|---------------|---------------------|
| P1       | > $100/day  | 30 minutes    | Team Lead + Manager |
| P2       | $50-100/day | 2 hours       | Team Lead           |
| P3       | $10-50/day  | Next business day | Self-resolve    |

**Note on these bands:** 
These thresholds reflect the fictional company scenario this lab is built around (a real cloud bill, GPU instances, meaningful daily spend) and not the literal shared training account this lab was built in. 
This account's actual configured subscription thresholds are $10 (all-services) and $5 (EC2), and every real anomaly observed here during setup topped out at $1.24.
Well below even P3. In a real deployment, severity bands and subscription thresholds should be tuned together against actual observed spend, not treated as fixed defaults; this table intentionally targets the scenario's scale, not this sandbox's.

## Step-by-Step Response

### 1. Acknowledge the Alert
- Reply to the SNS notification email
- Post in #cloud-costs Slack channel

### 2. Identify the Root Cause
```bash
# Get recent anomalies
aws ce get-anomalies \
  --date-interval '{"StartDate":"2026-08-01","EndDate":"2026-08-20"}' \
  --query 'Anomalies[].{ID:AnomalyId, Score:AnomalyScore, Impact:Impact.TotalImpact}'

# Check which service spiked
aws ce get-cost-and-usage \
  --time-period Start=2026-08-19,End=2026-08-20 \
  --granularity DAILY \
  --metrics "BlendedCost" \
  --group-by Type=DIMENSION,Key=SERVICE
```
**Known limitation:**
 the `get-cost-and-usage` command above requires "IAM user and role access to Billing information" to be activated account-wide by the root user and confirmed unavailable for this IAM user during this lab (see `alert-flow.md`). 
 Verify this access before an incident, not during one; if unavailable, root-cause investigation falls back to the anomaly detail view in the console instead.

### 3. Investigate Resources
```bash
# List recently launched EC2 instances
aws ec2 describe-instances \
  --filters "Name=launch-time,Values=2026-08-19*" \
  --query 'Reservations[].Instances[].{ID:InstanceId, Type:InstanceType, State:State.Name, LaunchTime:LaunchTime}'

# Check for large S3 operations
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventSource,AttributeValue=s3.amazonaws.com \
  --start-time "2026-08-19T00:00:00Z" \
  --max-results 20
```

### 4. Take Corrective Action
- Terminate unused or accidental resources
- Revert configuration changes that caused the spike
- Apply resource tags for tracking

### 5. Post-Incident Documentation
- Record root cause in the incident log
- Update anomaly threshold if alert was a false positive
- Share findings in the next team standup
