# Rule <ID>: <short name>

| | |
|---|---|
| **Rule ID** | 1xxxxx |
| **File** | `detections/wazuh/rules/<file>.xml` |
| **Level** | |
| **Parent rule** | `if_sid` value, or "none" |
| **MITRE ATT&CK** | Technique ID and name |
| **Owner** | |
| **Created / last reviewed** | |
| **Next review** | |
| **Change request** | Link to the GitHub issue |

## Purpose
What does this rule detect or suppress, in one or two sentences?

## Rationale
Why it exists. Link the investigation that led to it.

## Logic
Plain-English description of what must be true for it to match.

## What it will NOT hide
For tuning rules: the variants that must still alert, and where that is tested.

## Tests
| Test | Input file | Expected result |
|---|---|---|
| Positive | `detections/wazuh/tests/<ID>/positive.log` | Fires rule <ID> at level X |
| Negative | `detections/wazuh/tests/<ID>/negative.log` | Does not fire rule <ID> |

## Deployment
Link to `docs/runbooks/deploy-rule.md`. Note anything specific to this rule.

## Rollback
Link to `docs/runbooks/rollback-rule.md`. Note anything specific to this rule.

## Monitoring
How I confirm it is behaving: what alert volume I expect before and after, and when I checked.

## Known limitations

## Change history
| Date | Change | PR |
|---|---|---|
