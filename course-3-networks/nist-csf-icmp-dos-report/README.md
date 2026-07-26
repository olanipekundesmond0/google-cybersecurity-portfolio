# ICMP Flood DoS Attack — NIST CSF Incident Report Analysis

## Overview
This repository documents a cybersecurity incident analysis applying the **NIST Cybersecurity Framework (CSF)** — Identify, Protect, Detect, Respond, Recover — to a real-world-style DoS attack scenario.

This was completed as part of the **Google Cybersecurity Professional Certificate** (Course 3: Networks and Network Security).

## Scenario
A multimedia company experienced a two-hour DoS attack after a malicious actor sent a flood of ICMP pings through an unconfigured firewall, overwhelming the internal network and preventing normal traffic from accessing network resources.

## Files in this Repo
- [`incident-report.md`](./incident-report.md) — Full incident analysis structured around the five NIST CSF functions

## Key Finding
The attack succeeded due to an **unconfigured firewall** that allowed unfiltered ICMP traffic to reach the internal network. Post-incident hardening included firewall rate limiting, source IP spoofing verification, network monitoring software, and an IDS/IPS system — mapped here against each stage of the NIST CSF to build a complete security improvement plan.

## Skills Demonstrated
- Applying the NIST Cybersecurity Framework to a real incident
- Identifying attack type, root cause, and affected systems
- Designing a layered protection strategy (firewall rules, IP verification, monitoring, IDS/IPS)
- Building detection, response, and recovery plans for future incidents
