PCI module
==============

## Upstream

The canonical Composer package is **tuxudo/pci**. This GitHub repository may hold a working tree or PR branch against [tuxudo/pci](https://github.com/tuxudo/pci).

Inventories PCI devices as exposed by macOS (`/usr/sbin/system_profiler SPPCIDataType -xml`) — named devices macOS lists, not a complete hardware scan of every PCI device/function on the machine.

Data can be viewed under the PCI Devices tab on the client details page or using the PCI list view.

Based on Thunderbolt module by tuxudo

Installation
---

This fork keeps the Composer name `tuxudo/pci`. Requiring `tuxudo/pci` alone installs the upstream package, not this fork — to use this repository, copy/link it into `local/modules/pci` or explicitly select this source in Composer. Add `pci` to `MODULES` in `.env`, run `php please migrate`, then rebuild/reinstall the MunkiReport client package so Macs download the preflight script. Server deploy alone does not update existing Macs.

Verify after a check-in on the PCI Devices tab/listing. If the tab is empty, run `sudo /usr/sbin/system_profiler SPPCIDataType -xml` on the Mac: no hardware and unavailable/unparseable profiler output both produce no rows, and processing an empty snapshot clears previous rows.

Table Schema
---
* id - Row ID
* serial_number - varchar(255) - Client serial number
* name - varchar(255) - Name of the PCI device
* device_id - varchar(255) - Device ID
* device_type - varchar(255) - PCI device type
* driver_installed - boolean - Is driver installed
* link_speed - varchar(255) - Link speed
* link_width - varchar(255) - Link width
* msi - boolean - Message Signaled Interrupts supported (stored, but not selected by the client-tab endpoint or shown in the fleet listing)
* device_name - varchar(255) - Device name
* revision_id - varchar(255) - Revision ID
* slot_name - varchar(255) - Slot name
* subsystem_id - varchar(255) - Subsystem ID
* subsystem_vendor_id - varchar(255) - Subsystem vendor ID
* vendor_id - varchar(255) - Vendor ID
