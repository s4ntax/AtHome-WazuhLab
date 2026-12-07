# ADR 0002: Wazuh first; Security Onion and Splunk parked

**Status:** Accepted, 2026-12-06

## Context
Goal: learn to operate a SIEM and build job-relevant evidence, with free tooling only, on 32GB RAM. Candidates: Wazuh, Security Onion, Splunk Free, Microsoft Sentinel.

## Options considered

| Option | For | Against |
|---|---|---|
| Security Onion | Closest to a real analyst workflow, bundles Suricata/Zeek/Elastic | Needs roughly 24GB on its own, leaving no room alongside anything else |
| Wazuh | Endpoint-first SIEM/XDR, fits in 8GB, strong rule/decoder system for detection engineering | Query syntax is OpenSearch, not SPL or KQL |
| Splunk Free | Common in job postings | 500 MB/day cap, no alerting on the free license, standalone only |
| Microsoft Sentinel | Common in Microsoft shops | Not free beyond a 31-day trial |

## Decision
Run **Wazuh** as the primary SIEM now. Practice SPL and KQL separately using free datasets and the free Sentinel trial window. Keep the Security Onion ISO for a later comparison write-up, not run alongside Wazuh.

## Consequences
- Concepts (ingestion, parsing, detection, tuning, response) transfer across platforms. Query languages do not, so SPL and KQL need dedicated practice.
- Writing each detection once in **Sigma** and converting it to other query languages is the bridge, and doubles as a portfolio artifact.
- Network visibility comes from a separate Suricata sensor feeding Wazuh (ADR 0003).
