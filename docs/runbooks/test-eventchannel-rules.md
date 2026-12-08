\# Runbook: Testing Windows event rules with wazuh-logtest



\## Why this is needed



wazuh-logtest cannot process Windows Event Channel events directly,

because those are decoded by the manager's built-in

windows\_eventchannel path and not by a normal text decoder. The

workaround is to feed logtest the event as JSON and temporarily

change rule 60000 to accept JSON-decoded events.



It proves rule logic. It does not prove the live decoder path, so always confirm

with a real alert after deploying.



Source: community workaround, not documented in the official Wazuh

docs. Tested on Wazuh 4.14.11.



\## Procedure



1\. Back up the file you are about to change:

&#x20;  ```

&#x20;  sudo mkdir -p /root/rollback

&#x20;  sudo cp -p /var/ossec/ruleset/rules/0575-win-base\_rules.xml /root/rollback/0575-win-base\_rules.xml.orig

&#x20;  ```

2\. Edit `/var/ossec/ruleset/rules/0575-win-base\_rules.xml`. In rule

&#x20;  60000, comment out the `<category>` and

&#x20;  `<decoded\_as>windows\_eventchannel</decoded\_as>` lines and add

&#x20;  `<decoded\_as>json</decoded\_as>`. The result looks like this:

&#x20;  ```

&#x20;  <!--category>ossec</category-->

&#x20;  <!--decoded\_as>windows\_eventchannel</decoded\_as-->

&#x20;  <decoded\_as>json</decoded\_as>

&#x20;  ```

3\. Check the ruleset still loads:

&#x20;  `sudo /var/ossec/bin/wazuh-analysisd -t`

4\. Run `sudo /var/ossec/bin/wazuh-logtest`, paste one JSON event per

&#x20;  line, and read Phase 3. Example events are in

&#x20;  `detections/wazuh/tests/<rule id>/`.

5\. Exit with Ctrl+C.



\## Revert (always do this)



```

sudo cp -p /root/rollback/0575-win-base\_rules.xml.orig /var/ossec/ruleset/rules/0575-win-base\_rules.xml

sudo diff /root/rollback/0575-win-base\_rules.xml.orig /var/ossec/ruleset/rules/0575-win-base\_rules.xml

sudo /var/ossec/bin/wazuh-analysisd -t

```



`diff` must print nothing. Then restart the manager if you are also

deploying a rule, and confirm live Windows alerts still arrive.



\## Do not



\- Leave the edit in place. It changes how every Windows event is

&#x20; matched on the live manager.

