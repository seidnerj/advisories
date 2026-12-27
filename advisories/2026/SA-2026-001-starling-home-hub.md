# SA-2026-001: Starling Home Hub - authenticated root command injection and fleet-wide secrets in public firmware

| Field | Value |
|---|---|
| ID | SA-2026-001 |
| CVE | CVE-2026-159712 (issue 1) |
| Vendor | Starling Home LLC |
| Product | Starling Home Hub, model SHH-01 (Google Nest to Apple HomeKit bridge) |
| Affected | Firmware 2025.9.13 and earlier |
| Fixed | 2025.9.14 (test build 2025.9.14RC1) |
| Issue 1 | OS command injection, CWE-78. CVSS 3.1 AV:A/AC:L/PR:H/UI:N/S:U/C:H/I:H/A:H (6.8, Medium) |
| Issue 2 | Use of hard-coded credentials, CWE-798. No CVE requested (credentials are retired) |
| Status | Fixed. Coordinated disclosure. |
| Published | 2026-12-08 |
| Last updated | 2026-12-27 |

## Summary

The Starling Home Hub is a small always-on appliance that bridges Google Nest devices to Apple HomeKit. It exposes a local HTTP configuration API, and its update logic runs as root.

1. **Authenticated OS command injection leading to root code execution (CWE-78).** The `version` parameter of the local configuration API's firmware-update endpoint (`POST /api/starling/v1/firmware/update`) was placed into a root shell command without validation. A client on the local network that holds the owner-set configuration secret could run arbitrary commands as root. The same unvalidated value also reached a second code path (the update-install script), which the fix covers too.
2. **Fleet-wide third-party credentials in publicly downloadable firmware (CWE-798).** Firmware images are unauthenticated public downloads that are GPG-signed but not encrypted, so anyone can unpack them without a device. Shipped builds contained shared third-party production credentials: an Apple App Store Server API private key, and professional-monitoring service API tokens (production and sandbox).

Both issues are fixed in 2025.9.14.

The Starling Home Hub was discontinued in September 2025. It is still deployed and still receives firmware, and the vendor shipped this fix to existing units.

## Issue 1: authenticated OS command injection (CWE-78)

**Preconditions.** The attacker must reach the hub on the local network (the API is not exposed to the internet by default) and must authenticate with the owner-set configuration-lock secret. This is an authenticated, adjacent-network issue, not a pre-authentication internet-facing one.

**Impact.** Arbitrary command execution as root. A malicious or compromised device on the home network that has the configuration secret can take full control of the hub, persist on it, and tamper with the smart-home integrations it bridges.

**Fix.** 2025.9.14 validates the version value against a strict version pattern as the first step of the update handler, before any shell use. This closes both code paths.

This advisory deliberately omits the injection string and any proof of concept.

## Issue 2: fleet-wide credentials in public firmware (CWE-798)

The signature on the firmware proves authenticity only; it does not hide the contents. Because the embedded credentials were identical on every unit and sat in a world-readable image, they were exposed to anyone for as long as those images were public.

The vendor removed the credentials in 2025.9.14 and states that the associated services were wound down before the report (the monitoring integration ended in April 2026; the Apple key can only validate subscriptions that have all expired and gives no access to user data). This was not independently verified. Any credential published in firmware should be treated as compromised and revoked.

For similar products: do not embed shared secrets in client firmware; provision per-device credentials from a server after authentication, and assume signed-but-unencrypted public firmware is readable by anyone.

## Remediation

- Owners: confirm the hub runs firmware 2025.9.14 or later (Starling app, Advanced Settings). The update was delivered by automatic staged rollout.
- As general practice for any device with a local admin API: keep the configuration secret private and the hub on a trusted network segment.

## Timeline

- 2026-07-04: Both issues reported to the vendor.
- 2026-07-04: Vendor acknowledged; a former developer volunteered a fix.
- 2026-07-08: Vendor provided test build 2025.9.14RC1; fix verified on a live device (both code paths closed, credentials removed).
- 2026-07 (mid-month): Vendor's staged automatic rollout of 2025.9.14 to the fleet.
- 2026-07-29: CVE requested from MITRE. No assignment after two follow-ups; withdrawal requested on 2026-11-22, not acknowledged by MITRE.
- 2026-12-08: This advisory published.
- 2026-12-08: CVE requested from VulDB.
- 2026-12-25: VulDB assigned and published CVE-2026-159712 for issue 1.

The vendor was cooperative and fixed the issue quickly despite the product being discontinued.

## Credit

Jonathan Seidner (seidnerj). Testing was performed only on the researcher's own device.

## References

- CVE: https://www.cve.org/CVERecord?id=CVE-2026-159712
- VulDB: https://vuldb.com/vuln/465249

## Changelog

- 2026-12-08: Initial publication.
- 2026-12-27: Added CVE-2026-159712.
