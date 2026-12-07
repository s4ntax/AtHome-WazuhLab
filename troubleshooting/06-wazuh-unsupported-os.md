# 06. Wazuh on an Ubuntu release the vendor does not list

## Symptom (risk, not an error)
After building the SIEM VM, `lsb_release -d` reported Ubuntu **26.04.1 LTS**. The vendor's quickstart lists Ubuntu 16.04 through 24.04 as supported.

## Diagnosis
1. Checked the vendor's current requirements and supported-OS list. 26.04 was not on it.
2. Searched for independent reports. Found third-party guides that ran the all-in-one installer on 26.04 with a warning that the OS is not on the recommended list, and that continued anyway. These are not vendor-endorsed.
3. Judged the cost of being wrong: low. The VM is new, has no data, and rebuilding on Ubuntu 24.04 LTS takes minutes.

## Decision
Try the install on 26.04 with a **Proxmox snapshot (`ubuntu-clean`) as the rollback point**, staying on the stable 4.x release rather than the 5.0 release candidate. Fallback if the installer failed or the indexer would not stay up: rebuild on 24.04.

## Checks run after install
- `systemctl status wazuh-indexer wazuh-manager wazuh-dashboard`, all active
- `free -h`, memory headroom
- Dashboard login and agent enrollment

If the indexer had failed, the first place to look was `journalctl -u wazuh-indexer`, since third-party reports mentioned a heap-sizing issue in the installer.

## Outcome
Install completed and the dashboard works. _(Add any warnings or workarounds you actually saw during the install.)_

## Lessons
- Unsupported is a risk to price, not an automatic no. Decide with evidence, a rollback path, and a stated fallback.
- Distinguish vendor guidance from third-party reports, and say which is which.
- For a long-lived or production system, I would choose a supported release.
