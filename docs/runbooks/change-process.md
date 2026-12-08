\# Runbook: Making a detection change



Use this for every rule change: new rule, tuning, or removal.

Follow it top to bottom. Do not skip steps, and do not edit `main` directly.



Placeholders: `<ID>` = rule ID (next free in 100000-120000, 100101 is next),

`<name>` = short description, `<file>` = rule file name.



\## 1. Request



\- \[ ] Open a GitHub Issue (title: what and why). Note the number.



\## 2. Branch



```

git checkout main

git pull

git checkout -b tune-<name>

```



\## 3. Investigate (skip for pure new detections)



\- \[ ] Create `docs/investigations/<date>-<name>.md`: what fired, on which

&#x20;     host, evidence, checks run, verdict (benign / malicious).

\- \[ ] Verify the real thing before calling it benign (signature, hash,

&#x20;     parent process, command line).



\## 4. Write the rule



\- \[ ] File: `detections/wazuh/rules/<ID>\_<name>.xml`

\- \[ ] Custom IDs only (100000-120000). Check the ID is unused:

&#x20;     search the repo and `/var/ossec/etc/rules/` for it.

\- \[ ] Be narrow: anchor patterns (`$`), escape dots, use `(?i)`.

\- \[ ] Tuning rules go to level 3, never 0.

\- \[ ] Never edit `/var/ossec/ruleset/` (built-in rules). Only

&#x20;     `/var/ossec/etc/rules/`.



\## 5. Test



\- \[ ] Add `detections/wazuh/tests/<ID>/positive.log` (must fire the rule)

&#x20;     and `negative.log` (must NOT). One JSON event per line.

\- \[ ] Run both through `wazuh-logtest`.

&#x20;     Windows events need the rule 60000 workaround:

&#x20;     see `docs/runbooks/test-eventchannel-rules.md`.

\- \[ ] Save the output as `detections/wazuh/tests/<ID>/logtest-output.log`.

\- \[ ] Revert the rule 60000 edit. `diff` against the backup must be empty.



\## 6. Deploy (with rollback ready)



\- \[ ] Copy the rule to the manager:

&#x20;     `scp detections\\wazuh\\rules\\<file> <user>@<wazuh-ip>:/tmp/`

\- \[ ] On the manager:

&#x20;     ```

&#x20;     sudo cp /tmp/<file> /var/ossec/etc/rules/<file>

&#x20;     sudo chown --reference=/var/ossec/etc/rules/local\_rules.xml /var/ossec/etc/rules/<file>

&#x20;     sudo chmod --reference=/var/ossec/etc/rules/local\_rules.xml /var/ossec/etc/rules/<file>

&#x20;     sudo /var/ossec/bin/wazuh-analysisd -t

&#x20;     ```

&#x20;     Only if the test is clean:

&#x20;     ```

&#x20;     sudo systemctl restart wazuh-manager

&#x20;     sudo systemctl status wazuh-manager --no-pager

&#x20;     sudo /var/ossec/bin/agent\_control -l

&#x20;     ```

\- \[ ] Confirm the repo file and deployed file match:

&#x20;     `sha256sum` on the manager, `Get-FileHash` on the PC.



\## 7. Verify live



\- \[ ] Dashboard -> Threat Hunting -> Events, search `rule.id:<ID>`.

\- \[ ] Save the alert JSON as evidence.

\- \[ ] If the manager is unhealthy or alerts stop: roll back

&#x20;     (see `docs/rules/<ID>.md`).



\## 8. Document



\- \[ ] `docs/rules/<ID>.md` (rule record, no `<...>` placeholders left)

\- \[ ] `CHANGELOG.md` entry

\- \[ ] Close the investigation (Status: Closed, boxes ticked)



\## 9. Merge



```

git add <files>

git commit -m "<what changed>"

git push -u origin tune-<name>

```



\- \[ ] Open the PR, fill in the template, include `Closes #<issue>`.

\- \[ ] Check the Files changed tab for secrets, real IPs, personal data.

\- \[ ] Merge, delete the branch, then:

&#x20;     ```

&#x20;     git checkout main

&#x20;     git pull

&#x20;     git branch -d tune-<name>

&#x20;     ```



\## Rollback (any rule)



1\. `sudo rm /var/ossec/etc/rules/<file>`

2\. `sudo /var/ossec/bin/wazuh-analysisd -t`

3\. `sudo systemctl restart wazuh-manager`

4\. Confirm the original alert fires again.

