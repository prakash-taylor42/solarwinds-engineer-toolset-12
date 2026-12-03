<h1 align="center">Solarwinds Engineer Toolset 12 - Network Management Toolkit on Windows 10/11</h1>

<p align="center"><i>Solarwinds Engineer Toolset 12 is a collection of network administration utilities bundled into one Windows application. It gives network engineers and IT administrators a single place to monitor devices over SNMP, back up router and switch configurations, track IP address space, and draw out how the network is wired together.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-166534?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Solarwinds Engineer Toolset 12 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://prakash-taylor42.github.io/solarwinds-engineer-toolset-12/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Solarwinds Engineer Toolset 12

Solarwinds Engineer Toolset 12 is a network management toolkit from Solarwinds that gathers a set of everyday admin utilities, SNMP monitoring, configuration backup, IP address management, and topology mapping, into one installed program. Where a typical admin might otherwise juggle separate freeware tools for ping sweeps, TFTP transfers, and subnet math, this package puts those functions behind a shared interface and a common device list.

It was built for the Windows desktop of a working network engineer, the person who keeps switches, routers, and access points alive across a building or a campus. On a typical machine it sits alongside a terminal client, a packet analyzer, and a ticketing app, and it fills the gap between those tools by holding the device inventory, the saved configurations, and the address plan in one place. It works against standard protocols, so it does not require agent software on the gear it manages.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | 100 Mbps Ethernet | 1 Gbps Ethernet with SNMP reachability to managed devices |
| Storage | 2 GB free space | 10 GB free space on an SSD for config and database files |
| Device access | SNMP v2c read community | SNMP v3 credentials plus SSH or TFTP for config transfers |

## What It Does

* Polls routers, switches, and servers over SNMP and displays interface status, utilization, and error counters on a live dashboard.
* Downloads running configurations from network devices on a schedule and stores versioned copies so an earlier state can be restored.
* Tracks subnets, address ranges, and individual IP assignments so overlapping or exhausted pools become visible before they cause an outage.
* Discovers reachable devices on a range of addresses and plots them on a topology map that shows how segments connect.
* Sends alerts when a monitored node stops responding or when an interface crosses a utilization threshold.
* Runs quick diagnostic utilities such as ping, traceroute, and port scan from inside the same console.
* Exports inventory and configuration reports to CSV or PDF for audits and handover documentation.

## Why It's Useful

When a switch dies at 2 a.m., the last thing anyone wants is to hunt through folders for the most recent copy of its configuration. Having scheduled backups means the replacement can be brought back to the last known good state in minutes instead of reconstructing VLANs and ACLs from memory.

Keeping an accurate picture of IP address usage is another chore that quietly turns into a crisis. A spreadsheet that was correct six months ago will happily let two teams claim the same address range. A tool that watches the actual subnets catches the conflict before users do.

Topology diagrams tend to go stale the moment they are drawn. When discovery can walk the network and redraw the map from live data, troubleshooting a slow link becomes a matter of looking at the picture rather than assembling it from memory and guesswork.

## Getting Started

1. Run the installer from the downloaded package and accept the default install path, then launch Engineer Toolset from the Start menu.
2. Open Settings > Discovery and enter the IP range or subnet you want to scan, along with the SNMP community string your devices use.
3. Press Start Discovery and wait for the device list to populate; confirm that the expected switches and routers appear.
4. Select one device and open the Config Backup tab to run a manual download, verifying that credentials and transfer method work.
5. Go to the IP Management view and import or create your first subnet so address tracking begins from a known baseline.
6. Enable the scheduler under Settings > Jobs to automate nightly configuration backups.

## Common Tasks

**Back up a device configuration on demand.** Select the device in the node list, open the Config Backup panel, and click Download Running Config. The saved copy appears in the version history with a timestamp you can restore from later.

**Map a new subnet.** Open Discovery, enter the range, and run the scan. Discovered nodes appear on the Topology tab, where you can drag them into position and save the layout.

**Find a free address in a crowded range.** Switch to IP Management, pick the subnet, and sort by status. Unused addresses are listed alongside assigned ones, with the hostname of whatever currently holds each lease.

**Set an alert for a down interface.** Right-click the interface in the monitor view, choose Alert Me, and pick the condition. Notifications then appear in the alert log and can be forwarded by email if SMTP is configured.

## FAQ

### Does Engineer Toolset 12 need an agent installed on the devices it monitors?

No. It communicates using standard protocols such as SNMP, SSH, and TFTP, so the managed routers and switches only need those services enabled and reachable from the Windows machine running the toolset.

### Can I schedule configuration backups to run automatically overnight?

Yes. The job scheduler under Settings > Jobs lets you define a recurring backup task with a start time and a device group, and it keeps each run in the version history for later comparison or restore.

### How does the topology map learn which devices are connected?

Discovery walks the configured address ranges and reads neighbor information from devices that support it. The resulting map reflects what was reachable at scan time, so rerunning discovery refreshes the picture after changes.

### Can I export the device inventory for a security audit?

The reporting view exports the current node list, interface details, and configuration metadata to CSV or PDF, which can be attached directly to audit documentation or handed to another team.

## Notes

Solarwinds Engineer Toolset is a product of Solarwinds Worldwide, LLC. Windows is a trademark of Microsoft Corporation. Product names and protocol references are used for identification only and remain the property of their respective owners.