# Fortinet Security Posture Dashboard using Splunk

## Project Overview

This project focuses on analyzing Fortinet Firewall logs using Splunk Enterprise Security and building a Security Posture Dashboard to monitor network traffic, blocked connections, source IPs, destination IPs, services, and protocols.

The dashboard helps SOC analysts understand firewall activity, identify unusual traffic patterns, and investigate potentially suspicious network behaviour.

**Note:** This project uses historical firewall logs for security monitoring and analysis, not live monitoring.

## Tools and Technologies

- Splunk Enterprise
- Splunk Enterprise Security
- Fortinet Firewall Logs
- Splunk Processing Language (SPL)
- Dashboard Studio

## Project Objectives

- Monitor allowed and blocked firewall traffic.
- Identify top source IP addresses generating blocked traffic.
- Identify frequently targeted destination IP addresses.
- Analyze blocked traffic by service and protocol.
- Monitor DNS traffic trends.
- Investigate individual firewall events.
- Build a centralized Security Posture Dashboard.

## Dashboard Screenshots

### 1. Fortinet Security Posture Dashboard Overview

![Dashboard Overview](Screenshots/dashboard-overview.png)

### 2. Security KPI Overview

![Security KPIs](Screenshots/security-kpis.png)

Displays key firewall metrics, including total blocked events, blocked DNS events, unique source IPs, unique destination IPs, and allowed connections.

### 3. Top 10 Blocked Source IPs

![Blocked Source IPs](Screenshots/blocked-source-ips.png)

Identifies source IP addresses generating the highest number of blocked firewall events.

### 4. Top 10 Blocked Destination IPs

![Blocked Destination IPs](Screenshots/blocked-destination-ips.png)

Identifies destination IP addresses receiving the highest number of blocked connections.

### 5. Blocked Traffic by Service

![Blocked Traffic by Service](Screenshots/blocked-traffic-service.png)

Displays blocked firewall events categorized by services such as DNS, Telnet, and other network services.

### 6. Blocked Traffic by Protocol

![Blocked Traffic by Protocol](Screenshots/blocked-traffic-protocol.png)

Analyzes blocked traffic based on network protocols such as TCP, UDP, and other IP protocols.

### 7. Recent Blocked Firewall Events

![Recent Blocked Firewall Events](Screenshots/recent-blocked-firewall-events.png)

Displays recent blocked firewall events with details such as timestamp, source IP, destination IP, destination port, protocol, service, and firewall action.

### 8. Blocked DNS Traffic Trend

![Blocked DNS Traffic Trend](Screenshots/blocked-dns-trend.png)

Visualizes blocked DNS requests over time to identify unusual increases and traffic spikes.

## Investigation Findings

During the investigation, the following activity was observed:

- Source IP: `192.168.0.120`
- Destination IP: `192.168.0.1`
- Destination Port: `53`
- Protocol: UDP
- Service: DNS
- Firewall Action: Deny
- Policy Type: Local-in-policy

Repeated blocked DNS requests were observed from the source device towards the FortiGate firewall.

The activity may indicate a DNS configuration or firewall policy issue. Further investigation is required before classifying it as malicious.

## SPL Queries

Individual SPL queries used to create the dashboard are available in the `SPL-Queries` folder.

The folder includes searches for:

- Total blocked events
- Blocked DNS events
- Unique source and destination IPs
- Top blocked source IPs
- Top blocked destination IPs
- Blocked traffic by service
- Blocked traffic by protocol
- DNS traffic trends
- Recent blocked firewall events
- Allowed vs. blocked traffic

## Key Learning Outcomes

- Hands-on experience with Splunk Enterprise Security.
- Understanding Fortinet firewall log analysis.
- Writing SPL searches for security monitoring.
- Creating dashboard visualizations using Dashboard Studio.
- Investigating blocked network traffic.
- Analyzing source and destination IP addresses.
- Understanding DNS, TCP, UDP, and firewall policies.
- Developing SOC L1 investigation skills.

## Repository Structure

```text
Fortinet-Security-Posture-Dashboard/
│
├── README.md
│
├── Screenshots/
│   ├── dashboard-overview.png
│   ├── security-kpis.png
│   ├── blocked-source-ips.png
│   ├── blocked-destination-ips.png
│   ├── blocked-traffic-service.png
│   ├── blocked-traffic-protocol.png
│   ├── recent-blocked-firewall-events.png
│   └── blocked-dns-trend.png
│
└── SPL-Queries/
    ├── 01-total-blocked-events.spl
    ├── 02-blocked-dns-events.spl
    ├── 03-unique-destination-ips.spl
    ├── 04-unique-source-ips.spl
    ├── 05-total-blocked-connections.spl
    ├── 06-allowed-connections.spl
    ├── 07-top-blocked-source-ips.spl
    ├── 08-top-blocked-destination-ips.spl
    ├── 09-blocked-traffic-by-service.spl
    ├── 10-blocked-traffic-by-protocol.spl
    ├── 11-blocked-dns-traffic-trend.spl
    ├── 12-top-blocked-events-by-source-ip.spl
    ├── 13-recent-blocked-firewall-events.spl
    └── 14-allowed-vs-blocked-traffic.spl
```

## Disclaimer

This project was developed for educational and practical SOC Analyst training purposes using historical firewall logs. The findings are based on the available dataset and do not establish confirmed malicious activity.
