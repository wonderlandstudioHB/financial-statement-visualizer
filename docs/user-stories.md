
# User Stories

## FinViz — Financial Statement Visualizer

## 1. Document Control

| Field | Value |
|---|---|
| Document ID | FINVIZ-UX-002 |
| Document Title | User Stories |
| Version | 0.1.0 |
| Status | Approved |
| Project Owner | HB Lee |
| Target Release | v0.1.0 |

### Revision History

| Version | Author | Description |
|---|---|---|
| 0.1.0 | HB Lee | Initial epics and user stories |

### Related Documents

- [Project Charter](01-project-charter.md)
- [Business Requirements](02-business-requirements.md)
- [Software Requirements](03-software-requirements.md)
- [User Personas](user-personas.md)
- Acceptance Criteria (Planned)
- Requirements Traceability Matrix (Planned)

## 2. Purpose

This document defines the user-centered
development stories for the FinViz MVP.

It establishes an initial product backlog
that connects user needs, business requirements,
software requirements, and implementation tasks.

Detailed acceptance criteria and test
cases shall be maintained separately.

## 3. User Story Format

Each user story follows the format:

    As a [persona or user type],
    I want to [perform an action],
    So that [I can achieve a benefit].

Each story includes:

- Unique identifier
- Parent epic
- Relevant personas
- Business requirement references
- Software requirement references
- User value
- Priority
- Preliminary story point estimate
- Dependencies

## 4. Persona Reference

| ID | Persona | Priority |
|---|---|---|
| PER-001 | Individual Investor | Primary |
| PER-002 | Financial Analyst | Primary |
| PER-003 | Business Professional | Secondary |
| PER-004 | Student and Researcher | Secondary |

The personas are assumption-based models.

No formal user research has been performed.

## 5. Epic Overview

| Epic ID | Epic Name | BRD Reference |
|---|---|---|
| EPIC-001 | Company Discovery | BR-001 |
| EPIC-002 | Historical Financial Data | BR-002 |
| EPIC-003 | Financial Visualization | BR-003, BR-005 |
| EPIC-004 | Financial Ratio Analysis | BR-004 |
| EPIC-005 | Financial Growth Analysis | BR-006 |
| EPIC-006 | Financial Data Transparency | BR-007 |
| EPIC-007 | Dashboard Experience | BR-008 |
| EPIC-008 | Data Quality | BR-009 |

## 6. EPIC-001 — Company Discovery

### US-001 — View Available Companies

As an individual investor,
I want to view available sample companies,
so that I can choose a company to explore.

- Personas: PER-001, PER-003
- Business Requirement: BR-001
- Software Requirements: FR-001
- Priority: Must Have
- Story Points: 2
- Dependencies: TE-001, TE-002, TE-003

### US-002 — Search Companies

As a business professional,
I want to search companies using Korean names,
English names, or company identifiers,
so that I can quickly find a company.

- Personas: PER-001, PER-003
- Business Requirement: BR-001
- Software Requirements: FR-002, FR-005
- Priority: Must Have
- Story Points: 3
- Dependencies: US-001

### US-003 — Select a Company

As an individual investor,
I want to select a company and clearly identify
the selected company,
so that I can analyze the correct financial data.

- Personas: All
- Business Requirement: BR-001
- Software Requirements: FR-003, FR-004
- Priority: Must Have
- Story Points: 2
- Dependencies: US-001

## 7. EPIC-002 — Historical Financial Data

### US-004 — Access Historical Financial Records

As a financial analyst,
I want to access at least five consecutive
annual financial records,
so that I can examine historical performance.

- Personas: All
- Business Requirement: BR-002
- Software Requirements: FR-006, FR-007, FR-008
- Priority: Must Have
- Story Points: 5
- Dependencies: US-003, TE-002, TE-004

### US-005 — View the Latest Reporting Year

As a business professional,
I want the latest available fiscal year
to be selected automatically,
so that I can review recent financial performance.

- Personas: PER-001, PER-003
- Business Requirement: BR-002
- Software Requirements: FR-010
- Priority: Must Have
- Story Points: 2
- Dependencies: US-004

### US-006 — Select a Historical Fiscal Year

As a financial analyst,
I want to select an available fiscal year,
so that I can examine a specific reporting period.

- Personas: All
- Business Requirement: BR-002
- Software Requirements: FR-009
- Priority: Must Have
- Story Points: 3
- Dependencies: US-004, US-005

## 8. EPIC-003 — Financial Visualization

### US-007 — View Financial Performance Summary

As a business professional,
I want to view revenue, operating profit,
and net income for the selected fiscal year,
so that I can understand financial performance.

- Personas: All
- Business Requirement: BR-003
- Software Requirements: FR-011, FR-012, FR-013
- Priority: Must Have
- Story Points: 3
- Dependencies: US-005, US-006

### US-008 — Visualize Historical Financial Trends

As an individual investor,
I want to view historical revenue, operating
profit, and net income through charts,
so that I can understand changes over time.

- Personas: All
- Business Requirement: BR-003
- Software Requirements: FR-014, FR-015, FR-016
- Priority: Must Have
- Story Points: 5
- Dependencies: US-004

### US-009 — View Balance Sheet Summary

As a student,
I want to view assets, liabilities, and equity,
so that I can understand financial structure.

- Personas: All
- Business Requirement: BR-005
- Software Requirements: FR-017, FR-018, FR-019
- Priority: Must Have
- Story Points: 3
- Dependencies: US-005, US-006

### US-010 — Visualize Balance Sheet Structure

As a student,
I want to visualize the relationship between
assets, liabilities, and equity,
so that I can understand the accounting equation.

- Personas: PER-001, PER-002, PER-004
- Business Requirement: BR-005
- Software Requirements: FR-020, FR-021
- Priority: Must Have
- Story Points: 5
- Dependencies: US-009, US-023

## 9. EPIC-004 — Financial Ratio Analysis

### US-011 — View Operating Margin

As a financial analyst,
I want to view the operating margin
for a selected fiscal year,
so that I can assess operating profitability.

- Personas: All
- Business Requirement: BR-004
- Software Requirements: FR-022, FR-025, FR-026
- Calculation Specification: FC-001
- Priority: Must Have
- Story Points: 3
- Dependencies: US-007, TE-005

### US-012 — View Net Profit Margin

As a financial analyst,
I want to view the net profit margin
for a selected fiscal year,
so that I can assess overall profitability.

- Personas: All
- Business Requirement: BR-004
- Software Requirements: FR-023, FR-025, FR-026
- Calculation Specification: FC-002
- Priority: Must Have
- Story Points: 3
- Dependencies: US-007, TE-005

### US-013 — View Liabilities-to-Equity Ratio

As an individual investor,
I want to view the liabilities-to-equity ratio,
so that I can understand financial leverage.

- Personas: PER-001, PER-002, PER-004
- Business Requirement: BR-004
- Software Requirements: FR-024, FR-025, FR-026
- Calculation Specification: FC-003
- Priority: Must Have
- Story Points: 3
- Dependencies: US-009, TE-005

## 10. EPIC-005 — Financial Growth Analysis

### US-014 — View Revenue Growth

As a business professional,
I want to view year-over-year revenue growth,
so that I can understand changes in sales performance.

- Personas: PER-001, PER-002, PER-003
- Business Requirement: BR-006
- Software Requirements: FR-027, FR-030, FR-031
- Calculation Specification: FC-004
- Priority: Must Have
- Story Points: 3
- Dependencies: US-004, US-007, TE-005

### US-015 — View Profit Growth

As a financial analyst,
I want to view year-over-year operating profit
and net income growth,
so that I can understand changes in profitability.

- Personas: PER-001, PER-002, PER-003
- Business Requirement: BR-006
- Software Requirements: FR-028, FR-029,
  FR-030, FR-031
- Calculation Specifications: FC-005, FC-006
- Priority: Must Have
- Story Points: 5
- Dependencies: US-004, US-007, TE-005

### US-016 — Understand Profit Transitions

As a financial analyst,
I want to distinguish profit and loss transitions,
so that I can interpret financial performance
without misleading growth percentages.

- Personas: PER-001, PER-002
- Business Requirement: BR-006
- Software Requirements: FR-032
- Calculation Specification: FC-007
- Priority: Must Have
- Story Points: 5
- Dependencies: US-015

## 11. EPIC-006 — Financial Data Transparency

### US-017 — Identify Financial Data Source

As an individual investor,
I want to identify the origin of financial data
and whether the data is simulated,
so that I understand its limitations.

- Personas: All
- Business Requirement: BR-007
- Software Requirements: FR-033, FR-034
- Priority: Must Have
- Story Points: 2
- Dependencies: US-004

### US-018 — Identify Financial Reporting Metadata

As a financial analyst,
I want to identify the currency, presentation
unit, fiscal year, and accounting scope,
so that I can interpret financial values correctly.

- Personas: All
- Business Requirement: BR-007
- Software Requirements: FR-035, FR-036
- Priority: Must Have
- Story Points: 3
- Dependencies: US-004

### US-019 — Understand Application Limitations

As a student,
I want to understand the purpose and limitations
of the application,
so that I use the information appropriately.

- Personas: All
- Business Requirement: BR-007
- Software Requirements: FR-037
- Priority: Must Have
- Story Points: 1
- Dependencies: TE-003

## 12. EPIC-007 — Dashboard Experience

### US-020 — Access a Financial Dashboard

As an individual investor,
I want to access a financial dashboard
using a supported web browser,
so that I can explore financial information
without specialized software.

- Personas: All
- Business Requirement: BR-008
- Software Requirements: FR-038, FR-042
- Priority: Must Have
- Story Points: 5
- Dependencies: TE-003

### US-021 — Update Dashboard Selections

As a financial analyst,
I want the dashboard to update consistently
when I change the company or fiscal year,
so that I can analyze the selected information.

- Personas: All
- Business Requirement: BR-008, BR-009
- Software Requirements: FR-039, FR-040, FR-046
- Priority: Must Have
- Story Points: 5
- Dependencies: US-003, US-006, US-020

### US-022 — Understand Loading Status

As an individual investor,
I want to know when financial information
is being retrieved,
so that I understand the application status.

- Personas: All
- Business Requirement: BR-008
- Software Requirements: FR-041
- Priority: Must Have
- Story Points: 2
- Dependencies: US-020

## 13. EPIC-008 — Data Quality

### US-023 — Receive Validated Financial Information

As a financial analyst,
I want financial records to be validated
before they are presented,
so that invalid financial information
is not silently displayed.

- Personas: All
- Business Requirement: BR-005, BR-009
- Software Requirements: FR-044
- Validation Requirements: VR-001 to VR-012
- Priority: Must Have
- Story Points: 5
- Dependencies: TE-002

### US-024 — Distinguish Missing and Zero Values

As a student,
I want to distinguish missing financial values
from actual zero values,
so that I can interpret the data correctly.

- Personas: All
- Business Requirement: BR-009
- Software Requirements: FR-043
- Data Requirement: DR-002
- Priority: Must Have
- Story Points: 3
- Dependencies: US-004, US-023

### US-025 — Understand Application Errors

As an individual investor,
I want clear messages when company or financial
information is unavailable,
so that I understand what has occurred.

- Personas: All
- Business Requirement: BR-009
- Software Requirements: FR-045
- Error Requirements: ER-001 to ER-010
- Priority: Must Have
- Story Points: 3
- Dependencies: TE-001, US-020, US-023

## 14. Technical Enablers

Technical enablers are engineering work items
that support product capabilities but do not
represent direct end-user functionality.

| ID | Technical Enabler | Related Specifications | Priority |
|---|---|---|---|
| TE-001 | Initialize Backend application and health check | IR-007, IR-012, NFR-030 | Must Have |
| TE-002 | Define data models and create validated mock data | DR-001 to DR-008, VR-001 to VR-012 | Must Have |
| TE-003 | Initialize Frontend and shared UI foundation | IR-001 to IR-006, NFR-010 to NFR-015 | Must Have |
| TE-004 | Define and implement REST API contracts | IR-007 to IR-013, ER-001 to ER-010 | Must Have |
| TE-005 | Establish financial calculation service | FC-001 to FC-007, NFR-016 to NFR-022 | Must Have |
| TE-006 | Establish testing, security, quality, and CI framework | Remaining applicable NFRs, all verification requirements | Must Have |
| TE-007 | Establish reproducible setup and containerized execution | NFR-025 to NFR-028, deployment deliverables | Must Have |
| TE-008 | Define extensible financial data retrieval boundary | BR-010, NFR-029 | Should Have |

The financial calculation service shall be
implemented incrementally through the
associated user stories.

Technical enabler implementation boundaries
shall be refined during architecture design.

BR-010 requires an extensible design only.

Live external data integration remains
outside the MVP implementation scope.

## 15. Story Point Estimation

The project uses a Fibonacci-inspired scale
for preliminary relative effort estimation.

| Points | Relative Effort |
|---|---|
| 1 | Very small |
| 2 | Small |
| 3 | Moderate |
| 5 | Medium complexity |
| 8 | High complexity |
| 13 | Very high complexity; consider splitting |

Story points represent relative complexity,
effort, risk, and uncertainty.

They do not directly represent hours or days.

The estimates in this document are initial
planning assumptions.

Technical enablers shall be estimated after
architecture and implementation tasks
are sufficiently defined.

## 16. Initial Product Backlog Summary

| Epic | Stories | Story Points |
|---|---:|---:|
| EPIC-001 | 3 | 7 |
| EPIC-002 | 3 | 10 |
| EPIC-003 | 4 | 16 |
| EPIC-004 | 3 | 9 |
| EPIC-005 | 3 | 13 |
| EPIC-006 | 3 | 6 |
| EPIC-007 | 3 | 12 |
| EPIC-008 | 3 | 11 |
| Total | 25 | 84 |

Technical enablers are excluded from the
initial story point total.

All 25 MVP user stories are Must Have.

Story priorities inherit the approved
business requirement priorities.

## 17. Proposed Implementation Sequence

The implementation plan shall favor
small, testable delivery increments.

### Increment 1 — Walking Skeleton

- Establish Backend application.
- Establish Frontend application.
- Establish data models and mock data.
- Establish API communication.
- Establish a basic dashboard.
- Display a sample company's financial summary.

### Increment 2 — Financial Exploration

- Implement company discovery.
- Implement historical fiscal-year selection.
- Implement financial performance charts.
- Implement balance sheet visualization.

### Increment 3 — Financial Analysis

- Implement profitability ratios.
- Implement liabilities-to-equity ratio.
- Implement financial growth indicators.
- Implement profit transition classification.

### Increment 4 — Quality and Release Readiness

- Complete financial data transparency.
- Complete data validation coverage.
- Complete loading and error handling.
- Complete accessibility verification.
- Complete automated testing.
- Complete CI and deployment setup.

Mandatory safety, validation, and error-handling
requirements shall be implemented alongside
the features that depend on them.

The final increment completes residual
cross-cutting work and integrated verification.

The final sequence shall be refined
after architecture design.

## 18. Definition of Ready

A user story is ready for implementation when:

- The business objective is understood.
- Relevant requirements are identified.
- Acceptance criteria are available.
- Necessary dependencies are identified.
- Expected input and output are understood.
- The implementation scope is sufficiently clear.
- Required technical decisions are available.
- The project owner has reviewed the work item.

## 19. Definition of Done

A user story is complete when:

- All associated acceptance criteria are satisfied.
- The implementation follows the SRS.
- Relevant automated tests pass.
- Relevant code quality checks pass.
- Security and error-handling requirements
  are addressed.
- Documentation is updated where necessary.
- Requirements traceability is maintained.
- Pull request is reviewed and merged.

Completed stories may then be closed
in GitHub Issues.

## 20. Change Control

New or modified user stories shall reference
the relevant business and software requirements.

A user story shall not introduce new product
scope without formal approval.

Story identifiers shall remain stable.

Retired identifiers shall not be reused.

## 21. Approval

| Role | Name | Approval Status |
|---|---|---|
| Project Owner | HB Lee | Approved |
| Product Owner | HB Lee | Approved |

---

End of Document
