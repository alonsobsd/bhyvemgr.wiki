# What is bhyvemgr?

Bhyvemgr is a bhyve management GUI written in Freepascal/Lazarus on FreeBSD. It needs a bunch of tools mostly installed on base system and some installed from ports/packages. Currently it supports amd64 and aarch64. The main goal is to be a desktop user application to easily and quickly setup and run virtual machines on the FreeBSD host.

# User guide
* [First steps](first_steps)

* [Bhyvemgr interface](interface)

* [Creating a virtual machine](new_vm)

* [Global settings](global_settings)
  * [System](global_settings_system)
  * [Processor](global_settings_processor)
  * [Memory](global_settings_memory)
  * [ACPI](global_settings_acpi)
  * [Debugging](global_settings_debugging)
  * [TPM](global_settings_tpm)
  * [BIOS](global_settings_bios)
  * [x86](global_settings_x86)

* [Device settings](device_settings)
  * [Audio](device_settings_audio)
  * [Console](device_settings_console)
  * [Display](device_settings_display)
  * [Hostbridge](device_settings_hostbridge)
  * [Input](device_settings_input)
  * [LPC](device_settings_lpc)
  * [Network](device_settings_network)
  * [Passthru](device_settings_passthru)
  * [RNG](device_settings_rng)
  * [Share folders](device_settings_share_folders)
  * [Storage](device_settings_storage)
  * [USB](device_settings_usb)