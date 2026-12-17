---
name: frappe-courses-index
description: >
  Index of the free Frappe School courses and the Build with Hussain video library, and the
  router to the module skills built from them. Trigger on "which course covers X", "where is
  Y taught", "Frappe School course list", or when a question spans several modules and you
  need to know which skill applies.
---

# Frappe Courses Index

All 27 courses published on https://school.frappe.io/lms/courses are free (`paid_course = 0`).
Most lessons are YouTube videos, and most of those videos come from the Build with Hussain
channel: https://www.youtube.com/@BuildWithHussain/playlists (29 playlists, 243 videos).

The skills below were compiled from 202 video transcripts plus the lesson text of every
course, then checked against the local code: Frappe 16.60.2, ERPNext 16.60.0, HRMS 16.60.0.
53 videos had no captions; each skill lists the ones it depends on.

## Which skill to use

| Question is about | Skill |
|---|---|
| ERPNext process design: accounts, buying, selling, stock, manufacturing, GST, assets | `erpnext-functional-decisions` |
| Frappe HR or Payroll | `frappe-hr-decisions` |
| Vue, FrappeUI, Tailwind, Builder, Insights, CRM | `frappe-frontend-decisions` |
| Building a Frappe app: DocType, hooks, REST, webhooks, tests, permissions, patches | `frappe-framework-development` |
| Payments, banking, messaging, email, hosting, Docker | `frappe-integrations` |

## Courses by module

| Module | Course | Lessons | What it actually contains |
|---|---|---|---|
| Setup | introduction-to-erpnext | 8 | 7 videos with lesson text |
| Accounts | erpnext-accounting | 28 | Mostly untitled lesson pages; 1 video, 2 quizzes |
| Buying | procurement | 8 | 3 videos plus text |
| Selling | sales-management-course | 6 | 3 videos plus text |
| Stock | inventory-management | 11 | 3 videos plus text |
| Manufacturing | manufacturing, production-planning-and-execution | 7, 6 | manufacturing has no readable content; production has 1 video |
| CRM | erpnext-sales-crm | 6 | 1 video |
| Projects | project-management | 5 | 1 video |
| Support | customer-support-management | 4 | 1 video |
| HR | erpnext-human-resource, frappe-hr-essentials-training | 9, 23 | The 23-chapter payroll series is the real source |
| Payroll | erpnext-payroll | 10 | Lesson pages with no readable content |
| Website | website-management, erpnext-e-commerce | 5, 4 | 1 and 2 videos |
| Healthcare | healthcare-management | 6 | 6 videos, all with text |
| Framework | frappe-framework-course, frappe-framework-tutorial | 28, 45 | 18 videos; the tutorial is text and code |
| Frontend | learn-vuejs-tailwindcss-frappeui | 15 | Video pages with no captions for days 1-2 |
| SQL | sql-essentials | 20 | 1 video plus text |
| Design | figma-for-beginners | 11 | 2 videos |
| Implementation | erpnext-implementation-guide | 21 | 5 videos plus text |
| Partner | frappe-partner-onboarding | 10 | No readable content |
| Arabic | erpnext-for-beginners-in-arabic, erpnext-essentials-certification-in-arabic | 5, 0 | No readable content |
| Certification | frappe-developer-certification, erpnext-training | 15, 10 | The training is the Let's Learn ERPNext series |

## Playlists worth knowing

| Playlist | Videos | Feeds |
|---|---|---|
| Let's Learn ERPNext! | 22 | `erpnext-functional-decisions` |
| Getting Started with Frappe HR and Payroll | 23 | `frappe-hr-decisions` |
| VueJS, TailwindCSS & FrappeUI Training | 5 | `frappe-frontend-decisions` |
| Frappe Framework Tutorials, All About DocType Form, Frappe Bites | 14, 5, 5 | `frappe-framework-development` |
| What's new in Frappe Framework? | 7 | `frappe-framework-development` (version notes) |
| Event Management App, Merchandise Store, Hazelnode, Batwara | 14, 10, 17, 15 | `frappe-framework-development`, `frappe-integrations` |
| Frappeverse, Frappe Cloud, Self-hosting with Docker | 8, 2, 4 | `frappe-integrations` |

## How the skills were built

Transcripts were pulled with `yt-dlp` (`--write-auto-subs`, English). They are
auto-generated, so doctype and method names in them are unreliable on their own. Anything a
skill states as a fact was confirmed in the local app source. Where a transcript and the code
disagree, the code wins and the skill says so.
---
