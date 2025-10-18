# Service Control Policies (SCPs) and Resource Control Policies (RCPs)

Test how organizational policies restrict permissions beyond identity policies.

## Overview

**SCPs** and **RCPs** act as permission boundaries at the organization level:

- **SCP**: Maximum permissions for accounts in AWS Organizations
- **RCP**: Maximum permissions for specific resource types
- **Key rule**: Even if identity policy allows, SCP/RCP can deny

## Basic SCP Example

From [`test/scenarios/02-policy-allows-scp-denies.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/02-policy-allows-scp-denies.yml):

```yaml
# Identity policy allows all S3
policy_json: "../policies/allow-s3.json"

# Organization SCP denies S3
scp_paths:
  - "../scp/deny-s3.json"

actions:
  - "s3:GetObject"
  - "s3:PutObject"

resources:
  - "arn:aws:s3:::test-bucket/*"

expect:
  "s3:GetObject": "explicitDeny"  # SCP denies
  "s3:PutObject": "explicitDeny"  # SCP denies
```

**SCP file** (`scp/deny-s3.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "s3:*",
    "Resource": "*"
  }]
}
```

## Multiple SCPs

From [`test/scenarios/07-multiple-scps-all-must-allow.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/07-multiple-scps-all-must-allow.yml):

```yaml
policy_json: "../policies/allow-s3.json"

# Multiple SCPs - ALL must allow (intersection)
scp_paths:
  - "../scp/permissive.json"      # Allows everything
  - "../scp/deny-s3-write.json"   # Denies S3 writes

tests:
  - name: "Read allowed (both SCPs allow)"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::bucket/*"
    expect: "allowed"

  - name: "Write denied (second SCP denies)"
    action: "s3:PutObject"
    resource: "arn:aws:s3:::bucket/*"
    expect: "explicitDeny"
```

## Glob Patterns

Load multiple SCP files with globs:

```yaml
scp_paths:
  - "../scp/*.json"                # All JSON files
  - "../scp/production-*.json"     # Matching pattern
  - "../scp/org-deny-regions.json" # Single file
```

## RCP Example

From [`test/scenarios/17-collection-format-rcp.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/17-collection-format-rcp.yml):

```yaml
policy_json: "../policies/allow-s3.json"

# RCP denies production resources
scp_paths:
  - "../rcp/deny-production-resources.json"

tests:
  - name: "Dev bucket allowed"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::dev-bucket/data.txt"
    expect: "allowed"

  - name: "Production bucket denied by RCP"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::production-bucket/data.txt"
    expect: "explicitDeny"
```

## Common Patterns

### Deny Specific Regions

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "*",
    "Resource": "*",
    "Condition": {
      "StringNotEquals": {
        "aws:RequestedRegion": ["us-east-1", "us-west-2"]
      }
    }
  }]
}
```

### Deny Production Resource Access

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Deny",
    "Action": "*",
    "Resource": [
      "arn:aws:*:*:*:*prod*",
      "arn:aws:*:*:*:*production*"
    ]
  }]
}
```

## Next Steps

- **[Context Conditions](Context-Conditions)** - Test condition keys
- **[See Examples](https://github.com/reaandrew/politest/tree/main/test/scenarios)** - Scenarios 2, 5, 7, 9, 17

---

**Working examples:** [`test/scenarios/`](https://github.com/reaandrew/politest/tree/main/test/scenarios) →
