# Lenovo 83QK RT722 SSDT test failure artifacts

Artifacts for omarchy-pkgs PR #97.

Files:
- `lenovo-83qk-rt722-ssdt-failed-sanitized.zip` — sanitized post-reboot logs/state from the failed RT722 SSDT override test.
- `lenovo-83qk-acpi-sanitized.zip` — sanitized ACPI dump from the machine, included again for convenience if present.

Sanitization:
- DMI serial/UUID and OEM Windows key strings redacted/omitted in the ACPI bundle.
- Hostname, local username, root PARTUUID/mapper IDs, MAC-like addresses, and local network IPs redacted in the failure log bundle.

Test summary:
- Booted `linux-ptl 7.0.3.arch1-10` test kernel.
- Lenovo-specific PR #97 kernel fixes were backed out in the test branch.
- Test kernel includes upstream `de67b4ea168f`-equivalent patch: `soundwire: slave: Don't register devices that are disabled in ACPI`.
- The requested `rt722-disable.asl` was installed as `/etc/initcpio/acpi_override/rt722-disable.aml`.
- Audio still did not work cleanly; logs show `rt722-sdca` `DPN_PortCtrl` failures and SoundWire `Program transport params failed: -61`.
- The RT722 SoundWire device still appears under `/sys/bus/soundwire/devices`.
- I do not see ACPI override / `Test rt722` SSDT evidence in the boot log; the bundle includes initramfs/UKI state checks showing the override may not have been embedded due to the distro mkinitcpio drop-in hooks.
