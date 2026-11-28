PCI module
==============

## Upstream

The canonical Composer package is **tuxudo/pci**. This GitHub repository may hold a working tree or PR branch against [tuxudo/pci](https://github.com/tuxudo/pci).

Provides the status of PCI devices.

Data can be viewed under the PCI Devices tab on the client details page or using the PCI list view.

Based on Thunderbolt module by tuxudo

Table Schema
---
* name - varchar(255) - Name of the PCI device
* device_id - varchar(255) - Device ID
* device_type - varchar(255) - PCI device type
* driver_installed - boolean - Is driver installed
* link_speed - varchar(255) - Link speed
* link_width - varchar(255) - Link width
* msi - boolean - Message Signaled Interrupts supported
* device_name - varchar(255) - Device name
* revision_id - varchar(255) - Revision ID
* slot_name - varchar(255) - Slot name
* subsystem_id - varchar(255) - Subsystem ID
* subsystem_vendor_id - varchar(255) - Subsystem vendor ID
* vendor_id - varchar(255) - Vendor ID
