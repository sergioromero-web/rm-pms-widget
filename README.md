# RM PMS · Zoho CRM widget

Rental Management PMS shown as a Web Tab inside Zoho CRM (tab **RM PMS**). It reads and
writes Zoho CRM data with the permissions of the user who opens it. No keys or servers.

Current version: **v0.9.2**

## Structure

| Path | What it is |
| --- | --- |
| plugin-manifest.json | Zoho widget manifest (Web Tab) |
| app/widget.html | The whole app: UI, logic and Zoho JS SDK calls |
| .github/workflows/ | Builds the uploadable zip on every push and release |

## Views

| View | What it is for |
| --- | --- |
| **Today** | Tenancies by stage, 5 key figures (incl. bookings to act on), CRM tasks (overdue / today / this week, mark done), the month at a glance, Today list, Next 30 days, data health summary |
| **Bookings** | RM booking requests from Deals: waiting for the landlord or the payment (hours waiting), confirmed with their tenancy, lost in the last 30 days |
| **Tenancies** | List with vetting, 5-step key gate bar (vetting, contract, deposit, inventory, first rent), overdue rent and data-gap dots; upcoming vacancies and deposits |
| **Tenancy page** | Stage bar, Next step with one-click actions, checks grouped by key gate, money, people and follow-up, property rules, month-by-month payments |
| **Landlords** | One card per landlord: onboarding checklist (live listings, VAT, preferences, inventory link, inventory, folder), active tenancies, rent, next payout, fee next month, pending actions |
| **Properties** | Next available date per property with a six-month timeline. From Spotahome bookings; manual Stargate blocks are not included yet |
| **Health** | Last run of the payments and availability syncs, open RM tasks, every data gap of tenancies and properties grouped by severity |
| **Finance** | Fee list for Finance incl. the First half line (Manual Invoicing sheet columns), landlord statements that reconcile, collections, fee revenue and deductions to review |

## Rules shared with the CRM functions

- **Key gate**: contract signed + deposit received + first rent paid + vetting Accepted (no vetting needed without a booking). Same rule as rm_daily_stages_and_tasks.
- **Automatic stages** every morning: Contract signed, Ready for move-in, Active, Ending, Closed. Changed by the team: Contract sent, Moved out, Cancelled.
- **Statements**: our fee only counts when it was really deducted, so rent - fee - VAT - other = paid. Same rule as rm_generate_statement.
- **Fees for Finance**: amount without VAT and with 21% Spanish VAT; landlord account Id from the booking.
- **Test records**: landlords whose name contains "test" are hidden unless Show test records is ticked.

## Data used

| Module | API name | Use |
| --- | --- | --- |
| RM Tenancies | RM_Tenancies | Tenancies, stages, checks, vetting, payment totals |
| RM Fee Lines | RM_Fee_Lines | Monthly fees, real deductions (Retool), Finance list |
| RM Properties | RM_Properties | Property rules, keys, insurance, preferences, availability (SG_ fields) |
| Installments | Installments | Tenant payins and landlord payouts (read only) |
| Booking Requests | Deals | Address, plan, first payment, vetting, contacts (read only) |
| Accounts | Accounts | Landlord VAT number, contact and folders |
| Tasks | Tasks | Open tasks created by rm_daily_stages_and_tasks |
| Case Management | Case_Management | Complaints of the booking (read only) |

## Related CRM functions

| Function | When | What it does |
| --- | --- | --- |
| rm_sync_tenancy_payments | Daily 07:00 | Payment totals and monthly fee lines from Installments |
| rm_sg_sync_all | Daily 07:00 | Next available dates from Spotahome bookings |
| rm_daily_stages_and_tasks | Daily 07:15 | Stages, key gate, vetting and tasks |
| rm_confirm_fees_from_payments | 24th, 07:30 | Fee really deducted, from the payments database via Retool |
| rm_fee_list_to_finance | 25th, 09:00 | Fee list and deduction confirmation to Finance |
| rm_monthly_statements | 6th, 09:00 | Landlord statements (PDF) when the month reconciles |
| rm_generate_statement | On demand | One landlord statement (Generate button) |

## Release a new version

1. Copy the new widget.html into app/ and check it is the right one.
2. Commit and push to main.
3. Tag the version (git tag v0.9.2, then git push --tags). GitHub Actions packs the widget and attaches the zip to the release.
4. Zoho CRM: Setup > Developer Hub > Widgets > RM PMS > Edit > upload the new zip > Save, then Ctrl + F5.

## Changelog

### v0.9.2 · 9 Dec 2026
- Bookings: landlord names shown; stays as compact ranges; no wrapped references.
- Short property names (street and number) in titles and the vacancy list.
- Availability parser reads open-ended free periods ("desde …") and short gaps marked not bookable.
- Tenancies table without the duplicated Booking column and without wrapped dates.
- Landlord cards: onboarding progress bar with only what is missing; dashes instead of 0,00 €.
- Health: one row per property instead of one per gap.
- Unit labels in Properties no longer wrap.

### v0.9.1 · 9 Dec 2026
- Tenancies are titled "Tenant · Property" everywhere (Today, stages, agenda, tables, tenancy page, Health, tasks); the record code and booking reference go underneath in grey. Search also finds tenant and property. Zoho record names are unchanged.

### v0.9.0 · 9 Dec 2026
- Today reorganised: key figures, then Today list (wide) with CRM tasks beside it, then tenancies by stage, then occupancy and the next 30 days. The month at a glance stays in Finance (Collections).
- Inter typeface with aligned figures; thin brand line on top of the header.
- Numbers: thousands separator always, no cents on headline figures; dates without the year when it is the current one.

### v0.8.0 · 9 Dec 2026
- Occupancy and vacancy: occupancy today, free unit-days and rent at risk in the next 90 days, properties ranked by money lost. Price = listing price in the CRM, else the rent of the last tenancy.
- Occupancy figure on Today and Properties; free days and cost on each property card.
- Stages coloured by phase (before move-in blue, during the stay green, after grey).
- Today list: colour and icon per category; icons on the key figures.
- One badge style across the app.
- Fallback: tag v0.7.0-candidate.

### v0.7.0 · 9 Dec 2026
- New tabs: Bookings (RM deals to act on, confirmed, lost) and Health (automations status and all data gaps).
- Today: CRM tasks created by rm_daily_stages_and_tasks, grouped by deadline, with Done.
- Key gate shown as 5 steps; inventory received now counts.
- Landlord onboarding checklist.
- "First half" fee lines go to the Finance list.
- "Show test records" removed: test records are always hidden.
- New visual system: white header with underline tabs, one brand colour, semantic status colours, three type sizes, counters on tabs.

### v0.6.0 · 3 Nov 2026
- Overview rebuilt as a dashboard; finance blocks moved to Finance, vacancies and deposits to Tenancies.
- New Properties view with a six-month availability timeline from Spotahome bookings.
- Data gaps by severity: money-blocking gaps in Today, collapsed summary on the overview, dots in the tenancy list.
- Tenancy page: Next step with one-click actions, detections, property panel, people and follow-up.
- Vetting is part of the key gate.
- Statements only count the fee that was really deducted.
- Calm visual system; test records hidden by default; "Sync payments now" removed.

### v0.3 · 29 Oct 2026
- Overview, Tenancies, Landlords and Finance views; live money figures; landlord statements with Generate.
