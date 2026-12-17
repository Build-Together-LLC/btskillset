---
name: frappe-hr-decisions
description: >
  Judge and decide Frappe HR and Payroll design questions the way the "Getting Started with
  Frappe HR and Payroll" series (23 chapters) teaches them: org setup, recruitment, employee
  lifecycle, attendance, leave, expense and advance, payroll processing, tax, benefits and
  performance. Trigger on "how do we set up payroll / leave / attendance / shifts / tax /
  appraisal in Frappe HR", "salary structure vs additional salary", "expense claim",
  "recruitment flow", or any HR process-design choice. For ERPNext stock/accounts use
  erpnext-functional-decisions; for the HR mobile app see the note at the bottom.
---

# Frappe HR Decisions

Decide HR design from the rules taught in "Getting Started with Frappe HR and Payroll".
State the setup sequence, because in HR the order is the decision — most doctypes refuse to
work until the one before them exists.

Source: https://www.youtube.com/playlist?list=PLQGFK8RiEPSLNgjFU11IbC12huIlrsP0Q
Captions are auto-generated. Two chapters had no caption (marked below).

## Setup first (Ch 1, 2)

- Frappe HR needs ERPNext installed: payroll accounting entries post through ERPNext's chart
  of accounts.
- Masters before employees: Company, Department, Designation, Branch, Employment Type,
  Holiday List.
- Org chart comes from the Employee "reports to" link. Leave it empty and the chart renders as
  one flat line. Import employees first, then set reports-to in a second pass.
- Data import needs the link targets to exist; import in dependency order.

## Recruitment (Ch 3)

Staffing Plan (vacancies + budget) → Job Opening → Job Applicant → Interview (needs
Interview Type + Interview Round set up first) → Job Offer → Appointment Letter.

- Staffing Plan is the headcount budget; Job Opening is one live vacancy against it.
- Interview Round and Interview Type are mandatory setup, not optional. Expected average
  rating on the round drives the interview feedback score.
- Job Offer accepted leads to Employee creation; don't create the Employee directly for a
  recruited hire or the recruitment record is orphaned.

## Employee lifecycle (Ch 4)

Onboarding → Training → Transfer / Promotion → Separation → Exit clearance.

- Each stage has a template (Employee Onboarding Template etc.) listing tasks with owners and
  due dates. The template is what makes it repeatable; a one-off record isn't a process.
- Transfer and Promotion are their own doctypes that update the Employee — don't edit the
  Employee's department/designation by hand if you want history.

## Attendance (Ch 5)

- Holiday List has a date range and is assigned on the Employee. Attendance is never marked on
  a holiday.
- Attendance can be marked one by one, uploaded, or generated from check-ins
  (Employee Checkin). Shift-based attendance needs the shift set up first (Ch 8).
- Leave and attendance interact: an approved Leave Application is what marks those days, not a
  manual attendance edit.

## Leave (Ch 7)

Leave Type → Leave Period (make it a full year) → Leave Policy → Leave Allocation →
Leave Application → reports.

- Leave Period defines the year everything counts inside. Allocate against it, not ad hoc.
- Leave Policy bundles allocations per grade/type; Leave Control Panel applies them in bulk by
  filter (grade, department, joining date). Prefer it over one-by-one allocation.
- Leave Type flags decide behaviour: carry-forward, earned leave (accrues over time), leave
  without pay. LWP is what reduces payable days in payroll.
- Reports: Leave Balance shows allocated / taken / closing per type; Leave Balance Summary
  collapses types.

## Expense and advance (Ch 6)

- Expense Claim Type maps each claim category to one expense account. Set this with the
  accounts team before employees claim, or claims have nowhere to post.
- Employee Advance pays money out first and is later claimed against an Expense Claim, which
  clears the advance balance. Skip the advance and the cash is untracked.

## Shifts (Ch 8)

Shift Type → Shift Location → Shift Assignment, or Shift Schedule for a repeating pattern,
or Shift Request raised by the employee and approved into an assignment.

- Shift Type carries start/end time and the late/early grace rules that attendance uses.

## Payroll (Ch 10–15)

Salary Component → Salary Structure → Salary Structure Assignment → Payroll Entry →
Salary Slip → bank entry.

- A Salary Component is Earning or Deduction, with an account, and flags: depends on payment
  days (prorates for absence), is tax applicable, round to nearest integer, accrual component.
- Accrual component is withheld each month and paid later through an Additional Salary; track
  it in the Accrued Earnings report.
- Salary Structure is the template; the Assignment binds it to one employee for a period. No
  assignment means no slip.
- Payroll Entry generates slips for a period and posts the accrual journal. It reads payable
  days from attendance and LWP.
- Timesheet-based pay: a structure flagged "salary slip based on timesheet" with an hourly
  component, paid from submitted Timesheets instead of fixed earnings.
- Additional Salary carries anything outside the structure: Employee Incentive, Retention
  Bonus and Gratuity all create an Additional Salary on submit, and the slip picks it up.
- Salary Withholding blocks one employee's slip for a chosen month without changing the
  structure.

## Tax and benefits (Ch 18–20)

- Income Tax component: type Deduction, flagged "variable based on taxable salary" and
  "is income tax component". The amount is then computed from the Income Tax Slab, not typed.
- Exemptions: Employee Tax Exemption Category (max amount) → Sub Category → employee declares
  through Employee Tax Exemption Declaration, then submits proof amounts at period end.
- Flexible benefits: a Salary Component flagged as a flexible benefit (this forces it to be an
  accrual/earning). Employees choose allocations; payout happens through the benefit claim
  flow, not the monthly slip.

## Performance (Ch 9)

Appraisal Cycle → goals (KRA) → self appraisal → Employee Performance Feedback → final
score.

- The score weighs three inputs: goal completion, the employee's own appraisal, and feedback
  from others. Set the cycle and KRAs before the period starts, not at year end.

## Workflows (Ch 16)

- Approval chains (leave, expense) are Frappe Workflows on the doctype, driven by an Email
  Account set as default outgoing. Without the email account, approvers never get notified.

## No captions for

Chapter 10 (payroll setup detail) and Chapter 12 (formula-based components and deductions).
Treat formula syntax and deduction specifics as unverified against this series.

## HR mobile app

The Frappe HR mobile app (Frappeverse, Rucha Mahabal) covers check-in/check-out, leave and
expense claims from the phone. It reads the same doctypes above — it adds no new process, so
configure the desk setup first or the app has nothing to show.
---
