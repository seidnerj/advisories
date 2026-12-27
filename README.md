# Security advisories

Advisories for vulnerabilities I found and reported through coordinated disclosure. Each one is published only after the vendor has fixed the issue or the disclosure window has ended.

| ID | Product | Issue | CVE | Status | Published |
|---|---|---|---|---|---|
| [SA-2026-001](advisories/2026/SA-2026-001-starling-home-hub.md) | Starling Home Hub SHH-01 | Authenticated root command injection; credentials in public firmware | CVE-2026-159712 | Fixed | 2026-12-08 |

## Disclosure policy

- Vendor first, privately. I follow a 90-day window from the first report, shorter when a fix ships sooner and longer by agreement.
- Where the vendor is a CNA, the CVE comes from the vendor; otherwise from a coordinator or another CNA.
- Advisories describe the issue, impact and fix. They do not include working exploits.

## Layout

- `advisories/<year>/SA-YYYY-NNN-<product>.md`: one file per advisory.
- IDs are `SA-YYYY-NNN`, assigned at publication in order and never reused. A withdrawn advisory keeps its file with `Status: Withdrawn` and a reason.
- [TEMPLATE.md](TEMPLATE.md): the template each advisory follows.

## Contact

See [SECURITY.md](SECURITY.md) for corrections and PGP.

## Disclaimer and Legal Notice

Product names, trademarks and registered trademarks named in these advisories belong to their respective owners. This repository is not affiliated with, endorsed by or sponsored by any vendor it names.

The advisories are provided "as is", for defensive purposes, without warranty of any kind. They reflect the information available at the time of writing; vendor statements are reported as made and are marked where they were not independently verified. Test only devices you own or are authorized to assess.
