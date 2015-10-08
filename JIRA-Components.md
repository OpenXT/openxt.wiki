**DO NOT EDIT:** This page is no longer used and will not be migrated.

TO BE DELETED AFTER NEW JIRA SETUP

Some questions:

1. Does our JIRA instance support subcomponents so that we can arrange things hierarchically? A flat list will likely need to be vague to prevent the component list from getting too long.

(RP) Hierarchical components would be good, but are unfortunately a ten-year old enhancement request, https://jira.atlassian.com/browse/JRA-846

# Merged Component List

Tracker | Orig XT | OpenXT Proposed 
--------|---------|-----------------
 Audio | Audio | Audio
 | Build | Build System 
 | BVT | Automated Test 
 | Dev Infrastructure | Common Infrastructure
 | Device-model (qemu-dm) | Qemu 
 Documentation | Documentation | Docs - Dev Guide
 Documentation | Documentation | Docs - Admin Guide
 | Release Notes | Docs - Release Notes
 | HCL | Docs - HCL
 Hardware Support | Hardware Support and BIOS | OEM Hardware & BIOS
 | Host Installer | Installer 
 | hvmloader | hvmloader
 Input Devices | Input (keys, mouse, touchpad) | HID (Human Interface Device)  
 Linux FS | Domain 0 FS | Linux - Dom0 FS
 Linux Kernel | Domain 0 Kernel | Linux - Dom0 Kernel
 Linux Kernel |  Linux Guest Support | Linux - Guest Support
 Linux FS | Linux In-Guest Software | Linux - Guest Tools
 Network | NDVM | NDVM
 | Networking | Networking |
 | Non-VM | --deleted--
 | OEM | merged with "OEM Hardware & BIOS"
 | Open-Source Activities | --deleted--
 | OVF Import | OVF Import
 | Power Management | Power Management 
Security Policy | Security | Security
Management Policy | | --deleted--
 | SE Linux Policy | SE Linux & XSM Policy 
 | Service VM | Service VM SDK
 | Status Report | Status Report
 | Storage | Storage
Stubdom | Stub domain | Stub Domain
 | Supportibility | --deleted--
sync-client |  | sync-client 
 | Synchronizer XT | sync-server
 | Test cases | Test Case - Manual
 | Test cases | Test Case - Automated
 | Toolstack | Toolstack 
 | Touch | merge with HID
 | TPM / TXT | +1 Measured Launch (RP) per email comments from Phil
 | UIVM | UIVM
 | USB | USB |
 | User Interface (Client) | --delete--
 | V4V | IVC (Inter-VM Communication)
Video | VM Graphics - drmplugin and surfman (no PVM) | Graphics - Switched
Video | Graphics Passthrough (PVM) | Graphics - Passthrough (no PVM, discrete GPU only)
 | Windows 3rd Party drivers | --deleted--
 | Windows 3rd party software (not drivers) | Windows - App Compatibility
 | Windows Guest Support | Windows - Guest Support
 | Windows In-Guest Software | Windows - Guest Tools
Windows PV Drivers | Windows PV Drivers | Windows - PV Drivers
 | Xen Hypervisor | Xen Hypervisor
 | Windows Tools Installer | Windows Tools Installer

# JIRA Components
* Audio
* Build System
  * (KP) Added, as this is just as important as the code itself and should be tracked appropriately
* Hardware Support
* Input Devices
* Installer
  * [KP] Added, as there are known problems to be tagged against this
* Linux FS
  * [KP] This is ambiguous. Should this be Dom0 File System?
* Linux Kernel
  * [KP] This is ambiguous. Should this be Dom0 Kernel?
* *Management Policy*
  * [KP] Not sure what this ever really meant.
* Network
  * [KP] Should this be renamed to be specific to NDVM? Otherwise is ambiguous
* Passthrough Devices
  * [KP] Added to address direct passthrough, such as GFX/NIC/USB controller
* Security Policy
  * [KP] Should this be renamed to be Dom0 Security Policy, should it be broken down?
* Stubdom
* Sync-client
* Synchronizer
* TPM/TXT
* USB
* User Interface
* Video
  * [KP] Should this be renamed to something like "Switched Graphics"?
* Windows PV Drivers

# Original JIRA Components
Do not edit unless something was missed
* Audio
* Documentation
* Hardware Support
* Input Devices
* Linux FS
* Linux Kernel
* Management Policy
* Network
* Security Policy
* Stubdom
* Sync-client
* Synchronizer
* TPM/TXT
* USB
* User Interface
* Video
* Windows PV Drivers

# Old non-tracker component list provided by Ross

## Original XT Component List:

<pre>
ACPI / WMI

AMT - (RP) Drop
Audio
Build
BVT
Dev Infrastructure
Device model (qemu-dm)
Documentation
Domain 0 FS
Domain 0 Kernel
Graphics Passthrough (PVM)
Hardware Support and BIOS
HCL
Host Installer
hvmloader

Input (keys, mouse, touchpad)
Linux Guest Support
Linux In-Guest Software
NDVM
Networking
Non-VM
OEM
Open Source Activities
OVF import

Power Management
Release Note
Security
SELinux Policy
Service VM
Status Report
Storage
Stub domain
Supportibility
Synchronizer XT
Test cases
Toolstack
Touch
TPM / TXT
UIVM
USB
User Interface (Client)
V4V
VM Graphics - drmplugin and surfman (no PVM)
Windows 3rd party drivers
Windows 3rd party software (not drivers)
Windows Guest Support
Windows In-Guest Software
Windows PV Drivers
Xen Hypervisor
XenClient Tools Installer
</pre>

