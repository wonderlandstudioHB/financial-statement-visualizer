
# User Personas

## FinViz — Financial Statement Visualizer

## 1. Document Control

| Field | Value |
|---|---|
| Document ID | FINVIZ-UX-001 |
| Document Title | User Personas |
| Version | 0.1.0 |
| Status | Approved |
| Project Owner | HB Lee |
| Target Release | v0.1.0 |

### Revision History

| Version | Author | Description |
|---|---|---|
| 0.1.0 | HB Lee | Initial user personas |

### Related Documents

- [Project Charter](01-project-charter.md)
- [Business Requirements](02-business-requirements.md)
- [Software Requirements](03-software-requirements.md)
- User Stories (Planned)
- Acceptance Criteria (Planned)
- UI/UX Design (Planned)

## 2. Purpose

This document defines representative user
personas for the FinViz financial statement
visualization application.

The personas provide a user-centered foundation
for feature prioritization, user stories,
interface design, and usability verification.

## 3. Research Status

The personas in this document are provisional
assumption-based personas.

They are fictional and have been created from:

- The approved or proposed project scope.
- Documented business requirements.
- Anticipated financial analysis workflows.
- Expected differences in financial literacy.

No formal user interviews, surveys, or
usability studies have been conducted.

Persona assumptions shall be validated
and revised when user research becomes available.

## 4. Persona Overview

| ID | Persona | User Type | Priority |
|---|---|---|---|
| PER-001 | James Kim | Individual Investor | Primary |
| PER-002 | Sarah Park | Financial Analyst | Primary |
| PER-003 | Daniel Lee | Business Professional | Secondary |
| PER-004 | Emily Choi | Student and Researcher | Secondary |

## 5. PER-001 — Individual Investor

### 5.1 Profile

| Attribute | Value |
|---|---|
| Name | James Kim |
| Age | 45 |
| Occupation | Office Professional |
| Location | South Korea |
| Financial Literacy | Intermediate |
| Technical Literacy | General |
| Primary Device | Desktop or Laptop |
| Expected Usage | Weekly |
| Persona Priority | Primary |

### 5.2 User Background

James is an individual investor who wants
to understand corporate financial performance.

He understands basic financial concepts but
finds detailed financial statements difficult
and time-consuming to interpret.

### 5.3 Goals

- Understand company financial performance.
- Identify historical revenue and profit trends.
- Review profitability and financial structure.
- Understand changes between financial periods.
- Identify the source of financial information.

### 5.4 Pain Points

- Financial reports contain complex tables.
- Historical financial data is difficult to compare.
- Financial ratios require manual calculation.
- Financial units are sometimes unclear.
- Negative values and missing data can be confusing.

### 5.5 Needs

- Simple company search.
- Clear financial KPI cards.
- Historical financial charts.
- Easily understandable financial ratios.
- Explicit financial units and periods.
- Clear explanations for unavailable values.

### 5.6 Representative Quote

"I want to understand how a company's financial
performance has changed without spending hours
reading financial reports."

### 5.7 Typical Usage Scenario

1. Open the FinViz application.
2. Search for a sample company.
3. Select the company.
4. Review the most recent financial information.
5. Examine five years of financial performance.
6. Review profitability and growth indicators.
7. Identify the data source and reporting period.

### 5.8 Related Business Requirements

| Requirement | Relationship |
|---|---|
| BR-001 | Discover and select companies |
| BR-002 | Access historical financial information |
| BR-003 | Understand financial performance |
| BR-004 | Review financial ratios |
| BR-005 | Understand financial structure |
| BR-006 | Review financial growth |
| BR-007 | Identify financial data sources |
| BR-008 | Access an intuitive dashboard |
| BR-009 | Understand missing or invalid data |

### 5.9 Expected Outcomes

- Users can locate a company without
  specialized instructions.
- Users can distinguish growth from decline.
- Users can identify the current reporting year.
- Users can recognize simulated financial data.
- Users can interpret displayed financial ratios.

## 6. PER-002 — Financial Analyst

### 6.1 Profile

| Attribute | Value |
|---|---|
| Name | Sarah Park |
| Age | 34 |
| Occupation | Financial Analyst |
| Location | Singapore |
| Financial Literacy | Advanced |
| Technical Literacy | Intermediate |
| Primary Device | Desktop or Laptop |
| Expected Usage | Daily or Weekly |
| Persona Priority | Primary |

### 6.2 User Background

Sarah analyzes corporate financial
performance and historical financial trends.

She frequently works with financial reports,
spreadsheets, and financial indicators.

She values consistency, calculation accuracy,
and transparency more than purely decorative
visualizations.

### 6.3 Goals

- Review historical financial performance.
- Verify financial calculation methods.
- Analyze profitability and financial structure.
- Identify financial inconsistencies.
- Understand financial transition states.
- Verify reporting currency and accounting scope.

### 6.4 Pain Points

- Financial ratios may use inconsistent definitions.
- Consolidated and separate statements may be mixed.
- Missing values may be incorrectly treated as zero.
- Growth rates may be misleading when prior
  financial values are negative.
- Financial visualizations may hide important details.

### 6.5 Needs

- Consistent financial data representation.
- Accurate calculation results.
- Access to underlying displayed financial values.
- Clear reporting periods and accounting scopes.
- Correct handling of undefined ratios.
- Transparent data validation.

### 6.6 Representative Quote

"I need financial information that is
consistent, traceable, and calculated
according to clearly defined rules."

### 6.7 Typical Usage Scenario

1. Select a sample company.
2. Review historical annual financial records.
3. Inspect revenue, operating profit, and net income.
4. Verify operating margin and net profit margin.
5. Review the liabilities-to-equity ratio.
6. Examine YoY growth and profit transitions.
7. Identify missing or invalid data.
8. Verify financial data source and accounting scope.

### 6.8 Related Business Requirements

| Requirement | Relationship |
|---|---|
| BR-002 | Historical financial information |
| BR-003 | Financial performance visualization |
| BR-004 | Financial ratio analysis |
| BR-005 | Balance sheet visualization |
| BR-006 | Financial growth analysis |
| BR-007 | Financial data transparency |
| BR-008 | Access to financial dashboard |
| BR-009 | Data quality and error transparency |

### 6.9 Expected Outcomes

- Financial ratios match documented formulas.
- Financial values remain consistent across views.
- Negative and missing data are handled correctly.
- Financial statement inconsistencies are identified.
- Accounting scopes are clearly identified.

All MVP analysis uses simulated data and
is not intended for professional financial decisions.

## 7. PER-003 — Business Professional

### 7.1 Profile

| Attribute | Value |
|---|---|
| Name | Daniel Lee |
| Age | 50 |
| Occupation | Business Development Manager |
| Location | Singapore |
| Financial Literacy | Intermediate |
| Technical Literacy | Intermediate |
| Primary Device | Laptop |
| Expected Usage | As Needed |
| Persona Priority | Secondary |

### 7.2 User Background

Daniel works with enterprise customers
and business partners.

He wants to understand company performance,
business growth, and financial structure
during account planning and meeting preparation.

He does not require the depth of a
professional financial analysis platform.

### 7.3 Goals

- Obtain a quick company financial overview.
- Understand historical revenue trends.
- Identify changes in profitability.
- Understand the company's financial structure.
- Prepare for business discussions.

### 7.4 Pain Points

- Detailed annual reports require significant time.
- Financial information is difficult to summarize.
- Multiple financial sources may use different units.
- Complex analysis tools require additional training.

### 7.5 Needs

- Fast company discovery.
- Concise financial summary.
- Clear revenue and profitability charts.
- Recent and historical financial indicators.
- Consistent financial units.

### 7.6 Representative Quote

"I want to understand the financial background
of a company before meeting its leadership team."

### 7.7 Typical Usage Scenario

1. Open FinViz.
2. Search for a sample company.
3. Review the most recent financial KPI cards.
4. Examine historical revenue and profit trends.
5. Review growth indicators.
6. Review assets, liabilities, and equity.

### 7.8 Related Business Requirements

| Requirement | Relationship |
|---|---|
| BR-001 | Company discovery |
| BR-002 | Historical financial information |
| BR-003 | Financial performance visualization |
| BR-004 | Financial ratio analysis |
| BR-005 | Balance sheet visualization |
| BR-006 | Financial growth analysis |
| BR-007 | Financial data transparency |
| BR-008 | Dashboard accessibility |

### 7.9 Expected Outcomes

- Users can access a concise financial overview.
- Users can identify revenue and profit trends.
- Users can distinguish financial amounts and ratios.
- Users can recognize the limitations of sample data.

### 7.10 Future Product Opportunity

Future releases may support real corporate
financial information for account planning.

Potential capabilities include:

- Open DART integration.
- Multi-company financial comparison.
- Company financial report export.
- AI-assisted financial summaries.

These capabilities are outside the
v0.1.0 implementation scope.

## 8. PER-004 — Student and Researcher

### 8.1 Profile

| Attribute | Value |
|---|---|
| Name | Emily Choi |
| Age | 21 |
| Occupation | University Student |
| Location | South Korea |
| Financial Literacy | Beginner |
| Technical Literacy | General |
| Primary Device | Laptop or Tablet |
| Expected Usage | During Study Sessions |
| Persona Priority | Secondary |

### 8.2 User Background

Emily is studying business and accounting.

She is learning financial statement structures,
financial ratios, and financial performance
analysis.

She prefers visual examples to complex
financial tables.

### 8.3 Goals

- Understand basic financial statements.
- Learn the relationship between assets,
  liabilities, and equity.
- Understand revenue, operating profit,
  and net income.
- Learn common financial ratio calculations.
- Understand financial growth over time.

### 8.4 Pain Points

- Financial terminology is unfamiliar.
- Accounting relationships are difficult
  to understand from text alone.
- Financial calculations may be confusing.
- Missing and negative financial values
  can be difficult to interpret.

### 8.5 Needs

- Clearly labeled charts.
- Understandable financial terminology.
- Visible financial values and units.
- Intuitive balance sheet visualization.
- Access to documented calculation formulas.
- Clear distinction between zero and N/A.

### 8.6 Representative Quote

"I want to understand financial statements
through examples and charts instead of
only reading accounting textbooks."

### 8.7 Typical Usage Scenario

1. Select a sample company.
2. Review the financial KPI summary.
3. Examine revenue and profit charts.
4. Select a historical fiscal year.
5. Examine the balance sheet relationship.
6. Review calculated financial ratios.
7. Compare displayed results with
   documented financial formulas.

### 8.8 Related Business Requirements

| Requirement | Relationship |
|---|---|
| BR-002 | Historical financial information |
| BR-003 | Financial performance visualization |
| BR-004 | Financial ratio analysis |
| BR-005 | Balance sheet visualization |
| BR-006 | Financial growth analysis |
| BR-007 | Financial data transparency |
| BR-008 | Dashboard accessibility |
| BR-009 | Data quality and error transparency |

### 8.9 Expected Outcomes

- Users can distinguish major financial metrics.
- Users can understand the accounting equation.
- Users can identify changes over time.
- Users can understand why some ratios
  are undefined.
- Users can recognize simulated data.

## 9. Persona Prioritization

Primary personas shall guide core feature
prioritization and MVP usability evaluation.

Secondary personas shall influence design
where their needs overlap with the approved
MVP requirements.

Persona priority shall not override
mandatory software requirements.

| Persona | Primary or Secondary |
|---|---|
| PER-001 | Primary |
| PER-002 | Primary |
| PER-003 | Secondary |
| PER-004 | Secondary |

## 10. Persona Requirements Mapping

Legend:

- H: High relevance
- M: Medium relevance
- L: Low or indirect relevance

| Requirement | PER-001 | PER-002 | PER-003 | PER-004 |
|---|---|---|---|---|
| BR-001 | H | M | H | M |
| BR-002 | H | H | M | M |
| BR-003 | H | H | H | H |
| BR-004 | H | H | M | H |
| BR-005 | H | H | M | H |
| BR-006 | H | H | H | M |
| BR-007 | H | H | M | H |
| BR-008 | H | H | H | H |
| BR-009 | H | H | M | H |
| BR-010 | L | M | M | L |

BR-010 is an architecture extensibility
requirement rather than a direct MVP
user-facing feature.

The relevance ratings do not modify the
approved MoSCoW requirement priorities.

## 11. User Experience Design Implications

### UXI-001 — Efficient Company Discovery

Users should be able to search for and
select a company without unnecessary steps.

References:

- PER-001
- PER-003
- BR-001
- FR-001 to FR-005

### UXI-002 — Prioritize Financial Overview

The most recent financial information
should be visible prominently after
company selection.

References:

- PER-001
- PER-003
- FR-010
- IR-003

### UXI-003 — Historical Trend Visibility

Historical financial information should
be presented in a consistent chronological
sequence.

References:

- PER-001
- PER-002
- PER-004
- FR-008
- FR-014

### UXI-004 — Financial Transparency

The user interface should clearly display:

- Financial reporting year.
- Reporting currency.
- Presentation units.
- Data source.
- Accounting scope.
- Simulated data indicator.

References:

- All personas
- FR-033 to FR-037

### UXI-005 — Accurate Data Interpretation

The user interface should distinguish:

- Positive values.
- Negative values.
- Zero values.
- Missing values.
- Undefined calculations.
- Invalid data.

References:

- PER-002
- PER-004
- FR-015
- FR-021
- FR-026
- FR-031
- FR-043
- FR-045

### UXI-006 — Accessible Financial Charts

Essential financial information should
not depend exclusively on charts or colors.

References:

- All personas
- FR-042
- NFR-013
- NFR-014

### UXI-007 — Consistent User Interaction

Company selection and fiscal-year selection
should update relevant dashboard components
consistently.

References:

- All personas
- FR-039
- FR-040
- FR-046

## 12. Representative User Journey

| Stage | User Action | Expected System Behavior |
|---|---|---|
| Discover | Open the application | Display company discovery interface |
| Search | Enter a company name | Display matching companies |
| Select | Choose a company | Retrieve company financial information |
| Overview | Review financial KPIs | Display latest fiscal-year information |
| Explore | Inspect historical charts | Display annual financial trend data |
| Analyze | Review ratios and growth | Display calculated financial indicators |
| Verify | Review source and units | Display financial data metadata |
| Complete | Finish analysis | Preserve a consistent selected-company view |

## 13. Excluded User Needs

The following user needs are intentionally
excluded from MVP implementation:

- Investment recommendations.
- Real-time stock price monitoring.
- Portfolio management.
- Automated trading.
- Multi-company comparison.
- Financial report export.
- Live financial API integration.
- Personalized user accounts.
- AI-generated financial analysis.

Excluded needs shall not be implemented
unless formally approved through scope
change control.

## 14. Persona Validation Plan

The provisional personas should be evaluated
during prototype and MVP testing.

Suggested validation activities:

- Representative user interviews.
- Task-based usability testing.
- Dashboard terminology review.
- Financial ratio comprehension review.
- Error and missing-data comprehension review.

Potential success indicators:

- Users can select a sample company unaided.
- Users can locate financial performance indicators.
- Users can identify a fiscal reporting period.
- Users can distinguish zero from missing data.
- Users can recognize simulated financial data.

Formal measurement targets shall be defined
in the Acceptance Criteria and Test Strategy
documents where applicable.

No user research findings shall be recorded
unless the research has actually been conducted.

## 15. Persona Change Control

Persona changes shall be tracked through Git.

Changes that affect product scope or system
behavior shall reference the corresponding
business requirements and software requirements.

New user needs shall not automatically
authorize new application functionality.

## 16. Approval

| Role | Name | Approval Status |
|---|---|---|
| Project Owner | HB Lee | Approved |
| Product Owner | HB Lee | Approved |

---

End of Document
