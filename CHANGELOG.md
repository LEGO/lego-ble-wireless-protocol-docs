# Change Log

## 2026-12-08 — LWP 3.1.00

Version bump to LWP 3.1.00, bringing the documentation up to the latest protocol revision.

- **Advertising:** Expands system-type and device-ID assignments; packet format is unchanged.
- **Hub properties and messages:** Adds battery, charging, speaker, and variant properties, plus GATT messages for hub commands and Bluetooth/BLE discoverability and advertising.
- **Hub actions and alerts:** Adds reboot/soft-reset actions and notifications, and alerts for gyro busy, battery condition, and high temperature; removes the production-only shutdown action.
- **Motor control:** Adds direction inversion, PID settings, and stall control; clarifies position-command semantics.
- **Error codes:** Changes `0x02` from MACK to NACK.
- **Deprecated/unused definitions:** Removes obsolete protocol definitions.
