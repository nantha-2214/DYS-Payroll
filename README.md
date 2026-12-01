# DYS Payroll

Single-file monthly payroll app for DYS (separate from the Contract Worker Payroll app).

- Key in days worked, sick leave and OT hours; allowance, PCB, medical, advance and other deductions
- **Thumb clock import** — attach the thumb clock `.xls` file; days worked and OT are calculated
  (work 8:00am–6:00pm with 1 hr lunch; Mon–Sat OT after 6:00pm; Sunday = rest day OT; whole hours, extra minutes dropped).
  Numbers can be typed over before applying. Staff are matched by their thumb clock nickname, remembered in Staff Master.
- **Government OT** (Employment Act 1955): hourly rate = Basic ÷ 26 ÷ 8; normal day ×1.5, rest day ×2, public holiday ×3
- **EPF** on earned basic + allowance; **SOCSO, EIS, Lindungan 24 Jam** on earned basic + allowance + OT (official wage bands)
- **PCB** calculated automatically (LHDN resident rates and reliefs; non-resident 30%) unless an amount is keyed in — an estimate, check with the LHDN e-PCB calculator
- Separate Half Day Leave field (each half day deducted at half the daily rate)
- Payslips: save or view as PDF (A5, or all payslips 2 per A4), or print; click any staff in the payroll list or saved records to open their payslip
- Click a line to highlight it, then move with the keyboard ↑ ↓ keys (Enter opens the payslip)
- Staff payroll list and saved records: view, or save as PDF / Excel — you choose where to save
- Admin login every time the app opens (with recovery code); welcome page; Back and Home buttons
- Dashboard colours: Green & Yellow, Yellow & Blue, Blue, Maroon & Gold

Works fully offline: the PDF and Excel tools are built into the file. Open `index.html` in Chrome or Edge.
All data is stored only in that browser — use **Settings → Backup** to keep a copy, and **Restore backup** to load your staff list.
**This repository contains no staff data. Never upload backup files here.**
