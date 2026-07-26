# Incident Report Analysis: ICMP Flood DoS Attack (NIST CSF)

## Summary
A malicious actor sent a flood of ICMP pings into the company's network. This was made possible by an unconfigured firewall, which allowed the ICMP traffic to reach the network unfiltered. The attack lasted approximately two hours and prevented normal internal network traffic from accessing network resources. The incident management team responded by blocking incoming ICMP packets, taking non-critical network services offline, and restoring critical network services.

## Identify
This was a Denial of Service (DoS) attack that affected the company's internal network resources, preventing normal internal traffic from accessing network services. The audit revealed a specific gap: the company's firewall was unconfigured, which allowed unfiltered ICMP traffic from an external source to reach the internal network.

## Protect
To protect against future attacks, the organization implemented firewall rate limiting to cap incoming ICMP traffic, source IP verification to detect spoofed addresses, network monitoring software to flag abnormal traffic patterns, and an IDS/IPS system to automatically filter suspicious ICMP traffic.

## Detect
To detect similar incidents early, the team should monitor for suspicious IP addresses attempting to access the network, unusual spikes in traffic volume, unauthorized access attempts on applications, and unusual activity on user accounts, such as logins at odd hours or from unfamiliar locations.

## Respond
To contain a future incident, the team would block the malicious traffic (e.g., incoming ICMP packets) at the firewall and take non-critical services offline temporarily to prevent the attack from affecting the entire network.

IDS/IPS and network monitoring software would help neutralize the threat by automatically detecting and filtering suspicious ICMP traffic in real time.

Source IP addresses, ICMP packet data, and timestamps would be used to analyze the incident, helping the team trace the origin of the attack, understand its timeline, and identify patterns that could improve future detection.

After the incident, the team would search for and patch other potential vulnerabilities in the network, including reinforcing the specific entry point exploited in this attack, to reduce the risk of similar incidents in the future.

## Recover
Having a documented baseline of how systems were configured and how normal traffic looked before the attack helps the team quickly identify exactly what needs to be restored and confirm when systems have returned to normal operation.

Regular, tested backups of critical systems and data allow the organization to restore affected systems to their pre-incident state quickly, minimizing downtime and data loss.
