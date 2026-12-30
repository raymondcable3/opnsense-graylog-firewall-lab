# OPNsense & Graylog Firewall Lab

I originally built this lab for my Network Security & Firewalls course at the University of South Florida to practice centralized firewall logging and security event analysis. I later migrated the lab to my desktop and restored its functionality.

## Lab Architecture

| Component | Function |
|---|---|
| OPNsense 21.7.1 | Firewall and syslog source |
| Graylog 2.1.1 | Log collection and analysis |
| Elasticsearch | Log indexing and search |
| VMware Workstation Pro | Virtualization and private lab networking |

OPNsense forwards system and authentication logs to Graylog over UDP port 514. Graylog processes the messages, Elasticsearch indexes them, and the web interface allows them to be searched and filtered.

## Configuration

- Configured remote syslog forwarding on OPNsense.
- Verified the Graylog Syslog UDP input was running on port 514.
- Confirmed connectivity between the firewall and Graylog on a host-only VMware network.

![OPNsense remote syslog configuration](opnsense-syslog-config.png)

![Graylog Syslog UDP input](graylog-syslog-input.png)

## Troubleshooting

After migrating both VMs to a different computer, I found that VMware's host-only subnet no longer matched the firewall's LAN configuration. I restored the original subnet, renewed Graylog's DHCP lease, and verified connectivity using `ping`.

Graylog also reported an unavailable Elasticsearch cluster. I checked listening ports with `netstat`, verified cluster health using `curl`, restarted the appliance services, and confirmed that log indexing and search functionality had recovered.

## Log Analysis and Results

A source-based search returned 473 OPNsense messages within a 15-minute window, confirming successful log collection and indexing.

![OPNsense logs in Graylog](graylog-opnsense-search.png)

I then filtered the results for authentication activity and identified a successful administrator login, including its timestamp, username, and source IP address.

![Authentication event investigation](graylog-authentication-event.png)

## Next Steps

Expand monitoring to include blocked firewall traffic, authentication failures, and custom alerts. This lab uses legacy course-provided software in a private virtual environment.
