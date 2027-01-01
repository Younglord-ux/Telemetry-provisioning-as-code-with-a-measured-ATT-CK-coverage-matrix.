# Security Telemetry Gap Report

## 1. Purpose

This report documents gaps and limitations identified during the validation of the Linux security telemetry pipeline.

The objective is to determine whether expected security events are generated, collected, stored and available for investigation.

## 2. Assessment Scope

The assessment covers:

- Ubuntu Linux audit configuration.
- auditd event generation.
- Filebeat log collection and forwarding.
- Elasticsearch event ingestion and search.
- Kibana investigation.

Optional Windows telemetry is outside the required baseline.

## 3. Finding Status

| Status | Meaning |
|---|---|
| Verified | Expected telemetry was generated, collected and investigated successfully. |
| Partial | Some relevant telemetry was available, but visibility was incomplete. |
| Not tested | No validation evidence has been produced. |
| Not applicable | The activity is outside the defined test scope. |

## 4. Gap Summary

No technical findings have been confirmed yet.

This section will be updated after controlled validation tests have been performed.

| Finding ID | ATT&CK ID | Component | Expected telemetry | Observed behaviour | Status |
|---|---|---|---|---|---|
| Pending | Pending | Pending | Pending | Not tested | Not tested |

## 5. Finding Template

For every identified gap, document:

- Finding ID:
- Related ATT&CK technique:
- Affected component:
- Expected behaviour:
- Observed behaviour:
- Supporting evidence:
- Security impact:
- Root cause:
- Recommended improvement:
- Retest result:

## 6. Limitations

The initial implementation focuses on Linux telemetry.

Windows telemetry through Sysmon is optional and will be reported as not tested if it is not implemented.

The assessment measures telemetry visibility. It does not automatically demonstrate detection rules, alert quality or incident response effectiveness.

## 7. Conclusion

The final report will summarise verified, partial and untested telemetry coverage and recommend improvements based on observed evidence.

Technical conclusions will only be added after the corresponding tests have been performed.

