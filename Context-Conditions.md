# Context Conditions

Test IAM policies with condition keys like IP addresses, MFA, tags, time, and more.

## Overview

IAM policies use **Condition elements** to restrict access based on context:

```json
{
  "Effect": "Allow",
  "Action": "s3:DeleteObject",
  "Resource": "*",
  "Condition": {
    "Bool": {"aws:MultiFactorAuthPresent": "true"},
    "IpAddress": {"aws:SourceIp": "10.0.0.0/8"}
  }
}
```

politest lets you test these conditions by providing context values.

## Basic Example

From [`test/scenarios/10-context-conditions.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/10-context-conditions.yml):

```yaml
policy_json: "../policies/allow-s3-with-conditions.json"

tests:
  - name: "GetObject allowed from trusted IP"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::secure-bucket/data.txt"
    context:
      - ContextKeyName: "aws:SourceIp"
        ContextKeyType: "string"
        ContextKeyValues: ["10.0.1.50"]
    expect: "allowed"

  - name: "GetObject denied from untrusted IP"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::secure-bucket/data.txt"
    context:
      - ContextKeyName: "aws:SourceIp"
        ContextKeyType: "string"
        ContextKeyValues: ["192.168.1.1"]
    expect: "implicitDeny"
```

## Context Types

| Type | Example | Use Case |
|------|---------|----------|
| `string` | `["10.0.1.50"]` | IP addresses, usernames |
| `stringList` | `["us-east-1", "us-west-2"]` | Multiple values |
| `numeric` | `["100"]` | Numbers, sizes |
| `numericList` | `["100", "200"]` | Multiple numbers |
| `boolean` | `["true"]` | MFA, secure transport |
| `booleanList` | `["true", "false"]` | Multiple booleans |

## Common Context Keys

### IP Address Restrictions

```yaml
context:
  - ContextKeyName: "aws:SourceIp"
    ContextKeyType: "string"
    ContextKeyValues: ["10.0.1.100"]
```

### MFA Requirement

```yaml
tests:
  - name: "Delete with MFA"
    action: "s3:DeleteObject"
    resource: "arn:aws:s3:::bucket/*"
    context:
      - ContextKeyName: "aws:MultiFactorAuthPresent"
        ContextKeyType: "boolean"
        ContextKeyValues: ["true"]
    expect: "allowed"

  - name: "Delete without MFA"
    action: "s3:DeleteObject"
    resource: "arn:aws:s3:::bucket/*"
    context:
      - ContextKeyName: "aws:MultiFactorAuthPresent"
        ContextKeyType: "boolean"
        ContextKeyValues: ["false"]
    expect: "implicitDeny"
```

### Principal Tags

```yaml
context:
  - ContextKeyName: "aws:PrincipalTag/Department"
    ContextKeyType: "string"
    ContextKeyValues: ["Engineering"]
```

### Request Time

```yaml
context:
  - ContextKeyName: "aws:CurrentTime"
    ContextKeyType: "string"
    ContextKeyValues: ["2024-01-15T09:00:00Z"]
```

### StringList Example

From [`test/scenarios/11-context-stringlist.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/11-context-stringlist.yml):

```yaml
tests:
  - name: "Access from allowed region"
    action: "s3:GetObject"
    resource: "arn:aws:s3:::bucket/*"
    context:
      - ContextKeyName: "aws:RequestedRegion"
        ContextKeyType: "stringList"
        ContextKeyValues: ["us-east-1", "us-west-2"]
    expect: "allowed"
```

## Multiple Context Keys

Combine multiple conditions:

```yaml
tests:
  - name: "Restricted delete requires MFA and IP"
    action: "s3:DeleteObject"
    resource: "arn:aws:s3:::secure-bucket/*"
    context:
      - ContextKeyName: "aws:MultiFactorAuthPresent"
        ContextKeyType: "boolean"
        ContextKeyValues: ["true"]
      - ContextKeyName: "aws:SourceIp"
        ContextKeyType: "string"
        ContextKeyValues: ["10.0.1.100"]
      - ContextKeyName: "aws:PrincipalTag/Department"
        ContextKeyType: "string"
        ContextKeyValues: ["Engineering"]
    expect: "allowed"
```

## Limitations

- **IpAddress/IpAddressList types not supported** by AWS SDK v2 for Go (use `string` type instead)
- **Condition evaluation is approximate** - some complex conditions may not evaluate exactly as in production
- **Date/Time conditions** work but use ISO 8601 format

## Next Steps

- **[See Examples](https://github.com/reaandrew/politest/tree/main/test/scenarios)** - Scenarios 10-11
- **[AWS Condition Keys Reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.html)**
- **[API Reference](API-Reference)** - Context entry schema

---

**Working examples:** [`test/scenarios/10-context-conditions.yml`](https://github.com/reaandrew/politest/blob/main/test/scenarios/10-context-conditions.yml) →
