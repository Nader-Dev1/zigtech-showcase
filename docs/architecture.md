# ZigTech Time Attendance — Architecture Overview

A general, non-sensitive description of how the platform is put together.
Implementation details, credentials, and customer data are intentionally not
part of this showcase.

## Components

```
ZKTeco terminals (per branch)
        │  ADMS push (punches, device heartbeat)
        ▼
┌──────────────────────────────────────────────┐
│  Web platform (TypeScript, hosted on Vercel) │
│  • ADMS receiver endpoints                   │
│  • Company / branch / platform dashboards    │
│  • Reports engine + Excel/print export       │
│  • Public demo-booking page (/book)          │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
        Managed cloud database
   companies · branches · departments
   employees · raw punches · users/roles
```

## Design decisions

- **Push, not poll.** Terminals initiate ADMS traffic to the platform, so a
  branch needs no local server, no static IP, and no inbound firewall rules —
  the device just needs internet access and the platform address.
- **Raw punches are never thrown away.** Calculation rules (first punch in,
  last punch out, same-hour duplicates ignored) run over preserved raw
  records, so reports can be regenerated if rules change.
- **Branch-first data model.** Employees belong to a company and are assigned
  to a branch and department; reassignment is a data change, not a migration,
  and history stays attached to the employee.
- **Tenant isolation.** Every query is scoped to a company; platform admins,
  company admins, and branch-level users see only what their role allows.
- **Lightweight front end.** Heavy modules (reports, device administration)
  load lazily; everyday pages stay small and fast on mobile connections.
- **Bilingual by default.** Arabic RTL and English interfaces share the same
  screens, including localized month names in reports.

## Report flow

1. Manager picks a period (daily / weekly / monthly / custom) and filters
   (branch, department, employee, search).
2. The platform computes per-employee check-in/out, total hours, lateness,
   and status from raw punches.
3. Results render as a summary dashboard plus an attendance-records table,
   and export to an organized Excel file or print/PDF.
