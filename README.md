# Tublease - Odoo 19 Enterprise Implementation Guide

## Edition: Odoo 19 Enterprise

With Enterprise, the following key modules are available out-of-the-box:

| Enterprise Module | Tublease Need |
|---|---|
| **Subscription** | Rental monthly billing, recurring payments, renewal management |
| **Helpdesk** | Support tickets, SLA tracking, customer portal |
| **WhatsApp** | CRM/Sales/Support messaging via WhatsApp Business API |
| **Sign** | Digital contract signing with audit trail |
| **Documents** | Organized customer document folders, workspace management |
| **Rental** | Hot tub rental management, pickup/return scheduling |
| **Field Service** | On-site delivery/cleaning/repair scheduling |
| **Studio** | No-code UI customization (add fields, modify views, automations) |

This eliminates the need for 5+ full custom modules compared to Community edition.

---

## Module-by-Module Mapping

### 1. CRM & Lead Management (Pages 10-14)

**Odoo Modules:** `crm` + `whatsapp` (Enterprise) --> Messaging and lead generate 

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Lead capture from WhatsApp, website, social media, referrals | **YES** - `whatsapp` auto-creates leads, website forms, email gateway | Configure WhatsApp channel |
| Lead source tagging (Ads, WhatsApp, Instagram, Referral, Website) | **YES** - UTM sources | Add custom source values |
| Mandatory fields: name, phone, inquiry type, location | Partial | Use **Studio** to make fields required + add `inquiry_type` selection |
| Photo/video attachments on leads | **YES** - chatter | None |
| Lead qualification fields (Rent vs Buy, model interest, luxury range, rental duration) | NO | **Studio**: add `inquiry_type`, `model_interest`, `luxury_range`, `rental_duration`, `installation_date` fields on `crm.lead` |
| Auto-move to "Qualified" when fields filled | NO | `base_automation`: server action on field change |
| WhatsApp messaging (brochures, quotations from CRM) | **YES** - `whatsapp` | Configure message templates |
| Follow-up reminders if lead inactive X days | **YES** - Activities | Configure planned activities |
| Template messages (WhatsApp + Email) | **YES** | Configure templates in WhatsApp & Email |
| Separate pipelines: Sales, Long-term Rentals, Short-term Rentals, Repairs | **YES** - Sales Teams | Configure 4 sales teams with pipelines |
| Pipeline stages: New > Qualified > Quotation Sent > Negotiation > Won/Lost | **YES** | Configure stages per team |
| Auto-create delivery task on "Won" | NO | `base_automation` server action |
| Facebook Ads > WhatsApp button > lead creation | Partial | WhatsApp webhook captures incoming; FB Ads needs Zapier or custom webhook |
| Lost reason tracking | **YES** | Configure lost reasons |
| CRM reports: source conversion, lead time, team performance | **YES** | Built-in reporting |

**Custom work:** Minimal - mostly Studio field additions + automated actions. No custom module needed.

- Use **Studio** to add custom fields on `crm.lead`
- Use `base_automation` for stage transition actions
- Configure WhatsApp templates for lead nurturing

---

### 2. Inventory & Purchasing (Pages 3, 7-9)

**Odoo Modules:** `stock` + `purchase` + `product` + `barcodes`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Track hot tubs by serial number | **YES** - Serial tracking | Enable "By Unique Serial Number" on products |
| Purchase orders, supplier info, delivery timelines | **YES** - `purchase` | None |
| Update inventory on receipt | **YES** - stock receipts | None |
| Tub statuses: New, Used, Reserved, To Repair, Rented, Sold, Upcoming, To Order | Partial - Odoo uses locations/routes | **Custom field** `tub_status` on `stock.lot` |
| Serial number history (purchase, rental, delivery, return, repairs) | Partial - stock moves tracked | **Custom smart buttons** on serial form |
| Parts inventory with quantities & consumption | **YES** - storable products | Track parts as separate category |
| Low stock notifications | **YES** - reordering rules | Configure min stock rules |
| Barcode scanning | **YES** - `barcodes` module | None |
| Inventory reports & dashboard | Partial | **Custom dashboard** for tub status views |

**Custom Module Needed:** `tublease_inventory`
- `tub_status` selection field on `stock.lot` with automatic transitions
- Dashboard: Available / Reserved / Rented / Under Repair counts by model
- Smart buttons on serial form linking to all related records (contracts, cleanings, repairs)

---

### 3. Quotations (Pages 4, 15-16) --> Quote needed some customization 

**Odoo Modules:** `sale_management` + `sale_subscription` + `sign`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Sales quotation (one-time / installment) | **YES** | None |
| Rental quotation (monthly subscription) | **YES** - `sale_subscription` | Configure recurring plan templates |
| After-rental purchase quotation | **YES** | Create quote template |
| Quotation from CRM lead | **YES** - `sale_crm` | None |
| Lifecycle: Draft > Sent > Viewed > Accepted > Converted > Cancelled | **YES** - Enterprise tracks "Viewed" via portal | None |
| Send via WhatsApp | **YES** - `whatsapp` | Configure template |
| Send via Email | **YES** | Built-in |
| Reserve serial/inventory on quotation | Partial | Small customization to flag serial on quote creation |
| Auto-create contract on acceptance | **YES** - subscription auto-created | Configure subscription template |
| Digital signing on quotation | **YES** - `sign` module | Configure sign request template |
| Payment link (Stripe) on quotation | **YES** - `payment_stripe` | Configure Stripe provider |
| Quotation expiry reminders | **YES** | Configure validity + activities |
| Notify sales rep on view/sign | **YES** - portal tracking | Built-in |

**No custom module needed.** Use Enterprise Subscription + Sign + WhatsApp for full coverage.

---

### 4. Contracts (Pages 4, 17-18)

**Odoo Modules:** `sale_subscription` + `sign` + `documents`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Rental Contract | **YES** - `sale_subscription` = recurring contract | Configure subscription plans |
| Sales Contract | **YES** - Sales Order | None |
| Installment Contract (payment plan) | Partial | **Custom** payment schedule logic on sales order |
| Digital signing with audit trail | **YES** - `sign` module | Configure sign templates |
| Auto inventory reservation on signing | Partial | `base_automation` on subscription confirmation |
| Auto customer profile enrichment | NO | `base_automation` server action |
| Contract PDF storage in customer folder | **YES** - `documents` module | Configure workspace folders |
| Delivery trigger on contract activation | NO | `base_automation` on subscription state change |
| Google Calendar push on contract | Partial - `google_calendar` | `base_automation` to create calendar event |

**Minimal custom work needed:**
- Installment payment schedule (split invoice logic) - can be done via **custom module** or extending `sale_subscription`
- Automated actions for inventory reservation and delivery triggers
- Google Calendar event creation automation

---

### 5. Rental Operations (Pages 4, 20-22)

**Odoo Modules:** `rental` + `sale_subscription` + `field_service`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Monthly subscription billing | **YES** - `sale_subscription` | Configure recurring invoicing |
| Stripe recurring payments | **YES** - `payment_stripe` + subscription auto-charge | Configure payment token saving |
| Serial assignment at delivery | **YES** - `rental` tracks serial per rental | Configure rental flow |
| Monthly auto-invoicing | **YES** - subscription cron | Built-in |
| Failed payment retry + WhatsApp reminder | Partial - invoice reminders exist | **Custom** Stripe webhook for failed charge + WhatsApp notification |
| Add/remove services mid-subscription | **YES** - subscription line editing | None |
| Cleaning scheduling from contract (recurring) | Partial - `field_service` | **Custom** recurring task generation linked to subscription |
| Pickup/return workflow with deposit refund | **YES** - `rental` pickup/return | Extend with deposit tracking |
| Collections dashboard (failed payments) | Partial - invoice aging exists | **Custom** dashboard or use accounting reports |
| Month-to-month auto-switch after min term | Partial | **Custom** logic on subscription end action |

**Custom work needed:**
- Failed payment Stripe webhook handler + WhatsApp auto-notification
- Recurring cleaning task generation from subscription
- Deposit tracking and refund workflow
- Collections dashboard (extend accounting views)

---

### 6. Sales Operations (Pages 4-5, 32-33)

**Odoo Modules:** `sale_management` + `sale_stock` + `helpdesk`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Sales quotation > contract > invoice | **YES** | None |
| Installment payment plans | Partial | **Custom** installment schedule on sales order |
| Inventory update on delivery | **YES** - stock delivery | None |
| Warranty tracking (start = delivery date) | Partial | **Studio**: add `warranty_start`, `warranty_end`, `warranty_status` fields |
| Warranty certificate generation | NO | **Custom** QWeb report template |
| After-sales support tickets | **YES** - `helpdesk` module | Configure helpdesk team for after-sales |

**Minimal custom work:**
- Installment plan logic (auto-split invoices)
- Warranty fields via Studio + warranty PDF report template

---

### 7. Rental & Sales Client Profiles (Pages 23-31, 34-37)

**Odoo Modules:** `contacts` + `documents` + Studio

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Basic info: name, phone (WhatsApp link), email | **YES** | WhatsApp link via `whatsapp` module |
| Address: unit/villa, community, area, map link | Partial | **Studio**: add Dubai address fields |
| Rental details: model, chiller, start, period, end, pickup date | Partial - subscription data exists | **Custom view** pulling from `sale_subscription` |
| Financial summary: monthly amount, deposit, payment method | Partial - from subscription/invoices | **Custom computed fields** on `res.partner` |
| Subscription status: this/last month, next payment, auto-retry | Partial - subscription dashboard exists | **Custom** stat buttons or page |
| Serial number (linked from delivery) | Partial | Smart button linking to `stock.lot` |
| Documents folder: agreements, ID, reports | **YES** - `documents` module | Configure workspace per customer |
| Payment monitoring table (month-by-month) | Partial - invoice list exists | **Custom** embedded list view |
| Internal notes | **YES** - chatter | None |
| History log (automated) | **YES** - chatter tracks changes | None |
| Customer status tags (Active Rental / Previous / Lead) | Partial | **Studio**: computed tag field |
| Dashboard widgets on profile | NO | **Custom** stat buttons |

**Custom Module Needed:** `tublease_client_profile`
- Extended `res.partner` form with Tublease-specific tabs:
  - Tab 1: Customer Overview (address fields, rental/sales summary, financial summary)
  - Tab 2: Subscriptions & Contracts (linked subscription data, payment table)
  - Tab 3: Documents (via `documents` module workspace)
  - Tab 4: Notes & History
- Smart buttons: Subscriptions, Contracts, Invoices, Tickets, Deliveries, Cleanings
- Computed financial summary fields
- Many fields can be added via Studio instead of code

---

### 8. Cleaning & Maintenance (Pages 5, 39-42)

**Odoo Modules:** `field_service` + `project`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Recurring cleaning job auto-generation | Partial - `field_service` recurring tasks | **Custom** cron linking subscription to recurring field service tasks |
| On-request cleaning job creation | **YES** - field service task | None |
| Job assignment to technician | **YES** - `field_service` | None |
| Google Calendar sync with location links | **YES** - `field_service` has map integration | Configure Google Calendar sync |
| Water change logging (date, cleaner, photos, chemicals) | NO | **Custom** model `tublease.water_change` or extend task with custom fields |
| Next water change calculation (every 3 months) | NO | **Custom** computed field + alerts |
| Cleaning invoice auto-generation | **YES** - `field_service` can auto-invoice | Configure time & material invoicing |
| Staff performance metrics | **YES** - `field_service` reports | Built-in |
| Cleaning dashboard | Partial | **Custom** dashboard or extend field service views |

**Custom Module Needed:** `tublease_cleaning`
- Recurring task generator linked to rental subscriptions
- Water change tracking model (date, technician, photos, chemicals, notes)
- Next water change computed date + alert
- Custom dashboard for cleaning KPIs

---

### 9. Repairs & Support (Pages 5, 43-45)

**Odoo Modules:** `helpdesk` + `repair` + `field_service`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Ticket creation (from delivery, cleaning, customer request, WhatsApp) | **YES** - `helpdesk` + `whatsapp` | Configure helpdesk WhatsApp channel |
| Ticket fields: client, serial, issue type, priority, technician | **YES** - `helpdesk` | Configure custom fields via Studio |
| Issue types: Pump, Leak, Heater, Electrical, Jets, Accessories | **YES** - helpdesk ticket types/tags | Configure categories |
| Priority levels: Low/Medium/High/Urgent | **YES** - built-in priority | None |
| Ticket workflow: Open > In Progress > Completed > Closed | **YES** - helpdesk stages | Configure stages |
| SLA tracking | **YES** - `helpdesk` SLA policies | Configure SLA rules |
| Google Calendar sync for repair visits | **YES** - `field_service` + `google_calendar` | Link helpdesk to field service |
| Parts tracking linked to inventory | **YES** - `repair` module | Link repair orders to helpdesk tickets |
| Photos/PDF repair report | **YES** - `field_service` worksheet | Configure worksheet template |
| Client profile integration (repair history) | **YES** - helpdesk shows per-customer | Built-in |
| Chargeable repair invoicing | **YES** - `helpdesk` invoicing + `repair` | Configure billing on close |
| Technician performance dashboard | **YES** - `helpdesk` dashboard | Built-in |

**No custom module needed.** Enterprise Helpdesk + Field Service + Repair covers all requirements.

- Configure helpdesk teams (Repairs, Support)
- Set up SLA policies per priority
- Link `field_service` for on-site visits
- Use `repair` for parts consumption tracking
- Add custom fields via Studio (serial number link, issue subcategories)

---

### 10. Payments & Invoicing (Pages 5-6, 46-49)

**Odoo Modules:** `account` + `payment_stripe` + `sale_subscription`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Invoice generation for rentals, sales, cleaning, repairs | **YES** | Auto from subscriptions, sales, field service, helpdesk |
| Stripe payment integration | **YES** - `payment_stripe` | Configure provider |
| Direct Debit / Bank Transfer / Cash | **YES** - payment methods | Configure payment journals |
| Recurring Stripe subscription charges | **YES** - subscription auto-charge via saved payment token | Configure tokenization |
| Auto-retry failed payments | Partial - payment reminders | **Custom** Stripe webhook for retry + WhatsApp alert |
| Send invoice via email | **YES** | Built-in |
| Send invoice via WhatsApp | **YES** - `whatsapp` | Configure invoice WhatsApp template |
| Payment status tracking (Paid/Pending/Overdue/Failed) | **YES** | Built-in |
| Deposit & refund management | Partial | **Custom** deposit product + refund workflow |
| Installment schedule management | Partial | **Custom** split invoice logic |
| Payment dashboard (KPIs, aging, collections) | **YES** - accounting reports | Use built-in aged receivable + custom filters |

**Custom work needed:**
- Stripe webhook handler for failed payment retry + auto-notification
- Deposit tracking product and refund workflow
- Installment schedule generator

---

### 11. WhatsApp Integration (Page 50)

**Odoo Module:** `whatsapp` (Enterprise)

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| CRM lead creation from WhatsApp | **YES** | Configure WhatsApp channel → CRM |
| Send quotations/contracts via WhatsApp | **YES** | Configure message templates |
| Send invoices/payment links via WhatsApp | **YES** | Configure templates |
| Helpdesk ticket creation from WhatsApp | **YES** | Configure WhatsApp → Helpdesk |
| Template messages with variables | **YES** | Create templates in WhatsApp Business Manager |
| Auto-nurture on stage changes | **YES** | `base_automation` + WhatsApp send action |

**No custom module needed.** Full coverage with Enterprise WhatsApp module.

- Set up WhatsApp Business Account with Meta
- Configure message templates (quotation, invoice, reminder, welcome, follow-up)
- Link to CRM, Sales, Helpdesk channels
- Set up automated sending via `base_automation`

---

### 12. Email Integration (Page 51)

**Odoo Module:** `mail` + `mass_mailing`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Lead creation from email | **YES** - mail gateway | Configure incoming mail server |
| Send quotations via email | **YES** | Built-in |
| Send contracts via email | **YES** | Built-in |
| Send payment links via email | **YES** | Built-in |
| Email marketing | **YES** - `mass_mailing` | Install module |

**No custom work needed.** Configure email servers and templates.

---

### 13. Google Calendar Integration (Pages 4-5, 18)

**Odoo Modules:** `google_calendar` + `field_service`

| Requirement | Odoo Coverage | Custom Work |
|---|---|---|
| Delivery scheduling to Google Calendar | **YES** - field service tasks sync | Configure `field_service` + Google Calendar |
| Pickup scheduling | **YES** | Same |
| Cleaning route scheduling with location | **YES** - `field_service` has map/routing | Configure address on tasks |
| Repair visit scheduling | **YES** - helpdesk → field_service | Link helpdesk tickets to field service |

**No custom module needed.** Field Service + Google Calendar covers all scheduling needs.

---

## Custom Modules Summary (Enterprise)

With Enterprise, only **3 custom modules** are needed (vs 12 with Community):

| # | Module Name | Priority | Effort | Description |
|---|---|---|---|---|
| 1 | `tublease_inventory` | High | Medium | Tub status field on serials, status transitions, tub dashboard |
| 2 | `tublease_client_profile` | High | Medium | Extended customer form with Tublease tabs, computed financials, smart buttons |
| 3 | `tublease_cleaning` | Medium | Medium | Recurring cleaning task generator, water change tracking model |

### Additional Customizations (No separate module - via Studio + Automations)

| Area | Method | Details |
|---|---|---|
| CRM custom fields | **Studio** | inquiry_type, model_interest, luxury_range, rental_duration |
| CRM automations | `base_automation` | Auto-qualify, auto-create delivery task on Won |
| Warranty fields | **Studio** | warranty_start, warranty_end, warranty_status on sale.order |
| Warranty certificate | **QWeb Report** | Custom PDF report template |
| Installment plans | **Server Action** | Auto-split invoice logic on sales order |
| Deposit tracking | **Configuration** | Deposit as product + refund workflow |
| Stripe failed payment retry | **Server Action** | Webhook endpoint + auto-retry cron |
| Recurring cleaning from subscription | `base_automation` | Auto-create field service task on subscription renewal |
| Dubai address fields | **Studio** | unit, community, area fields on `res.partner` |
| Customer tags | **Studio** | Computed status field (Active/Previous/Lead) |

---

## Implementation Phases (Enterprise)

### Phase 1: Foundation (Weeks 1-2)
1. **Odoo Enterprise setup** - Install Enterprise on Odoo.sh or self-hosted
2. **Install & configure modules:** CRM, Sales, Subscription, Inventory, Purchase, Accounting, Contacts, Rental, Helpdesk, Field Service, WhatsApp, Sign, Documents, Google Calendar, Stripe Payment
3. **Company configuration:** Tublease info, UAE localization (`l10n_ae`), AED currency, fiscal year
4. **Products setup:** Hot tub models (serial tracked), parts (storable), services (cleaning, delivery, installation, chiller rental)
5. **User roles & access:** Sales team, technicians, admin, accounting

### Phase 2: CRM & Sales Configuration (Weeks 3-4)
6. **CRM setup:** 4 sales teams/pipelines (Sales, Long-term Rental, Short-term Rental, Repairs)
7. **Studio customizations:** CRM custom fields, warranty fields, address fields
8. **Automated actions:** Lead auto-qualification, delivery task on Won, stage notifications
9. **WhatsApp setup:** Meta Business Account, message templates, channel configuration
10. **Email templates:** Quotation, contract, invoice, reminder templates
11. **Subscription plans:** Monthly rental plans, pricing tiers, auto-invoicing config

### Phase 3: Custom Development (Weeks 5-7)
12. **`tublease_inventory`** - Tub status field, dashboard, serial smart buttons
13. **`tublease_client_profile`** - Extended partner form, tabs, computed fields, smart buttons
14. **`tublease_cleaning`** - Water change model, recurring task generator, cleaning dashboard
15. **Installment logic** - Invoice splitting server action
16. **Warranty certificate** - QWeb PDF report

### Phase 4: Operations & Integration (Weeks 8-9)
17. **Helpdesk configuration:** Teams, SLA policies, ticket types, WhatsApp channel
18. **Field Service setup:** Task types (delivery, pickup, cleaning, repair), Google Calendar sync
19. **Stripe configuration:** Payment provider, tokenization, webhook endpoint for failed payments
20. **Documents workspace:** Customer folder structure, auto-filing rules
21. **Sign templates:** Rental contract, sales contract, installment agreement

### Phase 5: Testing & Go-Live (Weeks 10-12)
22. **End-to-end testing:** Full rental workflow, sales workflow, cleaning, repair flow
23. **Data migration:** Existing customers, tubs, contracts (if any)
24. **User training:** Sales team, technicians, admin
25. **Go-live & support**

**Total timeline: ~12 weeks** (vs 16 weeks with Community)

---

## Odoo Enterprise Modules to Install

```
# Core Business
crm                     # CRM & Lead Management
sale_management          # Sales & Quotations
sale_crm                 # CRM-to-Sales link
sale_stock               # Sales-Inventory integration
sale_subscription        # Subscription & Recurring Billing
stock                    # Inventory/Warehouse
purchase                 # Purchase Orders
purchase_stock           # Purchase-Inventory link
account                  # Accounting & Invoicing
l10n_ae                  # UAE Localization

# Enterprise Key Modules
rental                   # Rental Management
helpdesk                 # Support & Tickets
whatsapp                 # WhatsApp Business Integration
sign                     # Digital Signing
documents                # Document Management
field_service            # On-site Service Management
studio                   # No-code Customization

# Payments
payment_stripe           # Stripe Payment Provider

# Communication
mail                     # Email
mass_mailing             # Email Marketing

# Scheduling & Operations
google_calendar          # Google Calendar Sync
calendar                 # Calendar
project                  # Project/Task Management
repair                   # Repair Orders

# Tools
base_automation          # Automated Actions
barcodes                 # Barcode Scanning
contacts                 # Contact Management
website                  # Website
website_crm              # Website Lead Forms
board                    # Custom Dashboards
spreadsheet_dashboard    # Dashboard Builder
```

---

## Enterprise vs Community Comparison

| Area | Community (12 custom modules) | Enterprise (3 custom modules) |
|---|---|---|
| Rental billing | Full custom subscription engine | `sale_subscription` built-in |
| Helpdesk | Full custom ticket system | `helpdesk` built-in |
| WhatsApp | Full custom Meta API integration | `whatsapp` built-in |
| Contract signing | Third-party integration | `sign` built-in |
| Document management | Custom folder system | `documents` built-in |
| Rental management | Full custom rental module | `rental` built-in |
| Field operations | Custom scheduling | `field_service` built-in |
| UI customization | All code-based | Studio for many changes |
| Custom dev effort | ~16 weeks | ~12 weeks |
| Custom modules | 12 modules | 3 modules |
| Maintenance burden | High | Low |

---

## Cost Considerations

| Item | Details |
|---|---|
| Odoo Enterprise License | Per user/month (check odoo.com for current pricing) |
| Odoo.sh Hosting | Included with Enterprise or self-host |
| Custom Development | 3 modules + configurations (~12 weeks) |
| Stripe Fees | ~2.9% + 30¢ per transaction |
| WhatsApp Business API | Per-conversation pricing from Meta |
| Google Workspace | For Calendar sync (if not already) |

**Enterprise is strongly recommended for Tublease** - the subscription, helpdesk, WhatsApp, rental, and field service modules alone save months of custom development and ongoing maintenance.
