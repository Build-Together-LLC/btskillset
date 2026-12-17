---
name: hrms-modules
description: >
  Module-by-module guide to Frappe HRMS covering both the HR process and the code, for HR,
  payroll, leave, expenses, recruitment, performance, shift and attendance, tax and benefits,
  and tenure. Trigger on "how does HRMS handle X", "where in code is payroll / leave /
  attendance", "which HR doctype", or any Frappe HR design or development question. For
  ERPNext use erpnext-modules; for the framework use frappe-modules.
---

# HRMS Modules

Frappe HR 16.60.0 in this bench. The desk shows nine modules, but the code does not: only
`hr` and `payroll` contain doctypes. The other seven are workspaces that group doctypes
physically stored under `hrms/hr/doctype`. Confirmed by listing that tree (126 doctypes) and
`hrms/payroll/doctype` (45).

Source: "Getting Started with Frappe HR and Payroll",
https://www.youtube.com/playlist?list=PLQGFK8RiEPSLNgjFU11IbC12huIlrsP0Q.

## Where things actually are

| Desk module | Code path |
|---|---|
| HR, Leaves, Expenses, Recruitment, Performance, Shift and Attendance, Tenure | `hrms/hr/doctype` |
| Payroll, Tax and Benefits | `hrms/payroll/doctype` |

`regional/india` holds the India-specific payroll overrides. Check there before changing tax
logic, because it replaces the generic calculation.

## HR core

- `employee` is the master everything else links to. The org chart comes from its `reports_to`
  field; leave it empty and the chart is flat.
- `employee_onboarding`, `employee_transfer`, `employee_promotion` and `employee_separation`
  are their own doctypes that update the Employee. Editing the Employee directly loses the
  history.
- Each lifecycle stage has a template doctype listing tasks, owners and due dates.

## Leave

Leave Type → Leave Period → Leave Policy → Leave Allocation → Leave Application.

- `leave_period` bounds the year. `leave_policy` bundles allocations per grade.
- `leave_control_panel` allocates in bulk from filters. Prefer it over one-by-one.
- `leave_allocation` holds the balance. `leave_ledger_entry` records every change, and reports
  read the ledger.
- `leave_encashment` pays out unused leave through payroll. `leave_block_list` stops leave on
  named dates.
- Leave Type flags decide carry-forward, earned accrual and leave without pay. LWP is what cuts
  payable days in payroll.

## Attendance and shift

- `attendance` is one record per employee per day. `attendance_request` is the employee's
  correction.
- `holiday_list` is assigned on the Employee. Attendance is never marked on a holiday.
- `shift_type` carries start, end and the late/early grace that attendance uses.
  `shift_assignment` binds it to an employee. `shift_request` lets the employee ask for one.
- `shift_schedule` generates assignments for a repeating pattern.
- `employee_checkin` stores raw punches. Auto-attendance turns them into `attendance` using the
  shift rules.

## Expenses

- `expense_claim_type` maps each category to an expense account. Set it with the accounts team
  first, or claims have nowhere to post.
- `expense_claim` is the employee's submission. `employee_advance` pays money out first and is
  cleared against a later claim through `expense_claim_advance`.

## Recruitment

Staffing Plan → Job Opening → Job Applicant → Interview → Job Offer → Appointment Letter.

- `staffing_plan` is the headcount budget. `job_opening` is one vacancy against it.
- `interview_type` and `interview_round` are required setup. `interview_feedback` records the
  score.
- `job_offer` carries the terms. On acceptance it leads to the Employee. Creating the Employee
  directly orphans the recruitment record.
- `appointment_letter` and its template produce the letter.

## Performance

- `appraisal_cycle` defines the period. `appraisal_template` sets the KRAs and goals.
- `appraisal` is the employee's review. `employee_performance_feedback` captures input from
  others. The score weighs goal completion, self appraisal and feedback.

## Payroll — 45 doctypes

Path: `hrms/payroll/doctype`. Salary Component → Salary Structure → Salary Structure
Assignment → Payroll Entry → Salary Slip.

- `salary_component` is an Earning or a Deduction with an account and flags: depends on payment
  days, is tax applicable, round to nearest integer, accrual component.
- An accrual component accumulates and is paid later through `additional_salary`.
- `salary_structure` is the template. `salary_structure_assignment` binds it to one employee
  for a period. No assignment, no slip.
- `payroll_entry` generates the slips for a period and posts the accrual journal. It reads
  payable days from attendance and LWP.
- A structure flagged "salary slip based on timesheet" pays from submitted Timesheets instead.
- `employee_incentive`, `retention_bonus` and `gratuity` each create an `additional_salary` on
  submit, which the slip picks up.
- `salary_withholding` blocks one employee's slip for a chosen month without touching the
  structure.

## Tax and benefits

- The income tax component is a Deduction flagged "variable based on taxable salary" and "is
  income tax component". The amount comes from `income_tax_slab`, not from manual entry.
- `employee_tax_exemption_category` sets the ceiling, `employee_tax_exemption_sub_category` the
  line, and `employee_tax_exemption_declaration` the employee's claim. Proof amounts follow at
  period end.
- A component flagged as a flexible benefit is forced to an accrual earning. Employees allocate
  it; payout goes through the benefit claim, not the monthly slip.
- India tax rules are overridden in `hrms/regional/india`. Change tax there, not in the generic
  payroll code.

## Tenure

The workspace groups the lifecycle doctypes already listed under HR core: onboarding,
transfer, promotion, separation and exit clearance. There is no separate code module.
---
