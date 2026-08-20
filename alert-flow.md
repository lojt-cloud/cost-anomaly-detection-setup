# Cost Anomaly Alert Flow

## Detection Pipeline
1. AWS Cost Anomaly Detection's ML model analyzes daily spending patterns across two monitors: an all-services monitor (`Default-Services-Monitor`, DIMENSIONAL/SERVICE) and an EC2-scoped monitor (`ec2-cost-monitor`, CUSTOM, built on the `EC2Tracking` cost category)
2. Each monitor independently compares current spend against its own learned historical baseline
3. When a deviation exceeds the model's learned threshold, an anomaly is created, regardless of dollar size
4. The anomaly only becomes an alert if its dollar impact clears the relevant subscription's threshold: **$10** for all-services, **$5** for EC2
5. All-services alerts (`all-services-immediate`, IMMEDIATE frequency) publish to the shared `cost-anomaly-alerts` SNS topic, which fans out to every confirmed email subscriber
6. EC2 alerts (`ec2-daily-digest`, DAILY frequency) are batched and delivered directly as an email digest to each subscribed address — no SNS involved for this path

## Sample Anomaly Notification Fields
- **Anomaly ID**: 
Unique identifier

- **Monitor Name**: 
Which monitor detected the anomaly

- **Root Cause**:
 Service and usage type driving the cost increase

- **Impact**: 
Estimated dollar amount above expected spending

- **Start Date**: 
When the anomaly began

- **Anomaly Score**: 
Confidence level of the detection

## Triage Steps
1. Open the Cost Anomaly Detection console
2. Click the anomaly ID to view details
3. Identify the root cause service and usage type
4. Check recent deployments or configuration changes
5. Determine if the spending is legitimate or accidental
6. Take corrective action (terminate resources, revert changes)
7. Document the incident

**Known limitation:** 
CLI-based investigation commands that call `ce:GetCostAndUsage` (see the runbook's root-cause step) will fail with an "Activate IAM Access is not enabled" error for non-root IAM users unless the account owner has explicitly enabled IAM/role access to billing data. Verify this works before relying on it during a live incident, not during one.
