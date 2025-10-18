# Resource Policies and Cross-Account Testing

Test how identity policies and resource policies interact - essential for S3 buckets, KMS keys, SNS/SQS, and cross-account access scenarios.

## Overview

AWS uses **two types of policies** that work together:

1. **Identity Policies** - Attached to users/roles (who can do what)
2. **Resource Policies** - Attached to resources (who can access this resource)

**For cross-account access, BOTH must allow the action.**

## Basic Example

From [`test/scenarios/12-resource-policy-cross-account.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/12-resource-policy-cross-account.yml):

```yaml
# Alice's identity policy (allows all S3)
policy_json: "../policies/user-alice-identity.json"

# Bucket's resource policy (allows Alice to read, denies write)
resource_policy_json: "../policies/s3-bucket-policy-cross-account.json"

# Simulate as Alice from account 111111111111
caller_arn: "arn:aws:iam::111111111111:user/alice"

# Bucket owned by account 222222222222
resource_owner: "arn:aws:iam::222222222222:root"

tests:
  - name: "Cross-account read allowed by both policies"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::shared-bucket/data.txt"
    expect: "allowed"

  - name: "Write denied by resource policy"
    action: "s3:PutObject"
    resource: "arn:aws:s3:::shared-bucket/data.txt"
    expect: "explicitDeny"
```

## Required Fields

| Field | Required? | Description |
|-------|-----------|-------------|
| `resource_policy_json` or `resource_policy_template` | Yes | Resource-based policy document |
| `caller_arn` | Yes | IAM principal making the request |
| `resource_owner` | No | Account that owns the resource (for cross-account) |

## Policy Documents

**Identity Policy** (`user-alice-identity.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:*",
    "Resource": "*"
  }]
}
```

**Resource Policy** (`s3-bucket-policy-cross-account.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::111111111111:user/alice"},
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": ["arn:aws:s3:::shared-bucket", "arn:aws:s3:::shared-bucket/*"]
    },
    {
      "Effect": "Deny",
      "Principal": {"AWS": "arn:aws:iam::111111111111:user/alice"},
      "Action": ["s3:PutObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::shared-bucket/*"
    }
  ]
}
```

## Test-Level Overrides

From [`test/scenarios/13-test-level-overrides.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/13-test-level-overrides.yml):

```yaml
# Default settings
policy_json: "../policies/user-alice-identity.json"
caller_arn: "arn:aws:iam::111111111111:user/alice"

tests:
  - name: "Alice with default bucket policy"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::shared-bucket/data.txt"
    resource_policy_json: "../policies/s3-bucket-policy-cross-account.json"
    expect: "allowed"

  - name: "Bob trying same action (override caller)"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::shared-bucket/data.txt"
    caller_arn: "arn:aws:iam::111111111111:user/bob"  # Different user
    resource_policy_json: "../policies/s3-bucket-policy-cross-account.json"
    expect: "allowed"  # Identity allows, resource policy doesn't deny Bob
```

## Common Use Cases

### S3 Cross-Account Access

```yaml
caller_arn: "arn:aws:iam::111111111111:user/alice"
resource_owner: "arn:aws:iam::222222222222:root"
resource_policy_json: "bucket-policy.json"

tests:
  - action: "s3:GetObject"
    resource: "arn:aws:s3:::cross-account-bucket/*"
    expect: "allowed"
```

### KMS Key Access

```yaml
caller_arn: "arn:aws:iam::111111111111:role/AppRole"
resource_policy_json: "kms-key-policy.json"

tests:
  - action: "kms:Decrypt"
    resource: "arn:aws:kms:us-east-1:222222222222:key/12345678-1234-1234-1234-123456789012"
    expect: "allowed"
```

## Next Steps

- **[SCPs and RCPs](SCPs-and-RCPs)** - Add organizational boundaries
- **[Template Variables](Template-Variables)** - Use variables for account IDs
- **[See Examples](https://github.com/reaandrew/politest/tree/main/test/scenarios)** - Scenarios 12-13

---

**Working example:** [`test/scenarios/12-resource-policy-cross-account.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/12-resource-policy-cross-account.yml) →
