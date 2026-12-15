[![GitHub Downloads][downloads-shield]][releases]
[![GitHub Latest Downloads][downloads-latest-shield]][releases]
[![GitHub Release][releases-shield]][releases]
[![GitHub Release Date][release-date-shield]][releases]
[![GitHub Activity][commits-shield]][commits]
[![Coverage][coverage-shield]][coverage]
[![License][license-shield]](LICENSE)
[![hacs][hacsbadge]][hacs]
[![discord][discord-shield]][discord]

# hass-opnsense

Join `OPNsense` with `Home Assistant`!

`hass-opnsense` uses [`aiopnsense`](https://pypi.org/project/aiopnsense/) as the backend client library to integrate OPNsense with Home Assistant.

Source and releases for `aiopnsense`:

* PyPI: <https://pypi.org/project/aiopnsense/>
* GitHub: <https://github.com/Snuffy2/aiopnsense>

A Discord server to discuss the integration is available. Click the Discord badge at the beginning of the page for the invite link.

## OPNsense Firmware Requirements

* Requires OPNsense Firmware 25.1+
* For OPNsense Firmware 25.1 through 26.1.0, the integration remains supported, but Firewall and NAT rule switches are not available.
* With OPNsense Firmware 26.1.1+, Firewall and NAT rule switches are available as well.

## Table of Contents

* [Installation](#installation)
* [Configuration](#configuration)
  * [Firewall Entry](#firewall-entry)
  * [CARP VIP Entry](#carp-vip-entry)
  * [Recommended CARP Topology](#recommended-carp-topology)
  * [OPNsense User](#opnsense-user)
  * [Granular Sync](#granular-sync)
  * [Basic Configuration](#basic-configuration)
  * [Options](#options)
* [Entities](#entities)
  * [Binary Sensor](#binary-sensor)
  * [Sensor](#sensor)
  * [Switch](#switch)
  * [Device Tracker](#device-tracker)
  * [CARP VIP Entities and Limitations](#carp-vip-entities-and-limitations)

* [Actions](#actions-services)
* [Replacing OPNsense Hardware](#replacing-opnsense-hardware)
* [Contributing](#contributing)

## Installation

This integration **replaces** the built-in OPNsense integration which only provides `device_tracker` functionality. Be sure to remove any associated configuration for the built-in integration **before** installing this replacement.

The deprecated OPNsense Home Assistant plugin is no longer supported or used by hass-opnsense.

This security-hardened fork is based on [the original integration](https://github.com/travisghansen/hass-opnsense). HACS installs the validated source from this fork's default branch. It does not need a GitHub release asset.

1. Create a Home Assistant backup before switching integrations.
2. If you have the upstream HACS integration installed, reconfigure any HTTP entries to use the final HTTPS management URL first. Remove the upstream package using HACS (keep your Home Assistant config entries), and install this fork before restarting Home Assistant. Both packages use the same custom component directory and cannot be managed together. Do not remove an existing upstream custom integration entry from Settings if you want to keep its entities and automations.
3. In HACS, open the three-dot menu and select **Custom repositories**.
4. Add `https://github.com/TheConAir/hass-opnsense` with type **Integration**.
5. Search for **OPNsense (TheConAir)** and download the default branch, `main`.

If only the built-in Home Assistant integration is configured, remove that built-in config entry first (after backing up and recording any related automations). Its configuration differs from the custom integration.

Once the integration is installed, be sure to restart Home Assistant. Restart option available under Developer tools.

| Developer Tools Page | Restart Home Assistant Popup |
| ------ | ------ |
| ![image](https://github.com/user-attachments/assets/95c324e5-73cb-42f9-8cd2-c4acc35c9711) | ![image](https://github.com/user-attachments/assets/bbb0ac00-1709-4206-9d59-eb47ca40390b) |

<details>
<summary><h3>Manual Installation</h3></summary>

Copy the contents of the custom_components folder to the Home Assistant config/custom_components folder and restart Home Assistant.

</details>

## Configuration

Configuration is managed entirely from the Home Assistant UI. Simply go to `Configuration -> Integrations -> Add Integration` and search for <ins>OPNsense</ins> in the search box.

### Firewall Entry

Choose **Firewall entry** to add a Firewall entry for each Node's own non-VIP IP address or hostname. This is the full integration: telemetry, interfaces, services, gateways, firmware, optional CARP data, actions, and switches follow the selected sync options. Existing entries remain Firewall entries automatically and require no migration.

### CARP VIP Entry

Choose **CARP VIP entry** for the shared CARP VIP IP address or hostname when you want read-only CARP visibility. A CARP VIP entry follows the active responder and exposes only the CARP entities described in [CARP VIP Entities and Limitations](#carp-vip-entities-and-limitations). Configure each physical node separately with a Firewall entry; the CARP VIP entry does not replace Firewall entries.

### Recommended CARP Topology

Use one Firewall entry per physical node and add the optional CARP VIP entry for the shared endpoint:

```text
Node A non-VIP IP/hostname       -> full Firewall entry
Node B non-VIP IP/hostname       -> full Firewall entry
Shared CARP VIP IP/hostname      -> optional read-only CARP VIP entry
```

Firewall entries are required for complete monitoring because a VIP endpoint cannot prove the health of a standby node.

### OPNsense User

Create a dedicated Home Assistant service user in OPNsense and grant only the privileges needed for your chosen sensors and controls. Avoid using a personal administrator account or granting `All pages` by default. Some privileges cover both status and configuration endpoints; even the required firmware privilege can authorize changes.

Create an API key for the dedicated user. OPNsense downloads a file containing the key and secret. Store it securely and do not share it in logs, screenshots, or issue reports. Use HTTPS with certificate verification enabled.

### Migrating to HTTPS

Before upgrading, use **Reconfigure** on each Firewall and CARP entry to save the final HTTPS address. Use the port that serves the API directly. An HTTP address stops setup until corrected. The integration never guesses a replacement port or follows a redirect. Reconfiguring the existing entry preserves its identity. If old logs were shared, rotate the API credentials and revoke exposed vouchers.

### Granular Sync

Either at the time of install or in the integration options, Granular Sync can be enabled. There, choose the categories to sync with HA as desired. If enabled, the <ins>OPNsense</ins> user can have more narrow permissions.

At minimum, the following permissions are required:

* Lobby: Dashboard
* Status: Interfaces
* System: Firmware

[The list of what other permissions are needed for the Granular Sync Options and for the Actions can be reviewed here.](docs/granular_permissions.md)

VPN Status Access provides sensors for instances visible in live status. Configuration Access adds the configured inventory and switches. See [VPN permissions](docs/granular_permissions.md#vpn-information-and-switches) for the privileges to grant for each VPN type.

### Basic Configuration

| Option | Required | Default | Description |
| --- | :---: | --- | --- |
| URL | ✅ | | The final HTTPS management URL, such as `https://router.example:8443`. Redirects are blocked. |
| Verify SSL Certificate | | True | Keep verification enabled. Use a trusted certificate matching the management hostname. |
| API Key | ✅ | | The API key of the OPNsense user created previously |
| API Secret | ✅ | | The API secret of the API key |
| Firewall Name | | Uses the `OPNsense hostname` | A custom name to be used for device and entity naming |
| Enable Granular Sync Options | | False | See [Granular Sync Options](#granular-sync) |

### Options

| Option | Default | Description |
| --- | --- | --- |
| Scan Interval (seconds) | 30 | Scan interval to use for state polling |
| Device Tracker Mode | Disabled | • Disabled<br>• Track all detected clients<br>• Track only selected clients |
| Device Tracker Scan Interval (seconds) | 150 | Scan interval to use for Neighbor entry (ARP and NDP) updates |
| Device Tracker Consider Home (seconds) | 0 | Seconds to wait until marking a Tracked client as Away after no Presence evidence is found:<br>• 0 : Disabled *(if a Tracked client has no Presence evidence during any given scan interval it is considered Away)*<br>• > 0 : Should be a multiple of the Device Tracker Scan Interval |
| Enable Granular Sync Options | False | See Granular Sync Options |

## Entities

Many entities are created by `hass-opnsense` for statistics etc. Due to the volume of entities, **many are disabled by default**. If something is missing, be sure to review the disabled entities as it is probably there.

### Binary Sensor

* System Notices present *(the circle icon in the upper right of the UI)*
* Firmware updates available

### Sensor

* System details (name, version, temp, boot time, etc.)
* pfstate details
* CPU details (usage, load, cores)
* mbuf details
* Memory details
* Filesystem usage
* Interface details (status, stats, pps, kbs, etc.) *[speeds are based on the `Scan Interval (seconds)` config option]*. Status distinguishes `up`, `down`, `disconnected` (no carrier), and `disabled`. Confirmed disconnected or disabled interfaces report zero traffic rates; missing or failed readings are unavailable.
* Gateways details (status, delay, stddev, loss, address)
* CARP VIP status (aggregate)
* CARP Interface status
* DHCP Leases issued by the Firewall (external DHCP services are excluded). Under Status Access, the Replacement repair [keeps registered DHCP lease sensors](docs/granular_permissions.md#dhcp-leases) for interfaces missing from the lease data.
* OpenVPN and Wireguard server and client stats
* IPsec phase 1 (IKE) connection status and traffic counters
* IPsec phase 2 (child SA) status with configured and negotiated traffic selectors, and traffic counters
* Certificates
* vnStat Metrics
* Speedtest last and average results (download, upload, latency)
* Unbound DNS Query Stats (queries, Blocked and Dropped per minute and over 24 hours, Blocked share, blocklist size, top domains, recently Blocked queries) *[all disabled by default; polled every 60 seconds once enabled; needs Unbound statistics enabled in OPNsense]*

### Switch

**All switches are disabled by default**

* Firewall Rules - enable/disable rules *(requires OPNsense Firmware 26.1.1+)*
* NAT Rules - enable/disable rules *(requires OPNsense Firmware 26.1.1+)*
* Services - start/stop services
* VPN Servers and Clients - enable/disable instances
* IPsec Connections - enable/disable connections
* Unbound blocklists - enable/disable blocklists

### Device Tracker

Entities are created for Tracked clients (machines on the network, identified by MAC address) to show whether they are connected to the network. This feature is disabled by default and can be enabled in the Options once the integration is installed.

The options flow supports three modes:

* Disabled
* Track all detected clients
* Track only selected clients

The selectable client list is built from the Firewall's current ARP and NDP Neighbor entries, so only recently seen clients appear automatically. Clients that are not currently visible can still be added manually by MAC address.

See [Device Tracker Guide](docs/device_tracker.md) for setup details, ARP and NDP behavior, and troubleshooting.

### CARP VIP Entities and Limitations

A CARP VIP entry creates only these read-only entities:

* **active responder:** the name of the Node currently answering through the VIP;
* **CARP VIP status:** aggregate CARP status reported by that active responder;
* **CARP VIP state:** one state sensor for each virtual IP keyed by VHID and subnet.

A CARP VIP entry does not expose node hardware telemetry, firmware/update entities, general interfaces, services, gateways, VPN, DHCP, firewall/NAT, SMART, disks, temperatures, device trackers, actions, or switches. The VIP cannot prove standby-node health; configure a Firewall entry for each Node when complete monitoring is required.

The persistent CARP maintenance switch remains on Firewall entries. Enabling maintenance through the VIP can move the VIP; a later disable request could then reach the other Node. Use the Node's own Firewall entry when changing maintenance mode.

### DNS Query Stats privacy

The DNS Recently Blocked sensor and `opnsense.get_dns_queries` include client names (usually DHCP host names) and the domains they queried. Attributes of the DNS Recently Blocked and top-domain sensors are not recorded in history. Diagnostics mask these clients and domains.

## Actions *(Services)*

Home Assistant users need administrator access for all `opnsense.*` actions, including DNS queries, and for switch commands and firmware installation. System automations without a user context can still run. Review who can trigger those automations. These checks do not hide sensor history. Restrict access to sensitive data separately.

Actions must resolve to exactly one loaded Firewall. With one Firewall, the target can be omitted. With multiple Firewalls, select a device or entity; when both are supplied, they must resolve to the same Firewall. To intentionally act on multiple Firewalls, use separate explicitly targeted actions in an automation.

* **opnsense.close_notice:** Close any open notices
* **opnsense.system_halt:** Halt the OPNsense system
* **opnsense.system_reboot:** Reboot the OPNsense system
* **opnsense.start_service:** Start an OPNsense service
* **opnsense.stop_service:** Stop an OPNsense service
* **opnsense.restart_service:** Restart an OPNsense service
* **opnsense.send_wol:** Send a Wake-on-LAN magic packet
* **opnsense.reload_interface:** Reload an OPNsense interface
* **opnsense.kill_states:** Kill all states for an IP address
* **opnsense.run_speedtest:** Run a speed test and return action response data
* **opnsense.get_vnstat_metrics:** Get vnStat metrics and return action response data
* **opnsense.get_dns_queries:** Get recent Unbound DNS queries, filtered by action, client or search text, and return action response data *(the Firewall keeps its last 1,000 queries)*
* **opnsense.generate_vouchers:** Generate Captive Portal vouchers
* **opnsense.toggle_alias:** Toggle, enable, or disable an alias
* **opnsense.toggle_interface:** Toggle, enable, or disable an interface (OPNsense 26.7.6+)

[How to use <ins>action response data</ins> in an HA script or automation](https://www.home-assistant.io/docs/scripts/perform-actions/#use-templates-to-handle-response-data)

## Replacing OPNsense Hardware

Hardware replacement may change a number of OPNsense areas including interfaces, services, gateways, disks, and others.

When a Firewall entry reports a Hardware ID mismatch, Home Assistant offers a fixable repair (the Replacement repair). Confirm it once the replacement hardware is reachable and is the intended Node. The repair selectively reconciles the registry with the replacement's entities: matching entities and devices retain their registry identity and customizations, entities absent from the replacement are removed, and new entities are created.

The repair preserves the URL, credentials, and options. A retry marker makes an interrupted repair resumable. Dashboards and automations remain intact for preserved entity IDs; review references to entities removed during reconciliation.

If Speedtest results cannot be read, the repair keeps existing Speedtest registry entries and reconciles the other readable entities. The kept sensors stay unavailable until the integration is reloaded after the results can be read again. If the Firewall confirms the Speedtest plugin is missing, the repair removes its sensors.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for the development setup and pull request process, [CODING_STANDARDS.md](CODING_STANDARDS.md) for the code and test standards, and [GLOSSARY.md](GLOSSARY.md) for the terms used in this project.

[commits-shield]: https://img.shields.io/github/last-commit/travisghansen/hass-opnsense?style=for-the-badge
[commits]: https://github.com/travisghansen/hass-opnsense/commits/main
[hacs]: https://hacs.xyz
[hacsbadge]: https://img.shields.io/badge/HACS-Custom-orange.svg?style=for-the-badge
[license-shield]: https://img.shields.io/github/license/travisghansen/hass-opnsense.svg?style=for-the-badge
[downloads-latest-shield]: https://img.shields.io/github/downloads-pre/travisghansen/hass-opnsense/latest/total?style=for-the-badge
[downloads-shield]: https://img.shields.io/github/downloads/travisghansen/hass-opnsense/total?style=for-the-badge&label=total%20downloads
[release-date-shield]: https://img.shields.io/github/release-date/travisghansen/hass-opnsense?display_date=published_at&style=for-the-badge
[releases-shield]: https://img.shields.io/github/v/release/travisghansen/hass-opnsense?style=for-the-badge
[releases]: https://github.com/travisghansen/hass-opnsense/releases
[discord]: https://discord.gg/bfF47sBw6A
[discord-shield]: https://img.shields.io/discord/1283169313653526559?style=for-the-badge&label=Discord&logo=discord&&logoColor=lightcyan&logoSize=auto&color=white
[coverage]: https://htmlpreview.github.io/?https://github.com/travisghansen/hass-opnsense/blob/python-coverage-comment-action-data/htmlcov/index.html
[coverage-shield]: https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Ftravisghansen%2Fhass-opnsense%2Fpython-coverage-comment-action-data%2Fendpoint.json&style=for-the-badge
