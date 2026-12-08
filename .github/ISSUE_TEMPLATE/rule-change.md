---
name: Rule change request
about: Propose adding, tuning, or removing a detection rule
title: "[Rule] "
labels: detection, change-request
---

## Summary
What do you want to change, in one or two sentences?

## Why
Link the investigation or alert that prompted this.

- Investigation: `docs/investigations/...`
- Rule affected: 

## Proposed change
Rule ID(s), parent rule, new level, and the matching conditions.

## What could this cause me to miss?
Be specific. What attacker behaviour could hide behind this change, and what keeps it visible?

## Test plan
- [ ] Positive test: the benign event gets the new behaviour
- [ ] Negative test: a suspicious variant still alerts at the original level
- [ ] Config validates (`wazuh-analysisd -t`)

## Rollback plan
How do I undo this, and how long does it take?

## Approval
- [ ] Reviewed by: 
- [ ] Date: 
