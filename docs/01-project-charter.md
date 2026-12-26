
# Project Charter

## FinViz — Financial Statement Visualizer

## 1. Document Control

| Field | Value |
|---|---|
| Document ID | FINVIZ-DOC-001 |
| Document Title | Project Charter |
| Version | 0.1.0 |
| Status | Approved |
| Project Owner | HB Lee |
| Repository | financial-statement-visualizer |

### Revision History

| Version | Author | Description |
|---|---|---|
| 0.1.0 | HB Lee | Initial draft |

## 2. Project Overview

FinViz is an open-source web application designed
to simplify the understanding and analysis of
corporate financial statements through interactive
data visualization.

The project also serves as a reference implementation
of a structured, AI-assisted software development
lifecycle, covering requirements engineering,
architecture design, implementation, testing,
deployment, and maintenance.

## 3. Problem Statement

Corporate financial statements contain valuable
information but are often presented in complex
tables and lengthy financial reports.

Users without extensive financial knowledge may
experience difficulty in:

- Understanding financial statements.
- Identifying historical financial trends.
- Comparing financial performance across periods.
- Calculating and interpreting financial ratios.
- Understanding the financial health of a company.

FinViz aims to address these challenges through
an intuitive and accessible visualization platform.

## 4. Project Vision

To provide an intuitive financial visualization
platform that makes corporate financial information
more accessible and understandable.

The long-term vision is to establish an extensible
financial intelligence platform capable of supporting
multiple data sources, comparative analysis, and
AI-assisted financial insights.

## 5. Project Objectives

| ID | Objective |
|---|---|
| OBJ-001 | Simplify access to corporate financial information. |
| OBJ-002 | Provide interactive financial visualizations. |
| OBJ-003 | Support historical financial trend analysis. |
| OBJ-004 | Automatically calculate key financial ratios. |
| OBJ-005 | Establish a maintainable and extensible architecture. |
| OBJ-006 | Demonstrate a professional software development lifecycle. |
| OBJ-007 | Enable structured AI-assisted software development. |

## 6. Target Users

### Primary Users

- Individual investors
- Financial analysts
- Business professionals

### Secondary Users

- Students
- Researchers
- Software developers
- Financial technology enthusiasts

## 7. Project Scope

### 7.1 In Scope — MVP

The initial release, v0.1.0, will include:

- Company search and selection.
- Financial statement retrieval from mock data.
- Historical financial data visualization.
- Revenue visualization.
- Operating profit visualization.
- Net income visualization.
- Asset, liability, and equity visualization.
- Key financial ratio calculations.
- Year-over-year growth calculations.
- Web-based financial dashboard.
- REST API.
- Automated testing.
- Technical documentation.
- Continuous integration using GitHub Actions.

### 7.2 Out of Scope — MVP

The following capabilities are excluded from the
initial release:

- Real-time stock market data.
- Stock price prediction.
- Investment recommendations.
- Automated trading.
- User authentication and authorization.
- Subscription and payment services.
- Native mobile applications.
- AI-generated financial analysis.
- External financial data API integration.
- Multi-company comparative analysis.
- Cash flow statement visualization.

### 7.3 Future Enhancements

Potential future enhancements include:

- Open DART API integration.
- Database persistence.
- Multi-company comparative analysis.
- Cash flow statement visualization.
- Global financial data integration.
- AI-assisted financial analysis.
- Financial report export.
- Customizable dashboards.

## 8. Project Deliverables

| ID | Deliverable |
|---|---|
| DEL-001 | Project Charter |
| DEL-002 | Business Requirements Document |
| DEL-003 | Software Requirements Specification |
| DEL-004 | System Architecture Document |
| DEL-005 | Data Model Specification |
| DEL-006 | API Specification |
| DEL-007 | UI/UX Design Document |
| DEL-008 | Architecture Decision Records |
| DEL-009 | AI Agent Instructions |
| DEL-010 | AI Agent Skills |
| DEL-011 | Backend Application |
| DEL-012 | Frontend Application |
| DEL-013 | Test Strategy and Test Cases |
| DEL-014 | CI/CD Configuration |
| DEL-015 | Deployment Guide |
| DEL-016 | User Guide |
| DEL-017 | Requirements Traceability Matrix |
| DEL-018 | GitHub Release Package |

## 9. Success Criteria

The MVP will be considered successful when:

| ID | Success Criterion |
|---|---|
| SC-001 | Users can search and select a sample company. |
| SC-002 | Users can view at least five years of sample financial data. |
| SC-003 | Financial data is displayed through interactive charts. |
| SC-004 | Financial ratio calculations match approved test fixtures. |
| SC-005 | The REST API is documented and accessible. |
| SC-006 | Critical business logic has automated test coverage. |
| SC-007 | All required automated tests pass. |
| SC-008 | GitHub Actions successfully executes the CI pipeline. |
| SC-009 | The application can be installed using documented instructions. |
| SC-010 | No credentials or API secrets are committed to Git. |
| SC-011 | Required project documentation is complete and reviewed. |

## 10. Constraints

- The project is initially developed by a single
  developer with AI-assisted development tools.
- The MVP must not require paid external services.
- The architecture must remain simple and maintainable.
- The application must support local development.
- External dependencies must be reviewed for
  security and licensing considerations.
- All financial data sources must be clearly identified.
- Financial data must not be presented as
  professional investment advice.

## 11. Assumptions

- Users have access to a modern web browser.
- Initial financial data will be provided as
  structured mock data.
- The initial financial reporting currency is KRW.
- The initial target market is South Korea.
- External financial data sources may be added
  in subsequent releases.
- AI-assisted development output will be reviewed
  and validated by the project owner.

## 12. Project Risks

| ID | Risk | Impact | Mitigation |
|---|---|---|---|
| RSK-001 | Scope creep | High | Maintain a clearly defined MVP scope. |
| RSK-002 | Incorrect financial calculations | High | Define calculation rules and automated tests. |
| RSK-003 | Inconsistent financial data | High | Implement schema and data validation. |
| RSK-004 | AI-generated code defects | High | Apply code review and automated testing. |
| RSK-005 | External API limitations | Medium | Use mock data for the initial release. |
| RSK-006 | Security vulnerabilities | High | Review dependencies and protect credentials. |
| RSK-007 | Documentation becoming outdated | Medium | Update documentation with relevant code changes. |

## 13. Project Milestones

| Milestone | Description |
|---|---|
| M1 | Project Foundation |
| M2 | Requirements Engineering |
| M3 | Architecture and Design |
| M4 | AI-Assisted Development Framework |
| M5 | Application Implementation |
| M6 | Quality Assurance |
| M7 | CI/CD and Deployment |
| M8 | MVP Release v0.1.0 |

## 14. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Project Owner | Project direction and final approval |
| Product Owner | Product scope and prioritization |
| Business Analyst | Requirements definition |
| Solution Architect | Architecture and technical decisions |
| Software Engineer | Application implementation |
| QA Engineer | Testing and quality assurance |
| DevOps Engineer | CI/CD and deployment |
| Security Reviewer | Security and dependency review |
| Technical Writer | Project documentation |
| AI Coding Agent | Assisted implementation and documentation |

During the initial development phase, HB Lee will
assume the human project roles, supported by AI tools.

The project owner retains final responsibility for
all project decisions, approvals, and releases.

## 15. Approval and Change Control

This document establishes the initial project
direction and scope.

Significant changes to project objectives, scope,
deliverables, or success criteria must be reviewed
by the project owner.

Approved changes must be documented in the revision
history and tracked through Git.

| Role | Name | Approval Status |
|---|---|---|
| Project Owner | HB Lee | Approved |

---

End of Document
