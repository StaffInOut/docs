# StaffInOut — Documentation

The specification behind [StaffInOut](https://staffinout.com): workforce attendance without biometrics. This repository holds the product documentation and the REST API reference — not the application source, which is private.

118 pages, Turkish and English, built with [Mintlify](https://mintlify.com).

## What is in here

| Folder | Content |
|---|---|
| `getting-started/` | Registration, organisation setup, inviting team members |
| `attendance/` | Locations, login strategies (dynamic QR, static QR, PIN, form), device management, visitor access |
| `workforce/` | Employees, shifts, leave management, routes |
| `reports/` | Activity log, timesheets, leave balances, route compliance |
| `organization/` | Members, settings, billing, subscriptions |
| `api/` | Endpoint-by-endpoint REST reference: auth, access, employees, shifts, reports, pagination, error codes |
| `technical/` | Architecture, deployment, environment variables |
| `legal/` | Privacy and documentation audit notes |
| `tr/` | Turkish translation of the full set |

## Running locally

```bash
npm i -g mint
mint dev
```

Preview at `http://localhost:3000`.

## API conventions worth knowing

- All datetimes are stored in **UTC**; organisation-scoped responses return ISO strings with the organisation's offset.
- Datetime filters sent in are interpreted as UTC and never re-shifted server-side, so filtering stays deterministic.
- Every resource is scoped to an organisation; pagination is cursor-based.

---

BS Digital Teknoloji A.Ş. · İstanbul
