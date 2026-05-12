# Lenovo 83QK ACPI dump for omarchy-pkgs PR #97

This branch only hosts the sanitized ACPI dump archive requested in PR #97.

Archive: `lenovo-83qk-acpi-sanitized.zip`

Sanitization:
- DMI serial number and UUID are redacted.
- MSDM ACPI table is omitted because it contains the embedded Windows OEM product key.
- `acpidump-redacted.dat` is the original acpidump text with only the MSDM table block removed.

Machine/firmware summary:
- Manufacturer: LENOVO
- Product Name: 83QK
- Version: Yoga Slim 7 Ultra 14IPH11
- BIOS/Firmware: SHCN31WW, release 03/18/2026, platform firmware rev 1.31
