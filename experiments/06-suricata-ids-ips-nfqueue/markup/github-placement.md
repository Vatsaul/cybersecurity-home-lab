# GitHub Placement / Markup Plan

## Folder placement

Place this folder at:

```text
cybersecurity-home-lab/
└── experiments/
    └── 06-suricata-ids-ips-nfqueue/
```

## README presentation

The experiment README should be the landing page for Experiment 06. The screenshot files should remain inside `screenshots/` and should be referenced from the README only where they materially support the step.

Recommended embeds:

```markdown
![Kali static route](screenshots/01-kali-static-route.PNG)
![Kali HTTP connectivity](screenshots/02-kali-http-connectivity.PNG)
![Wireshark HTTP GET](screenshots/03-wireshark-http-get.PNG)
![Suricata service](screenshots/04-suricata-service-running.PNG)
![Custom Suricata alert](screenshots/05-suricata-custom-rule-alert.PNG)
![Suricata HTTP alert](screenshots/06-suricata-http-alert.PNG)
```

The baseline and SQL-style request screenshots can remain available as supporting evidence without dominating the README.

## Annotation philosophy

Do not annotate every line. The goal is to make the security-relevant evidence immediately visible to a reviewer.

Use callouts around:

- source/destination IPs
- destination port
- protocol
- rule/signature ID
- alert signature
- HTTP URI
- Suricata process state
- NFQUEUE packet/verdict counters

## Final claim

Avoid wording such as:

> "Suricata blocked the malicious DVWA request."

The supplied evidence does not establish that claim.

Use:

> "Suricata detected HTTP traffic using a custom local signature in IDS mode, while a separate NFQUEUE test demonstrated inline packet processing and ACCEPT verdicts."
