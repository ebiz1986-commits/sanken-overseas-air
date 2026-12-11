# Sanken Overseas Air (SKOA Air) — User Manual

> An internal tracking system for managing Sanken's overseas air‑ticketing workflow,
> from ticket booking through flight status, PO/ERP entry, and payment.

This manual covers **every feature** of the portal. It is organised around the
people who use it and the order in which work flows through the system.

---

## 1. Who does what (role mapping)

The portal uses six internal **system roles**. Your job title maps to a role as
follows:

| Your job title | System role (login) | What you do in the system |
|---|---|---|
| **Logistics Officer** / **HO Administration Executive 02 (Ticketing Officer)** | **Admin 1** (`ADMIN1`) and/or **Agent** (`AGENT`) | Enter new ticket data (Stage 1) and update flight status (Stage 2) |
| **HO Administrative Executive** / **Senior Administrative Executive** | **Finance** (`FINANCE`) | Enter **PO details** and ERP/billing information (Stage 3) |
| IT / System owner | **Admin** (`ADMIN`) | Full access to everything, user management, deletions, integrations |
| Reporting / oversight | **Manager** (`MANAGER`) / **Super Admin** (`SADMIN`) | View dashboards and reports (read‑only reporting) |

> **In short:** Ticket data is entered by the **Ticketing Officer (Admin 1 / Agent)**.
> **PO details** are entered by the **HO / Senior Administrative Executive (Finance)**.

### Permission summary

| Action | Admin 1 | Agent | Finance | Admin | Manager |
|---|:--:|:--:|:--:|:--:|:--:|
| Create / bulk‑create tickets (Stage 1) | ✅ | — | — | ✅ | — |
| Update flight status (Stage 2) | ✅ | ✅ | — | ✅ | — |
| Enter PO / ERP details (Stage 3) | ✅ | — | ✅ | ✅ | — |
| Bulk PO assignment | ✅ | — | ✅ | ✅ | — |
| Mark payment done (Stage 4) | ✅ | — | — | ✅ | — |
| Request ticket deletion | ✅ | — | — | ✅ | — |
| Approve / reject deletions | — | — | — | ✅ | — |
| Manage users, projects, options, integrations | partial* | — | — | ✅ | — |
| SADMIN dashboard & reports | — | — | — | — | ✅ (SADMIN/Manager) |

\* Admin 1 can add users only by supplying a Master Admin's email and password to authorise the action.

---

## 2. Getting started

### 2.1 Logging in
1. Open the portal. You land on the **SKOA Air Portal** login screen.
2. Enter your **Email Address** (e.g. `name@sanken.com`) and **Password**.
3. Use the **Show / Hide** button to check your password before submitting.
4. Click **Login**.

If this is your first login (or your password was reset), you will see a message
that you **must change your password** and be taken to your account page.

### 2.2 Changing your password
1. Go to **My Account** (or **Settings** if you are an Admin) in the top navigation.
2. Open **Change Password**.
3. Enter your **Current Password**, then a **New Password (8+ characters)**, and **Confirm** it.
4. Save. The new password takes effect immediately.

### 2.3 The top navigation bar
- **Dashboard** – the main working area (tickets, metrics, workflow).
- **SADMIN Dashboard** – visible only to Super Admin / Manager (reporting).
- **Settings / My Account** – account settings; Admins see full system settings.
- Your current **role badge** is shown on the right.
- **Log Out** – ends your session.

### 2.4 Light / Dark mode
A theme toggle is available; the portal remembers your choice (light or dark) on
your device.

---

## 3. The ticket lifecycle (overview)

Every ticket moves through four stages. Each stage is done by a specific role and
unlocks the next.

```
 Stage 1  ─────────▶  Stage 2  ─────────▶  Stage 3  ─────────▶  Stage 4
 Ticket Entry        Flight Status        PO / ERP Entry       Payment
 (Admin 1 / Agent)   (Admin 1 / Agent)    (Finance)            (Admin 1 / Admin)
 passenger, project, departure/arrival,   PO number, PO date,  mark "payment done",
 PO#, invoice, rate   DEPARTED/NO_SHOW/    invoice amount,      payment date,
                      RESCHEDULED/CANCEL   PO status, remarks   receipt numbers
```

**Rules enforced by the system:**
- Stage 2 cannot be edited until **Stage 1 is complete**.
- Stage 3 cannot be entered until **Stage 2 is complete**.
- Once **Stage 3 is complete** the ticket is **locked** (`COMPLETED`) and Stage 2
  can no longer be edited (except by Admin / Admin 1).
- Payment (Stage 4) can only be marked once Stage 3 is complete.

A ticket's **status** is one of: `IN_PROGRESS` → `COMPLETED`.

---

## 4. Dashboard

The Dashboard is the home screen for all operational roles. It has two halves:
**summary metrics** at the top and a **ticket workspace** below.

### 4.1 Summary metrics (top cards & charts)
- **Total Arranged / Total Tickets** – count of tickets booked.
- **No Shows (Total)** – tickets that did not fly.
- **Update Required** – tickets waiting for the next stage action.
- **Total Paid (USD)** – value of completed/paid tickets.
- **Invoices Pending / POs Pending** – outstanding billing items with total value.
- **Workflow Completion / Workflow Progress** – how far tickets are through the 4 stages.
- **Status Distribution** – donut chart of flight statuses.
- **Project Ticket Costs / Cost Allocation** – spend per project, with
  **Allocated Budget**, **Total Spent (Paid)**, **Total Committed (Unpaid)**, and
  **Overall Utilization** / **Utilization Rate**.
- **Total Booked (30d)** – recent booking activity.

### 4.2 Ticket workspace
- **View filters:** All Tickets, All Statuses (In Progress / Completed), All Agents,
  All Ticket Types, All Projects.
- **Search** by invoice number or passenger name.
- **Flight Status** view and **Departure Flight** view for operational tracking.
- **Export** – download the current ticket list.
- Click any ticket to open its **Ticket Details** page.

### 4.3 Per‑ticket actions on the Dashboard
Depending on your role, each ticket row/card offers buttons to:
- **Create New Ticket** (Admin 1 / Admin) — see §5.
- **Update Flight Status** (Stage 2) — see §7.
- **Enter PO / ERP details** (Stage 3) — see §8.
- **Mark Payment** (Stage 4) — see §9.

---

## 5. Stage 1 — Creating tickets (Ticketing Officer: Admin 1 / Admin)

Click **New Ticket** on the Dashboard. The form supports **Single** and **Bulk**
entry modes.

### 5.1 Fields
**Passenger & assignment**
- **Passenger Name** *(required)*
- **Passport Number** *(required, must be unique)* — the system blocks duplicates
  unless the passport is on the **Bypass list** (see §11.4).
- **Job Category** (as per visa) — from the configurable dropdown.
- **Re; Company** — auto‑filled from the first selected project; editable.
- **Project(s)** *(required, select all that apply)* — a ticket can cover several
  projects. See §12 for how this affects entitlement.
- **Project‑specific PO Numbers** (optional) — enter a PO per project; these are
  combined into the ticket's PO number.
- **Subcontractor entitlement applied** — tick when this ticket counts against a
  subcontractor's agreed ticket allowance.

**Ticket details**
- **Ticket Type** (One Way / Return, from dropdown).
- **Ticket Arranged Date**.
- **Travel Agent** — pick from the list, or add a new agent inline.
- **Route** (from dropdown).
- **Approved Rate** and **Currency** (USD default).

**Flight dates**
- **Departure Date**, **Arrival Date**, initial **Flight Status** (defaults to PENDING).

**First‑attempt attachments**
- **Air Ticket Booking Form (ATBF)** — upload an image/PDF **or** paste a
  SharePoint / web link.
- **First Attempt Invoice** — upload or paste a link.
- **First Invoice Number / Date** — can be auto‑detected (see §5.4).

### 5.2 Live entitlement check
As you choose a company and project(s), an **Entitlement Balance** panel appears
showing, **for each project**:
- **Total Initial** allowance, **Previously/Used This Month**, **This Ticket**, and
  **Net Remaining**.
- A **monthly reset** or **project‑period** badge.
- Clear warnings if the ticket **exceeds the allowance** or the **entitlement
  period has expired**. You can still save, but it is recorded as "exceeded".

### 5.3 Bulk entry
Switch to **Bulk** mode to add many passengers at once:
- Add a row per passenger (Passenger Name, Passport Number, Approved Rate, Job Category).
- Shared fields (company, project, agent, route, dates) apply to the whole batch.
- The system rejects duplicate passport numbers **within the batch** and against
  existing tickets.

### 5.4 AI invoice scan (OCR)
When you upload an invoice image/PDF, the portal can **auto‑detect the invoice
number** for you. Always verify the detected number and correct it if needed.

### 5.5 Auto‑saved drafts
Your entry is auto‑saved as a draft on your device while you work, so you won't
lose data if the page reloads. You can **discard the draft** to start fresh.

### 5.6 Editing Stage 1 later
Open a ticket and use **Edit Ticket Details** to correct Stage 1 information
(same fields as above).

---

## 6. Ticket Details page

Clicking a ticket opens its full record:
- **Header** – passenger, flight status, approved cost.
- **Agent Flight Update (Stage 2)** panel.
- **Other Attempt (Rescheduled Flight)** panel, if the flight was rescheduled.
- **PO / billing** details (Stage 3) and **Payment** details (Stage 4).
- **Additional Documents** – attach new files or links at any time.
- **Document previews** – inline image preview; PDFs and SharePoint/web links are
  shown with the right icon and open in a new tab.
- **Notes / Remarks** and **Tasks** attached to the ticket.
- **Request Deletion** (Admin 1 / Admin) — see §10.

---

## 7. Stage 2 — Flight Status update (Ticketing Officer: Admin 1 / Agent / Admin)

From the Dashboard or Ticket Details, open **Update Flight Status**.

- **Departure Date** is shown (read‑only here).
- **Actual Arrival Date** — enabled only once the flight has **DEPARTED** and the
  departure date has passed.
- **Flight Status** — choose one of:
  - **PENDING** – not yet travelled.
  - **DEPARTED** – flew as planned (enter actual arrival date).
  - **NO SHOW** – passenger did not travel.
  - **RESCHEDULED** – rebooked for a new date.
  - **CANCELLED** – ticket cancelled.

### 7.1 Re‑booking / cancellation (2nd attempt)
If you select **NO SHOW** or **RESCHEDULED**, an orange **Re‑booking /
Cancellation Details** panel appears:
- **Rescheduled Departure Date** *(required)* — cannot be before the original.
- **New Ticket Amount**, **New Travel Agent**, **New Ticket Issued Date** *(required)*.
- **2nd Ticket Actual Arrival Date** and **2nd Flight Status**.
- **2nd Attempt Invoice Number / Date** and a **2nd Attempt Invoice scan/upload**
  (with OCR auto‑detect, or paste a SharePoint link).

When a second attempt exists, Stage 2 is only considered complete once the 2nd
attempt invoice number is filled in.

Your changes auto‑save as a draft; you'll be asked to **confirm** before the
update is written.

---

## 8. Stage 3 — PO / ERP entry (HO Administrative Executive / Senior Administrative Executive: Finance)

> This is where the **PO details** are entered. Stage 2 must be complete first.

Open the ticket's **PO / ERP** panel and enter:
- **PO Number** (and project‑specific PO numbers where applicable).
- **PO Date**.
- **Invoice Date** and **Invoice Amount**.
- **PO Status** — **Pending PO Approval** or **Payment Done**.
- **PO Remarks / Notes** (optional).
- If **Payment Done** is selected here: **Payment Date**, **Payment Invoice /
  Receipt Numbers**, and **Travel Agent**.

The system tracks the **first‑attempt** and **second‑attempt (other)** invoices
separately. When **all required billing fields** are present for every invoice on
the ticket, Stage 3 is marked **complete**, the ticket becomes **COMPLETED**, and
it is locked.

### 8.1 Bulk PO assignment (by invoice number)
Finance can assign a PO to **all tickets that share an invoice number** in one
action:
1. Open the **PO Status Dashboard** / **Update Invoice Group**.
2. Enter the **Invoice Number** reference.
3. Fill PO Number, PO/invoice dates, amount(s), PO status, remarks.
4. Submit — every matching ticket (first‑ or second‑attempt) is updated together,
   and each is auto‑completed if all its billing details are now present.

---

## 9. Stage 4 — Payment status (Admin 1 / Admin)

Once Stage 3 is complete, mark payment:
- Set **PO Status** to **Payment Done**.
- Enter **Payment Date** (defaults to today) and **Payment Invoice / Receipt
  Numbers**; optionally update the **Travel Agent**.

Marking payment on one ticket also updates **all other tickets that share the same
invoice number**, so grouped invoices settle together.

---

## 10. PO Status Dashboard

A dedicated view for billing/PO work shows, per ticket/group:
- **PO Code**, **Invoice Cost**, **Passport No**.
- **Approval & Billing Details**: PO Number, Invoice Number, PO Status, Payment
  Date, Payment Invoice / Receipt Numbers.
- **Update Invoice Group** — the bulk PO action described in §8.1.

Use this screen to see what is **Pending PO Approval** vs **Payment Done** and to
clear outstanding billing quickly.

---

## 11. Deletions

Tickets are never deleted directly. Instead:
1. **Admin 1 or Admin** opens a ticket and clicks **Request Deletion**.
2. The request is queued as **Pending**.
3. **Admin only** reviews pending **Deletion Requests** and either **Approves**
   (the ticket and its tasks/history are permanently removed) or **Rejects** it.

---

## 12. Entitlements explained (subcontractor ticket allowances)

Each project can grant a number of tickets ("slots") to a subcontractor/company.

- **One ticket = one visit = one slot.** If a ticket covers several projects, that
  single slot is **split evenly** across them (e.g. 2 projects → 0.5 each).
- **Cycle types:**
  - **Project Period** – a fixed allowance over N months from a start date; the
    system warns when the period has **expired**.
  - **Monthly** – the allowance resets each calendar month.
- Only tickets with **"Subcontractor entitlement applied"** ticked count against
  the allowance.
- The entitlement panel (§5.2) checks **every** selected project and flags any that
  would be exceeded.

The **SADMIN Dashboard** (§13) shows the full entitlement picture across projects
and companies, including **Remaining Allowance** and **Exceeded By**.

---

## 13. SADMIN Dashboard (Super Admin / Manager — reporting)

Read‑oriented reporting and oversight:
- **Project‑wise Ticket Distribution** and **Project‑Wise Distribution** charts.
- **High‑Value Travels Summary**.
- **F‑2 Invoice Summary Tables** with **Export CSV**.
- **Travel Cost Allocation by Company** — Actual Cost per project, budget
  utilisation, and **Exceeded By** figures.
- **Project Management** overview.
- **System Database Backup & Local Export** / **Instant Manual GCP Export** —
  see §14.7.

---

## 14. Settings (Admin)

Admins open **Settings**; non‑admins see a limited **My Account**.

### 14.1 My Account
- **Change Password** (all users).

### 14.2 User management (Admin)
- **Add Profile/User** — set Email, Full Name, Password, and **Role**:
  - **Admin 1**, **Agent**, **Manager** (view reports and dashboard),
    **Finance**, **Admin** (full access).
- **Admin 1** can add a user only by entering a **Master Admin's email and
  password** to authorise it.
- Remove users as needed. New users are typically asked to change their password
  on first login.

### 14.3 Projects & entitlements (Admin)
- **Add Project** with name, company, and **Initial Entitlements / Starting Ticket
  Entitlements** per company.
- Choose the **Entitlement Cycle Type** — **Project Period** (set period in
  months + start date) or **Monthly**.
- Review the **Entitlement Deductions History** per project.

### 14.4 Dropdown options (Admin)
Manage the values that appear in the ticket forms. Categories:
- **Ticket Type**, **Travel Agent**, **Route**, **Re; Company**, **Currency**,
  **Job Category (as per visa)**.
- **Add New Option** to a category; existing options are listed with counts.

### 14.5 Bypass passports (Admin)
- **Add Passport to Bypass List** to allow a passport number that would otherwise
  be rejected as a duplicate (e.g. legitimate repeat travel). Remove entries when
  no longer needed.

### 14.6 SharePoint integration (Admin)
- **Enable SharePoint Automatic Exporter**.
- Set the **SharePoint Site URL** and **Destination Library**.
- **Test** the connection and review **sync logs**.

### 14.7 Google Drive integration & backup (Admin)
- **Enable Google Drive Automatic Exporter**; link an account and set the
  **Destination Folder**.
- **Database Backup & Export** — download a backup file (projects, tickets, users,
  options, etc.) or run an **Instant Manual GCP Export**.
- Review **Google Drive Synchronization History** / backup logs.

---

## 15. Tasks & notes

On any ticket you can:
- Add **Notes / Remarks**.
- Create **Tasks** (to‑dos) against the ticket, update their status, and remove
  them. Tasks are removed automatically if the ticket is deleted.

---

## 16. Common messages & troubleshooting

| Message | What it means / what to do |
|---|---|
| "Only Admin 1 or Admin can create tickets." | Your role can't create tickets. Ask a Ticketing Officer/Admin. |
| "Admin 1 Entry (Stage 1) must be completed before Agent Update." | Finish Stage 1 before updating flight status. |
| "Agent Update (Stage 2) must be completed before Entering ERP SYSTEM." | Finish Stage 2 before entering PO details. |
| "Stage 3 is already completed and locked." | The ticket is finalised; ask an Admin if a change is truly needed. |
| "A ticket with Passport Number '…' already exists." | Passport must be unique — add it to the **Bypass list** if a repeat is valid. |
| "Attachments are too large… exceeds 1MB limit." | Upload smaller/compressed PDFs or images, or paste a SharePoint link instead of the file. |
| "Entitlement Limit Exceeded" / "Entitlement Period Expired" | The subcontractor's allowance is used up or out of date; confirm before proceeding. |
| "Current password is incorrect." | Re‑enter your current password when changing it. |
| Session dropped to the login screen | Your session expired — log in again. |

---

## 17. Quick reference by role

**Ticketing Officer (Logistics Officer / HO Administration Executive 02 → Admin 1 / Agent)**
1. Log in → **Dashboard**.
2. **New Ticket** → fill passenger, passport, project(s), company, PO, rate, route,
   dates, upload ATBF + first invoice (Stage 1).
3. After travel: **Update Flight Status** → DEPARTED / NO SHOW / RESCHEDULED /
   CANCELLED; add rescheduling + 2nd invoice if needed (Stage 2).

**HO Administrative Executive / Senior Administrative Executive (→ Finance)**
1. Log in → **Dashboard** or **PO Status Dashboard**.
2. For tickets with Stage 2 complete: enter **PO Number, PO Date, Invoice Date,
   Invoice Amount, PO Status, Remarks** (Stage 3).
3. Use **Update Invoice Group** to assign a PO across all tickets on one invoice.

**Admin 1 / Admin (payment & oversight)**
- Mark **Payment Done** with payment date and receipt numbers (Stage 4).
- Request / approve deletions; manage users, projects, options, and integrations.

**Manager / Super Admin (reporting)**
- Use the **SADMIN Dashboard** for distribution, cost allocation, entitlement, and
  F‑2 invoice reports; export CSV and run backups.

---

*End of manual.*
