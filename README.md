# DYS Payroll

Single-file monthly payroll app for DYS (separate from the Contract Worker Payroll app).

- Key in days worked, sick leave and OT hours; allowance, PCB, medical, advance and other deductions
- **Attach Clock File** (menu) and **Calculate Salary** page — attach the thumb clock `.xls` file and it is applied straight away:
  every person is put in the staff list by their **clock number** (the number before the name), days worked and OT go into the payroll
  (work 8:00am–6:00pm with 1 hr lunch; Mon–Sat OT after 6:00pm; Sunday = rest day OT; whole hours, extra minutes dropped),
  and each staff's salary, EPF, SOCSO, EIS, Lindungan 24 Jam, PCB and net pay are shown. New clock numbers are marked
  "add full name & basic" — add them once in Staff Master; after that the number is matched automatically.
- **Government OT** (Employment Act 1955): hourly rate = Basic ÷ 26 ÷ 8; normal day ×1.5, rest day ×2, public holiday ×3
- **EPF** on earned basic + allowance; **SOCSO, EIS, Lindungan 24 Jam** on earned basic + allowance + OT (official wage bands)
- **PCB** calculated automatically (LHDN resident rates and reliefs; non-resident 30%) unless an amount is keyed in — an estimate, check with the LHDN e-PCB calculator
- Paid Public Holiday days (paid, not counted as absent)
- Separate Half Day Leave field (each half day deducted at half the daily rate)
- Payslips: save or view as PDF (A5, or all payslips 2 per A4), or print; click any staff in the payroll list or saved records to open their payslip
- Click a line to highlight it, then move with the keyboard ↑ ↓ keys (Enter opens the payslip)
- Staff payroll list and saved records: view, or save as PDF / Excel — you choose where to save
- Staff payroll list opens in a short view (EPF, SOCSO, EIS, PCB and net on screen); "Show all columns" for the full list
- New month starts automatically on the 1st (can be switched off in Settings); Saved Records are kept
- Any change to contribution rates or payroll settings asks "Are you sure?" first
- Foreign-worker SOCSO (1.25%) is paid by the employer
- Staff Master: add more Groups and Designations ("➕ Add new…" in each list)
- Settings → Delete all staff data (type DELETE to confirm)
- Admin login every time the app opens (with recovery code); welcome page; Back and Home buttons
- Dashboard colours: Green & Yellow, Yellow & Blue, Blue, Maroon & Gold

**Download for offline use:** [DYS-Payroll.html (latest)](https://github.com/nantha-2214/DYS-Payroll/releases/latest/download/DYS-Payroll.html) — save it, then double-click to open in Chrome, Edge or Safari. No internet needed after download.

Works fully offline: the PDF and Excel tools are built into the file.
All data is stored only in that browser — use **Settings → Backup** to keep a copy, and **Restore backup** to load your staff list.
**This repository contains no staff data. Never upload backup files here.**
