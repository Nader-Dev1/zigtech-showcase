# ZigTech Time Attendance

A cloud attendance platform for companies that run fingerprint / face terminals
across **multiple branches** — every punch lands in one dashboard, and monthly
attendance reports come out ready for payroll instead of being assembled by
hand from spreadsheets.

> **Live system:** https://zkteco-adms-attendance-dashboard.vercel.app
> **Book a demo:** https://zkteco-adms-attendance-dashboard.vercel.app/book
> **Contact:** zigtechcompany@gmail.com · WhatsApp +966568063384

This repository is a public product showcase. The production codebase is
private; what follows describes the product, its features, and its
architecture at a general level.

## The problem

Multi-branch companies usually end up with an attendance terminal in every
branch and no single source of truth:

- Punches live on separate devices, so HR chases exports branch by branch.
- Reports are rebuilt manually in Excel at month-end — slow and error-prone.
- Late, absent, and incomplete records are discovered after payroll, not
  during the month.
- Moving an employee between branches or departments breaks their history.

## The solution

ZigTech connects the terminals a company already owns to one cloud platform.
Devices push punches automatically, managers see every branch from a single
login, and reports are generated from the same live data — no manual
collection, no month-end spreadsheet merge.

## Features

- **ZKTeco ADMS integration** — compatible fingerprint/face terminals sync
  punches to the platform automatically over ADMS; no USB exports, no
  per-branch collection rounds.
- **Multi-branch management** — branches, departments, and employees managed
  centrally; each branch keeps its own devices and reports, with a combined
  company-wide view on top.
- **Flexible punch logic** — when no shift rules are configured, the first
  punch of the day counts as check-in and the last as check-out; duplicate
  punches within the same hour are ignored in calculations while the raw
  records are kept.
- **Attendance reports** — daily, weekly, monthly, and custom periods with
  filters by branch, department, employee, and date; summary indicators for
  attendance and lateness percentages, absence, and average hours.
- **Excel export & print** — organized, filtered Excel export and print/PDF
  output ready for management and payroll.
- **Employee assignment** — employees can be reassigned between departments
  and branches at any time, individually or in bulk, without losing history.
- **Arabic / English interface** — full RTL Arabic UI with an English option,
  light and dark themes, and a responsive layout for phone and desktop.
- **Public demo booking** — a landing page where companies request a demo via
  WhatsApp or email: https://zkteco-adms-attendance-dashboard.vercel.app/book

## How it works

1. **Devices sync** — ZKTeco terminals send punches to the platform via ADMS
   as they happen.
2. **Attendance appears instantly** — the dashboard shows presence, lateness,
   and absence per branch and department in near real time.
3. **Reports are ready** — filtered attendance records and summaries export
   to Excel or print for payroll and management.

## Architecture (general)

- **Web platform** — a modern full-stack web application (TypeScript) hosted
  on Vercel, serving the company/admin dashboards and the public booking page.
- **Device layer** — ADMS endpoints receive and acknowledge terminal traffic,
  so branches need no local server and no inbound network configuration
  beyond the device pointing at the platform.
- **Data layer** — a managed cloud database stores companies, branches,
  departments, employees, and raw punches; calculations (first/last punch,
  lateness, totals) run on top of the preserved raw records.
- **Multi-tenancy** — each company's data, branches, and user permissions are
  isolated from other companies on the platform.
- **Performance** — lightweight pages with lazy-loaded heavy modules
  (reports, device settings) so the dashboard stays fast on branch
  connections and phones.

See [docs/architecture.md](docs/architecture.md) for a slightly deeper,
still non-sensitive overview.

## Who it is for

Companies with one or many branches that use (or plan to use) ZKTeco
attendance terminals and want attendance, lateness, and payroll-ready
reports from a single place — retail, hospitality, logistics, clinics,
offices, and similar multi-site operations.

## Contact

- **Book a demo:** https://zkteco-adms-attendance-dashboard.vercel.app/book
- **Email:** zigtechcompany@gmail.com
- **WhatsApp:** +966568063384
