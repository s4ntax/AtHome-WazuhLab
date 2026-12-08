## What this changes
Short description, and the issue it closes (`Closes #`).

## Checklist

**Testing**
- [ ] Positive test passes in `wazuh-logtest` (attach output or screenshot)
- [ ] Negative test passes, so suspicious variants still alert
- [ ] Config validated with `wazuh-analysisd -t` before restart

**Quality**
- [ ] Rule ID is unique and within the custom range (100000 to 120000)
- [ ] I edited only files under `/var/ossec/etc/rules/`, never the built-in ruleset
- [ ] MITRE mapping included where it applies

**Documentation**
- [ ] `docs/rules/<ID>.md` created or updated
- [ ] `CHANGELOG.md` updated
- [ ] Rollback steps are accurate for this change

**Safety**
- [ ] No credentials, public IPs, MAC addresses, key fingerprints, or personal data in the diff
- [ ] Nothing from other people's devices

## Risk
What could go wrong, and how I would know.
