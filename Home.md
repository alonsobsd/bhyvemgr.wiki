# What is bhyvemgr?

Bhyvemgr is a bhyve management GUI written in Freepascal/Lazarus on FreeBSD. It needs a bunch of tools mostly installed on base system and some installed from ports/packages. Currently it supports amd64 and aarch64. The main goal is to be a desktop user application to easily and quickly setup and run virtual machines on the FreeBSD host.

# User guide
* [First steps](first_steps)

* [Bhyvemgr interface](interface)

* [Creating a virtual machine](new_vm)

* [Global settings](global_settings)
  * System
  * Processor
  * Memory
  * ACPI
  * Debugging
  * TPM
  * BIOS
  * x86

* [Device settings](device_settings)
  * Audio
  * Console
  * Display
  * Hostbridge
  * Input
  * LPC
  * Network
  * Passthru
  * RNG
  * Share folders
  * Storage
  * USB