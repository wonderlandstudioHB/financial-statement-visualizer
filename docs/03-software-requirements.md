
# Software Requirements Specification

## FinViz — Financial Statement Visualizer

## 1. Document Control

| Field | Value |
|---|---|
| Document ID | FINVIZ-DOC-003 |
| Document Title | Software Requirements Specification |
| Version | 0.1.0 |
| Status | Approved |
| Project Owner | HB Lee |
| Target Release | v0.1.0 |
| Parent Document | FINVIZ-DOC-002 |

### Revision History

| Version | Author | Description |
|---|---|---|
| 0.1.0 | HB Lee | Initial software requirements |

### References

- [Project Charter](01-project-charter.md)
- [Business Requirements](02-business-requirements.md)
- System Architecture (Planned)
- Data Model Specification (Planned)
- API Specification (Planned)
- Test Strategy (Planned)

## 2. Purpose

This document defines the functional,
non-functional, data, interface, and validation
requirements for the FinViz MVP.

It establishes a common implementation and
verification baseline for developers,
QA engineers, and AI coding agents.

## 3. Product Scope

FinViz is a browser-based financial statement
visualization application.

The MVP shall provide:

- Company discovery and selection.
- Historical financial statement retrieval.
- Income statement visualization.
- Balance sheet visualization.
- Financial ratio calculations.
- Year-over-year growth analysis.
- Data validation and error handling.
- Financial data transparency.

The MVP shall use simulated financial data.

Live external financial APIs, authentication,
payments, AI financial analysis, cash flow
visualization, and multi-company comparisons
are outside the initial implementation scope.

## 4. Definitions

| Term | Definition |
|---|---|
| MVP | Minimum Viable Product |
| FY | Fiscal Year |
| KRW | Korean Won |
| YoY | Year-over-Year |
| API | Application Programming Interface |
| N/A | Not Available or Not Applicable |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| DR | Data Requirement |
| VR | Validation Requirement |
| ER | Error Handling Requirement |
| IR | Interface Requirement |
| FC | Financial Calculation Specification |

## 5. System Context

The application shall consist of:

- A browser-based user interface.
- An application service exposing a REST API.
- A financial calculation capability.
- A financial data retrieval capability.
- A structured simulated data source.

The detailed component architecture shall
be defined in the System Architecture document.

## 6. User Characteristics

The application is intended for:

- Individual investors
- Financial analysts
- Business professionals
- Students and researchers

Users shall not be required to have
programming knowledge or specialized
financial analysis software.

## 7. Functional Requirements

All functional requirements are mandatory
unless otherwise specified.

### 7.1 Company Discovery

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-001 | The system shall provide a list of available sample companies. | BR-001 |
| FR-002 | The system shall allow users to search companies by Korean name, English name, or company identifier using substring matching. English matching shall be case-insensitive. | BR-001 |
| FR-003 | The system shall allow users to select one company from the available companies. | BR-001 |
| FR-004 | The system shall display the selected company's name and identifier. | BR-001, BR-008 |
| FR-005 | The system shall display a clear empty-state message when no companies match the search criteria. | BR-001, BR-009 |

### 7.2 Historical Financial Information

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-006 | The system shall retrieve annual financial records for the selected company. | BR-002 |
| FR-007 | The system shall support at least five consecutive annual reporting periods for each sample company. | BR-002 |
| FR-008 | The system shall display historical records in ascending fiscal-year order. | BR-002 |
| FR-009 | The system shall allow users to select an available fiscal year for detailed analysis. | BR-002 |
| FR-010 | The system shall select the latest available fiscal year by default when a company is selected. | BR-002, BR-008 |

### 7.3 Income Statement Visualization

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-011 | The system shall display annual revenue. | BR-003 |
| FR-012 | The system shall display annual operating profit. | BR-003 |
| FR-013 | The system shall display annual net income. | BR-003 |
| FR-014 | The system shall visualize historical revenue, operating profit, and net income using charts. | BR-003 |
| FR-015 | The system shall display negative income statement values without changing their signs. | BR-003 |
| FR-016 | The system shall provide financial values and fiscal-year information when users inspect chart data points. | BR-003, BR-008 |

### 7.4 Balance Sheet Visualization

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-017 | The system shall display total assets for the selected fiscal year. | BR-005 |
| FR-018 | The system shall display total liabilities for the selected fiscal year. | BR-005 |
| FR-019 | The system shall display total equity for the selected fiscal year. | BR-005 |
| FR-020 | The system shall visually represent the relationship between assets, liabilities, and equity. | BR-005 |
| FR-021 | The system shall support negative equity without displaying misleading proportions. | BR-005 |

### 7.5 Financial Ratio Analysis

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-022 | The system shall calculate operating margin according to FC-001. | BR-004 |
| FR-023 | The system shall calculate net profit margin according to FC-002. | BR-004 |
| FR-024 | The system shall calculate the liabilities-to-equity ratio according to FC-003. | BR-004 |
| FR-025 | The system shall display calculated financial ratios for the selected fiscal year. | BR-004 |
| FR-026 | The system shall display undefined financial ratios as N/A. | BR-004, BR-009 |

### 7.6 Financial Growth Analysis

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-027 | The system shall calculate YoY revenue growth according to FC-004. | BR-006 |
| FR-028 | The system shall calculate YoY operating profit growth according to FC-005. | BR-006 |
| FR-029 | The system shall calculate YoY net income growth according to FC-006. | BR-006 |
| FR-030 | The system shall distinguish positive, negative, and zero growth. | BR-006 |
| FR-031 | The system shall display undefined growth rates as N/A. | BR-006, BR-009 |
| FR-032 | The system shall provide a descriptive transition status when profit changes between negative, zero, and positive values. | BR-006 |

### 7.7 Financial Data Transparency

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-033 | The system shall display the financial data source. | BR-007 |
| FR-034 | The system shall clearly identify simulated financial data. | BR-007 |
| FR-035 | The system shall display the financial reporting currency and presentation unit. | BR-007 |
| FR-036 | The system shall display the fiscal year and accounting scope. | BR-007 |
| FR-037 | The system shall display an educational and informational use disclaimer. | BR-007 |

### 7.8 Dashboard and User Interaction

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-038 | The system shall provide a browser-based financial dashboard. | BR-008 |
| FR-039 | The system shall update all company-specific dashboard information when the selected company changes. | BR-008 |
| FR-040 | The system shall update fiscal-year-specific indicators when the selected fiscal year changes. | BR-008 |
| FR-041 | The system shall display a loading indicator while retrieving financial information. | BR-008 |
| FR-042 | The system shall provide an accessible text or tabular representation of essential chart data. | BR-008 |

### 7.9 Data Quality and Error Handling

| ID | Requirement | BRD Reference |
|---|---|---|
| FR-043 | The system shall distinguish missing financial data from actual zero values. | BR-009 |
| FR-044 | The system shall validate financial records before presenting them as valid data. | BR-005, BR-009 |
| FR-045 | The system shall display understandable messages when requested information is unavailable. | BR-009 |
| FR-046 | The system shall prevent stale financial information from being displayed as belonging to a newly selected company. | BR-009, BR-008 |

## 8. Non-Functional Requirements

### 8.1 Performance

| ID | Requirement |
|---|---|
| NFR-001 | The 95th percentile response time for read-only financial API requests shall not exceed 500 milliseconds under the defined MVP test conditions. |
| NFR-002 | The dashboard shall render usable financial information within three seconds for at least 95% of measured initial-load trials under the defined MVP test conditions. |
| NFR-003 | The application shall support at least ten concurrent users performing read-only operations under the defined MVP test conditions. |

### MVP Performance Test Conditions

- Four CPU cores or equivalent.
- Eight GB of available system memory.
- Locally hosted frontend and backend.
- Production frontend build.
- Simulated financial data.
- Up to 100 companies.
- Up to ten annual records per company.
- No external network requests required.
- Ten concurrent virtual users.
- Minimum 100 API requests after warm-up.
- Minimum 20 initial dashboard-load trials.
- Test environment and results must be recorded.

These values are initial engineering targets
and must be validated before release.

### 8.2 Security

| ID | Requirement |
|---|---|
| NFR-004 | The application shall not include hard-coded credentials or API secrets. |
| NFR-005 | Configuration values containing secrets shall be supplied through environment variables or an approved secret management mechanism. |
| NFR-006 | The system shall validate externally supplied inputs. |
| NFR-007 | API error responses shall not expose internal stack traces or sensitive configuration values. |
| NFR-008 | Browser cross-origin access shall be restricted to explicitly configured origins when CORS is required. |
| NFR-009 | Dependencies shall be reviewed for known security vulnerabilities before release. |

### 8.3 Usability and Accessibility

| ID | Requirement |
|---|---|
| NFR-010 | The dashboard shall support current desktop versions of Chrome, Edge, and Firefox selected for release testing. |
| NFR-011 | The dashboard shall remain usable at viewport widths from 768 to 1920 pixels. |
| NFR-012 | Financial values shall include clear units and labels. |
| NFR-013 | Positive and negative financial states shall not rely exclusively on color. |
| NFR-014 | Essential search and selection controls shall support keyboard navigation. |
| NFR-015 | The main user interface shall use English and support Korean company-name characters. |

### 8.4 Reliability and Data Integrity

| ID | Requirement |
|---|---|
| NFR-016 | Identical financial inputs shall produce identical calculation results. |
| NFR-017 | Missing values shall not be silently converted to zero. |
| NFR-018 | Financial calculation failures shall not cause an uncontrolled application crash. |
| NFR-019 | Invalid records shall be identified and shall not be silently presented as valid financial data. |

### 8.5 Maintainability

| ID | Requirement |
|---|---|
| NFR-020 | Financial calculation logic shall be separable from presentation and data retrieval logic. |
| NFR-021 | Public application interfaces shall be documented. |
| NFR-022 | Critical financial calculation logic shall have automated unit tests. |
| NFR-023 | Source code shall follow the repository's documented coding standards. |
| NFR-024 | Requirements, tests, and documentation shall be updated when approved functionality changes. |

### 8.6 Portability and Deployment

| ID | Requirement |
|---|---|
| NFR-025 | The application shall support local development on Windows. |
| NFR-026 | Automated tests shall support a Linux-based CI environment. |
| NFR-027 | Application dependencies shall be reproducible using version-controlled dependency definitions and lock files where applicable. |
| NFR-028 | The application shall support containerized execution. |

### 8.7 Extensibility

| ID | Requirement | Priority | Reference |
|---|---|---|---|
| NFR-029 | The design shall define a data retrieval boundary that permits future external financial data integrations without rewriting core financial calculation logic. | Should Have | BR-010 |

External financial API integration is not
required for MVP acceptance.

### 8.8 Observability

| ID | Requirement |
|---|---|
| NFR-030 | The application service shall provide a health check interface. |
| NFR-031 | Application errors and validation failures shall be logged without exposing secrets. |
| NFR-032 | Unexpected application errors shall include a supportable error identifier. |

## 9. Data Requirements

### 9.1 Company Information

| Field | Type | Required | Description |
|---|---|---|---|
| company_id | String | Yes | Unique internal identifier |
| name_ko | String | Yes | Korean company name |
| name_en | String | Yes | English company name |
| industry | String | No | Industry classification |
| country | String | Yes | Country code |

Company identifiers shall remain unique
and stable within the data source.

### 9.2 Annual Financial Information

| Field | Type | Required | Description |
|---|---|---|---|
| company_id | String | Yes | Company identifier |
| fiscal_year | Integer | Yes | Fiscal reporting year |
| period_start | Date | Yes | Reporting period start |
| period_end | Date | Yes | Reporting period end |
| currency | String | Yes | Reporting currency |
| accounting_scope | Enum | Yes | CONSOLIDATED or SEPARATE |
| data_source | String | Yes | Source identifier |
| is_simulated | Boolean | Yes | Simulated data indicator |
| revenue | Integer or null | Yes | Annual revenue |
| operating_profit | Integer or null | Yes | Operating profit or loss |
| net_income | Integer or null | Yes | Net income or loss |
| total_assets | Integer or null | Yes | Total assets |
| total_liabilities | Integer or null | Yes | Total liabilities |
| total_equity | Integer or null | Yes | Total equity |

### DR-001 — Monetary Representation

Monetary source values shall be represented
as integer KRW amounts without presentation
rounding.

### DR-002 — Missing Values

A missing financial value shall be represented
as null.

Required financial fields must exist in
each record, even when their value is null.

### DR-003 — Reporting Scope

Each company shall use a consistent
accounting scope across its MVP time series.

### DR-004 — Simulated Data

All MVP financial records shall have:

- currency = KRW
- data_source = MOCK
- is_simulated = true

Sample companies shall use fictional
identities to avoid misleading users.

### DR-005 — Record Uniqueness

The following combination shall be unique:

- company_id
- fiscal_year
- accounting_scope

### DR-006 — Data Retrieval

The MVP shall use version-controlled,
structured JSON files as its financial
data source.

### DR-007 — Numerical Precision

Monetary values shall not lose precision
when transferred between application components.

The API shall serialize monetary values
as base-10 integer strings or null.

The frontend shall retain the original
monetary representation before converting
values into presentation-level chart units.

### DR-008 — Reporting Period

Each annual record shall identify its
actual period start and end dates.

YoY calculations shall use comparable
consecutive annual reporting periods.

## 10. Financial Calculation Specifications

### 10.1 Common Calculation Rules

- Use original monetary values.
- Use decimal arithmetic for calculations.
- Do not round intermediate results.
- Return null when a result is undefined.
- Preserve valid negative results.
- Round final percentage values to two
  decimal places using ROUND_HALF_UP.
- Display percentage values with two
  decimal places.
- Display undefined values as N/A.

### FC-001 — Operating Margin

Formula:

    operating_profit / revenue * 100

Required inputs:

- operating_profit
- revenue

Return null if:

- Either input is missing.
- Revenue is zero or negative.

Output unit: percentage.

References: BR-004, BUR-004, BUR-005,
BUR-007, BUR-010.

### FC-002 — Net Profit Margin

Formula:

    net_income / revenue * 100

Required inputs:

- net_income
- revenue

Return null if:

- Either input is missing.
- Revenue is zero or negative.

Output unit: percentage.

References: BR-004, BUR-004, BUR-005,
BUR-007, BUR-010.

### FC-003 — Liabilities-to-Equity Ratio

Formula:

    total_liabilities / total_equity * 100

Required inputs:

- total_liabilities
- total_equity

Return null if:

- Either input is missing.
- Total equity is zero or negative.
- Total liabilities are invalid.

Output unit: percentage.

Negative equity shall be displayed separately.

References: BR-004, BR-005, BUR-004,
BUR-005, BUR-010.

### FC-004 — YoY Revenue Growth

Formula:

    (current_revenue - previous_revenue)
    / previous_revenue * 100

Return null if:

- Either input is missing.
- Previous revenue is zero or negative.
- The previous reporting period is unavailable.
- The reporting periods are not comparable.

Output unit: percentage.

### FC-005 — YoY Operating Profit Growth

Formula:

    (current_operating_profit
    - previous_operating_profit)
    / previous_operating_profit * 100

Return null if:

- Either input is missing.
- Previous operating profit is zero or negative.
- The previous reporting period is unavailable.
- The reporting periods are not comparable.

Output unit: percentage.

### FC-006 — YoY Net Income Growth

Formula:

    (current_net_income - previous_net_income)
    / previous_net_income * 100

Return null if:

- Either input is missing.
- Previous net income is zero or negative.
- The previous reporting period is unavailable.
- The reporting periods are not comparable.

Output unit: percentage.

FC-004 through FC-006 reference BR-006,
BUR-008, BUR-010, BUR-011, and BUR-012.

### FC-007 — Profit Transition Classification

For operating profit and net income,
the system shall classify comparable periods
using the following states.

| Previous | Current | Status |
|---|---|---|
| Negative | Positive | TURNAROUND |
| Positive | Negative | TURNED_TO_LOSS |
| Negative | Negative, greater than previous | LOSS_NARROWED |
| Negative | Negative, less than previous | LOSS_WIDENED |
| Negative | Same negative value | LOSS_UNCHANGED |
| Negative | Zero | BREAK_EVEN_RECOVERY |
| Positive | Zero | BREAK_EVEN_FROM_PROFIT |
| Zero | Positive | PROFIT_STARTED |
| Zero | Negative | LOSS_STARTED |
| Zero | Zero | BREAK_EVEN_UNCHANGED |
| Positive | Positive | CONTINUING_PROFIT |
| Missing | Any value | INSUFFICIENT_DATA |
| Any value | Missing | INSUFFICIENT_DATA |

Non-comparable reporting periods shall
return INSUFFICIENT_DATA.

The transition status shall not replace
the original financial values.

### 10.2 Calculation Examples

All example monetary inputs use a
consistent monetary unit.

| Calculation | Input | Expected Result |
|---|---|---|
| Operating margin | Revenue 100, profit 20 | 20.00% |
| Operating margin | Revenue 100, profit -20 | -20.00% |
| Operating margin | Revenue 0, profit 20 | null |
| Operating margin | Revenue null, profit 20 | null |
| Operating margin | Revenue 100, profit 0 | 0.00% |
| Net profit margin | Revenue 100, income 15 | 15.00% |
| Liabilities-to-equity | Liabilities 80, equity 120 | 66.67% |
| Liabilities-to-equity | Liabilities 80, equity -20 | null |
| YoY growth | Previous 100, current 120 | 20.00% |
| YoY growth | Previous 100, current 80 | -20.00% |
| YoY growth | Previous 100, current -20 | -120.00% |
| YoY growth | Previous 0, current 20 | null |
| YoY growth | Previous -100, current 50 | null; TURNAROUND for profit metrics |
| YoY growth | Previous -100, current -50 | null; LOSS_NARROWED for profit metrics |

## 11. Data Validation Requirements

| ID | Validation Requirement |
|---|---|
| VR-001 | Company identifiers shall be non-empty and unique. |
| VR-002 | Financial records shall reference an existing company identifier. |
| VR-003 | Fiscal year shall be a four-digit integer matching the reporting period end year. |
| VR-004 | Duplicate annual financial records shall be rejected. |
| VR-005 | Monetary values shall be valid integers or null. |
| VR-006 | Total assets and total liabilities shall not be negative. |
| VR-007 | Negative operating profit, net income, and equity shall be supported. |
| VR-008 | Total assets shall equal total liabilities plus total equity when all three amounts are available. |
| VR-009 | Accounting scope shall be consistent across each company time series. |
| VR-010 | Currency shall be KRW for the MVP. |
| VR-011 | Reporting periods shall have valid start and end dates. |
| VR-012 | MVP source records shall be explicitly marked as simulated. |

### MVP Balance Sheet Validation Tolerance

The validation tolerance shall be zero KRW
for complete simulated balance sheet records.

If any balance sheet component is missing,
the accounting equation shall be classified
as not verifiable rather than valid.

Malformed, duplicate, or inconsistent mock data
shall prevent the affected dataset from being
loaded as valid financial information.

## 12. External Interface Requirements

### 12.1 User Interface

| ID | Requirement |
|---|---|
| IR-001 | The system shall provide a company search and selection interface. |
| IR-002 | The system shall provide a fiscal-year selection interface. |
| IR-003 | The system shall provide a financial KPI summary. |
| IR-004 | The system shall provide historical financial charts. |
| IR-005 | The system shall provide a balance sheet visualization. |
| IR-006 | The system shall provide financial ratio and growth indicators. |

Detailed layouts and interaction designs
shall be defined in the UI/UX Design document.

### 12.2 Application API

| ID | Requirement |
|---|---|
| IR-007 | The application service shall provide a REST API. |
| IR-008 | Financial API responses shall use JSON. |
| IR-009 | The API shall provide a company discovery operation. |
| IR-010 | The API shall provide a historical financial data retrieval operation. |
| IR-011 | The API shall provide a financial ratio and growth retrieval operation. |
| IR-012 | The API shall provide a health check operation. |
| IR-013 | Public API operations shall have machine-readable OpenAPI documentation. |

Exact endpoints, request schemas, response
schemas, and status codes shall be defined
in the API Specification document.

### 12.3 External Data Interfaces

No external financial API connectivity
is required for MVP operation.

## 13. Error Handling Requirements

| ID | Condition | Expected Behavior |
|---|---|---|
| ER-001 | Company search has no results | Return an empty result and display a clear message. |
| ER-002 | Unknown company identifier | Return a not-found error. |
| ER-003 | Invalid request parameter | Return a validation error. |
| ER-004 | Financial year is unavailable | Return a not-found result for the requested period. |
| ER-005 | Financial value is missing | Return null and display N/A. |
| ER-006 | Financial ratio is undefined | Return null and display N/A. |
| ER-007 | Invalid financial dataset | Reject the affected dataset and log the validation failure. |
| ER-008 | Application service is unavailable | Display a service availability message and permit retry. |
| ER-009 | Unexpected application error | Return a safe error response and log the error identifier. |
| ER-010 | New company data is loading | Clear or clearly hide previous company financial values. |

### Error Response Principles

- Provide a stable machine-readable error code.
- Provide a human-readable error message.
- Include an error identifier for unexpected errors.
- Do not expose internal stack traces.
- Do not expose confidential configuration.
- Do not display undefined financial values as zero.

## 14. Presentation Requirements

### 14.1 Financial Display Units

The system shall support the following
presentation units:

| Unit | KRW Divisor |
|---|---|
| KRW | 1 |
| Million KRW | 1000000 |
| Billion KRW | 1000000000 |
| Trillion KRW | 1000000000000 |

The default monetary presentation unit
shall be Billion KRW.

The application shall apply a consistent
monetary unit across each chart.

Monetary presentation values shall be
displayed with up to two decimal places.

### 14.2 Financial Charts

Charts shall:

- Identify the represented financial metrics.
- Identify financial reporting periods.
- Display positive and negative values correctly.
- Identify monetary or percentage units.
- Provide accessible financial values.
- Preserve missing data as missing observations.
- Avoid misleading visualization of negative equity.

### 14.3 Dashboard States

The dashboard shall support:

- Initial state
- Loading state
- Data available state
- No search results state
- Partial financial data state
- Error state

The application shall not display old
financial values as belonging to a newly
selected company.

## 15. Requirements Traceability

| Business Requirement | Software Requirements |
|---|---|
| BR-001 | FR-001 to FR-005 |
| BR-002 | FR-006 to FR-010 |
| BR-003 | FR-011 to FR-016 |
| BR-004 | FR-022 to FR-026; FC-001 to FC-003 |
| BR-005 | FR-017 to FR-021; FR-044; VR-006 to VR-008 |
| BR-006 | FR-027 to FR-032; FC-004 to FC-007 |
| BR-007 | FR-033 to FR-037; DR-004 |
| BR-008 | FR-038 to FR-042; NFR-010 to NFR-015 |
| BR-009 | FR-043 to FR-046; ER-001 to ER-010 |
| BR-010 | NFR-029 |

A detailed Requirements Traceability Matrix
shall be maintained separately.

## 16. Verification Strategy

Each mandatory requirement shall be verified
using one or more of the following methods:

| Method | Description |
|---|---|
| Unit Test | Verify individual calculation and validation rules. |
| Integration Test | Verify interactions between system components. |
| API Test | Verify request, response, and error behavior. |
| UI Test | Verify dashboard functionality. |
| End-to-End Test | Verify complete user workflows. |
| Performance Test | Verify measurable performance requirements. |
| Inspection | Review source code, documents, or configuration. |

The detailed test strategy shall be defined
in the Test Strategy document.

## 17. MVP Acceptance Conditions

The MVP shall be accepted when:

- All mandatory software requirements pass
  their assigned verification activities.
- Financial calculations match approved
  calculation examples and edge cases.
- The defined performance targets are met
  or formally revised through change control.
- No unresolved critical security defects exist.
- Automated test results are documented.
- Application installation and operation
  are documented.
- Project documentation is complete.
- The project owner approves the release.

## 18. Constraints

- No paid external service is required.
- No user authentication is included.
- Financial data is simulated.
- Initial financial currency is KRW.
- The MVP is a read-only application.
- No investment recommendations are generated.
- The architecture shall remain simple
  enough for a single-developer project.

## 19. Requirements Change Control

Changes to approved software requirements
shall be tracked through GitHub Issues.

Each change shall identify:

- Affected requirement IDs.
- Reason for the change.
- Business impact.
- Architecture impact.
- Implementation impact.
- Test impact.
- Project owner approval.

Requirement IDs shall remain stable.

Retired requirement IDs shall not be reused.

## 20. Approval

| Role | Name | Approval Status |
|---|---|---|
| Project Owner | HB Lee | Approved |
| Product Owner | HB Lee | Approved |
| Solution Architect | HB Lee | Approved |

---

End of Document
