
# Business Requirements Document

## FinViz — Financial Statement Visualizer

## 1. Document Control

| Field | Value |
|---|---|
| Document ID | FINVIZ-DOC-002 |
| Document Title | Business Requirements Document |
| Version | 0.1.0 |
| Status | Approved |
| Project Owner | HB Lee |
| Target Release | v0.1.0 |
| Parent Document | FINVIZ-DOC-001 |

### Revision History

| Version | Author | Description |
|---|---|---|
| 0.1.0 | HB Lee | Initial business requirements |

### Related Documents

- [Project Charter](01-project-charter.md)
- Software Requirements Specification (Planned)
- System Architecture (Planned)
- Requirements Traceability Matrix (Planned)

## 2. Executive Summary

FinViz is a web-based financial visualization
platform designed to simplify the understanding
and analysis of corporate financial statements.

The application aims to transform structured
financial information into accessible dashboards,
historical trends, and meaningful financial indicators.

The MVP will focus on South Korean companies
using clearly identified simulated financial data.

The application will provide financial information
for educational and informational purposes only.

## 3. Business Context

Corporate financial information is commonly
presented through financial statements, annual
reports, and regulatory disclosures.

Although these documents contain valuable
information, users may experience difficulty
understanding financial performance, identifying
trends, and calculating financial indicators.

FinViz aims to reduce these barriers by presenting
financial information in an intuitive and
consistent format.

## 4. Business Problems

| ID | Business Problem |
|---|---|
| BP-001 | Financial statements are difficult for non-specialists to interpret. |
| BP-002 | Historical financial performance is difficult to compare manually. |
| BP-003 | Financial ratio calculations require additional effort. |
| BP-004 | Corporate financial structure is difficult to understand from tables alone. |
| BP-005 | Financial growth and profitability trends are not immediately visible. |
| BP-006 | Financial data sources and reporting periods may be unclear. |

## 5. Business Objectives

| ID | Business Objective | Charter Reference |
|---|---|---|
| BO-001 | Improve accessibility of corporate financial information. | OBJ-001 |
| BO-002 | Simplify financial data interpretation through visualization. | OBJ-002 |
| BO-003 | Enable historical financial performance analysis. | OBJ-003 |
| BO-004 | Reduce manual financial ratio calculations. | OBJ-004 |
| BO-005 | Ensure financial data transparency and consistency. | OBJ-001, OBJ-005 |
| BO-006 | Establish an extensible financial analysis platform. | OBJ-005 |

## 6. Stakeholders

| Stakeholder | Interest | Responsibility |
|---|---|---|
| Project Owner | Project direction and outcomes | Scope and requirement approval |
| Product Owner | Product value | Requirement prioritization |
| Individual Investor | Financial understanding | Financial data consumption |
| Financial Analyst | Historical analysis | Financial data interpretation |
| Business Professional | Corporate performance | Business analysis |
| Student | Financial education | Learning and research |
| Developer | Maintainability | Application implementation |
| QA Engineer | Product quality | Requirement verification |

## 7. Target Users

### 7.1 Individual Investors

Users who want to understand the financial
performance and financial structure of companies.

### 7.2 Financial Analysts

Users who require historical financial information,
financial ratios, and performance trends.

### 7.3 Business Professionals

Users who need an accessible overview of
corporate financial performance.

### 7.4 Students and Researchers

Users who want to learn financial statement
analysis through structured data and visualization.

## 8. Business Scope

### 8.1 In Scope

- Company search and selection.
- Historical financial information.
- Income statement visualization.
- Balance sheet visualization.
- Financial ratio analysis.
- Financial growth analysis.
- Financial data transparency.
- Browser-based access.

### 8.2 Out of Scope

- Real-time stock market data.
- Investment recommendations.
- Stock price prediction.
- Automated trading.
- User authentication.
- Subscription and payment services.
- External financial API integration.
- Multi-company comparison.
- Cash flow statement visualization.
- AI-generated financial analysis.
- Native mobile applications.

These capabilities may be evaluated for future
releases through the project's change control process.

## 9. Business Requirements

### BR-001 — Company Discovery

**Description**

Users shall be able to discover and select
companies available within the application.

**Business Value**

Reduce the effort required to locate corporate
financial information.

**Priority:** Must Have

**Related Problems:** BP-001

**Related Objectives:** BO-001

**Charter Success Criteria:** SC-001

**Acceptance Criteria**

- Users can view available sample companies.
- Users can search for a company by name.
- Users can select a company for financial analysis.
- The selected company is clearly identified.

---

### BR-002 — Historical Financial Information

**Description**

Users shall be able to access historical
financial information for a selected company.

**Business Value**

Enable users to understand changes in corporate
financial performance over time.

**Priority:** Must Have

**Related Problems:** BP-002

**Related Objectives:** BO-003

**Charter Success Criteria:** SC-002

**Acceptance Criteria**

- At least five annual reporting periods are
  available for each included sample company.
- Users can identify the reporting period.
- Historical financial information is presented
  in chronological order.

---

### BR-003 — Financial Performance Visualization

**Description**

Users shall be able to understand corporate
financial performance through visual representations.

**Business Value**

Simplify the interpretation of financial performance
and reduce reliance on complex financial tables.

**Priority:** Must Have

**Related Problems:** BP-001, BP-005

**Related Objectives:** BO-002, BO-003

**Charter Success Criteria:** SC-003

**Acceptance Criteria**

- Revenue is visually represented.
- Operating profit is visually represented.
- Net income is visually represented.
- Historical financial trends are distinguishable.
- Negative financial values are represented accurately.
- Financial units are clearly displayed.

---

### BR-004 — Financial Ratio Analysis

**Description**

Users shall be able to assess corporate profitability
and financial structure using key financial ratios.

**Business Value**

Reduce manual calculations and improve
financial information accessibility.

**Priority:** Must Have

**Related Problems:** BP-003

**Related Objectives:** BO-004

**Charter Success Criteria:** SC-004

**Acceptance Criteria**

- Operating margin is available.
- Net profit margin is available.
- Liabilities-to-equity ratio is available.
- Financial ratio definitions are documented.
- Undefined ratios are not presented as valid values.
- Results are consistent with approved calculation rules.

---

### BR-005 — Balance Sheet Visualization

**Description**

Users shall be able to understand the financial
structure of a selected company.

**Business Value**

Improve understanding of corporate assets,
liabilities, and equity.

**Priority:** Must Have

**Related Problems:** BP-004

**Related Objectives:** BO-002

**Charter Success Criteria:** SC-003

**Acceptance Criteria**

- Total assets are available.
- Total liabilities are available.
- Total equity is available.
- Financial structure is visually represented.
- Negative equity is not misrepresented.
- Invalid accounting relationships are identified.

---

### BR-006 — Financial Growth Analysis

**Description**

Users shall be able to understand changes
in financial performance between reporting periods.

**Business Value**

Enable users to identify financial growth
and deterioration.

**Priority:** Must Have

**Related Problems:** BP-002, BP-005

**Related Objectives:** BO-003, BO-004

**Charter Success Criteria:** SC-004

**Acceptance Criteria**

- Year-over-year revenue growth is available.
- Year-over-year operating profit growth is available.
- Year-over-year net income growth is available.
- Growth direction is clearly distinguishable.
- Missing comparison periods are clearly identified.
- Undefined growth rates are not presented as zero.

---

### BR-007 — Financial Data Transparency

**Description**

Users shall be able to identify the origin,
currency, unit, and reporting period of
financial information.

**Business Value**

Improve trust and prevent misleading
interpretation of financial data.

**Priority:** Must Have

**Related Problems:** BP-006

**Related Objectives:** BO-005

**Acceptance Criteria**

- Financial data sources are identified.
- Simulated data is clearly labeled.
- Reporting currency is identified.
- Display units are clearly indicated.
- Reporting periods are identifiable.
- Financial information is not presented as
  professional investment advice.

---

### BR-008 — Financial Dashboard Accessibility

**Description**

Users shall be able to access financial
information through an intuitive web interface.

**Business Value**

Reduce the effort and technical knowledge
required to use the application.

**Priority:** Must Have

**Related Problems:** BP-001

**Related Objectives:** BO-001, BO-002

**Acceptance Criteria**

- Users can access the dashboard using a
  supported modern web browser.
- Major financial information is clearly organized.
- Users can identify the selected company
  and reporting period.
- The dashboard is usable without
  specialized financial software.
- Essential information does not rely
  exclusively on color.

---

### BR-009 — Data Quality and Error Transparency

**Description**

Users shall be informed when financial data
is missing, unavailable, or invalid.

**Business Value**

Prevent inaccurate or misleading
financial interpretation.

**Priority:** Must Have

**Related Problems:** BP-003, BP-006

**Related Objectives:** BO-005

**Acceptance Criteria**

- Missing financial values are distinguishable
  from actual zero values.
- Invalid financial data is not silently
  presented as valid information.
- Users receive understandable messages
  when financial information is unavailable.
- Financial data inconsistencies are identified.

---

### BR-010 — Future Data Source Extensibility

**Description**

The platform shall support future expansion
to additional financial data sources.

**Business Value**

Enable future integration with regulatory
disclosures and financial information providers.

**Priority:** Should Have

**Related Objectives:** BO-006

**Acceptance Criteria**

- The design documents define a clear
  separation between financial data retrieval
  and financial analysis.
- Financial information uses a consistent
  internal representation.
- The MVP does not depend on a live
  external financial API.

## 10. Business Rules

### BUR-001 — Reporting Currency

The initial reporting currency shall be KRW.

### BUR-002 — Reporting Period

The MVP shall use annual financial reporting periods.

### BUR-003 — Data Source Identification

All simulated financial information shall
be clearly identified as sample data.

### BUR-004 — Missing Financial Values

Missing financial values shall not be
automatically interpreted as zero.

### BUR-005 — Undefined Financial Ratios

Financial ratios with zero or missing
denominators shall be treated as undefined.

### BUR-006 — Financial Statement Consistency

Total assets shall equal total liabilities
plus total equity within the defined
accounting validation tolerance.

### BUR-007 — Negative Financial Values

Negative financial values shall not
be converted into positive values for display.

### BUR-008 — Comparable Financial Periods

Growth calculations shall use comparable
annual reporting periods and a consistent
accounting scope.

### BUR-009 — Financial Information Disclaimer

The application shall not present financial
information as professional investment advice.

### BUR-010 — Financial Data Precision

Financial calculations shall use source values
before applying presentation-level rounding.

### BUR-011 — Undefined Growth Rates

Percentage growth shall be treated as undefined
when the previous period value is zero, negative,
missing, or otherwise unsuitable for comparison.

### BUR-012 — Accounting Scope

Financial information used for a company trend
shall use a consistent accounting scope.

Consolidated and separate financial statements
shall not be mixed within the same trend.

## 11. Financial Indicators

### 11.1 Income Statement

- Revenue
- Operating profit
- Net income

### 11.2 Balance Sheet

- Total assets
- Total liabilities
- Total equity

### 11.3 Profitability and Financial Structure Ratios

- Operating margin
- Net profit margin
- Liabilities-to-equity ratio

### 11.4 Growth Indicators

- Revenue growth
- Operating profit growth
- Net income growth

Detailed calculation formulas, precision,
rounding policies, and exceptional conditions
will be defined in the Software Requirements
Specification.

## 12. Requirement Prioritization

The project adopts the MoSCoW prioritization method.

| Priority | Definition |
|---|---|
| Must Have | Essential for the MVP release |
| Should Have | Important but may be deferred with approval |
| Could Have | Optional enhancement |
| Won't Have | Explicitly excluded from the current release |

### Priority Summary

| Requirement | Priority | Target Release |
|---|---|---|
| BR-001 | Must Have | v0.1.0 |
| BR-002 | Must Have | v0.1.0 |
| BR-003 | Must Have | v0.1.0 |
| BR-004 | Must Have | v0.1.0 |
| BR-005 | Must Have | v0.1.0 |
| BR-006 | Must Have | v0.1.0 |
| BR-007 | Must Have | v0.1.0 |
| BR-008 | Must Have | v0.1.0 |
| BR-009 | Must Have | v0.1.0 |
| BR-010 | Should Have | v0.1.0 (Design only) |

## 13. Future Business Capabilities

| ID | Capability | Priority |
|---|---|---|
| FB-001 | Open DART data integration | Should Have |
| FB-002 | Multi-company comparison | Should Have |
| FB-003 | Cash flow statement visualization | Should Have |
| FB-004 | AI-assisted financial analysis | Could Have |
| FB-005 | Financial report export | Could Have |
| FB-006 | Global financial data integration | Could Have |
| FB-007 | Customizable financial dashboards | Could Have |

All future capabilities are outside the
v0.1.0 implementation scope.

## 14. Business Success Criteria

| ID | Success Criterion |
|---|---|
| BSC-001 | All Must Have business requirements are satisfied. |
| BSC-002 | Users can access five years of sample financial data. |
| BSC-003 | Users can understand financial performance through visualizations. |
| BSC-004 | Financial ratios match approved calculation rules. |
| BSC-005 | Financial data sources and reporting units are identifiable. |
| BSC-006 | Missing and undefined values are clearly distinguished. |
| BSC-007 | No unapproved functionality is introduced into the MVP scope. |
| BSC-008 | Business requirements are traceable to software requirements and tests. |

## 15. Assumptions and Constraints

- Initial financial information is simulated.
- Initial financial reporting currency is KRW.
- The application is intended for educational
  and informational purposes.
- The initial product does not require paid
  external financial data services.
- The MVP does not require user accounts.
- The project is initially maintained by
  a single developer with AI assistance.
- The Project Charter remains the controlling
  document for project scope.

## 16. Requirements Change Control

All changes to approved business requirements
shall be documented and reviewed.

Changes must include:

- Requirement ID
- Description of the proposed change
- Business justification
- Impact on existing requirements
- Impact on project scope
- Impact on implementation and testing
- Project owner approval

Approved changes shall be tracked through
GitHub Issues and Git revision history.

## 17. Approval

| Role | Name | Approval Status |
|---|---|---|
| Project Owner | HB Lee | Approved |
| Product Owner | HB Lee | Approved |

---

End of Document
