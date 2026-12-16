# DJI Mavic Air (WM230) dji_sys — Unauthenticated Reboot / Power-Off / Power-Save

## Summary
An unauthenticated command in dji_sys of DJI Mavic Air (WM230) firmware 01.00.0620 allows an attacker associated with the drone's onboard Wi-Fi AP to reboot, power off, or enter power-save mode.

## Affected
- Product: DJI
- Model: Mavic Air (WM230)
- Firmware: 01.00.0620
- Component: dji_sys (`/system/bin/dji_sys`)
- Binary MD5: `66048f92377d87b4cfd33c025d6e2aa3`
- Entry point: UDP 9003 (sw_v2/DUML, cmd_set 0 / cmd_id 11)
- CWE: CWE-306, CWE-862

## Details
The handler has no peer or state check. A two-byte payload selects reboot, power-off, or power-save; the handler stops services and invokes the system reboot path. Any sender on the unauthenticated 9003 link can trigger it.

## Impact
Unauthenticated whole-device reboot; all network services are unavailable during the reboot (recorded recovery about 13-20 seconds).

## References
- https://github.com/ChockedInOxygen/mavic-air-dji_sys-reboot
- CVE ID: pending
