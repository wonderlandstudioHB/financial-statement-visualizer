
# FinViz — Financial Statement Visualizer

![Target Release](https://img.shields.io/badge/target-v0.1.0-blue)
![Status](https://img.shields.io/badge/status-planning-orange)
![Backend](https://img.shields.io/badge/backend-FastAPI-green)
![Frontend](https://img.shields.io/badge/frontend-React-blue)
![Development](https://img.shields.io/badge/development-AI--Assisted-purple)
![License](https://img.shields.io/badge/license-MIT-green)

A web-based financial statement visualization platform
designed to make corporate financial information more
accessible, understandable, and actionable.

---

## 1. Overview

FinViz is a financial visualization application
that aims to transform structured corporate financial
data into intuitive and interactive dashboards.

The initial version focuses on financial statements
of South Korean companies using structured sample data.

Future versions will support external financial data
sources, including the Open DART API.

This project also demonstrates a professional,
specification-driven and AI-assisted software
development lifecycle.

## 2. Project Objectives

- Simplify corporate financial statement analysis.
- Visualize historical financial performance.
- Calculate key financial ratios.
- Provide an intuitive financial dashboard.
- Establish a maintainable software architecture.
- Demonstrate professional development practices.
- Enable structured AI-assisted development.

## 3. Features

### MVP — v0.1.0 (Planned)

- Company search and selection
- Historical financial data retrieval
- Revenue and profit visualization
- Balance sheet visualization
- Financial ratio calculations
- Year-over-year growth analysis
- Interactive financial dashboard
- REST API
- Automated testing
- Continuous integration

### Future Features

- Open DART API integration
- Database persistence
- Multi-company comparison
- Cash flow statement visualization
- AI-assisted financial analysis
- Financial report export
- Global financial data integration

## 4. Dashboard Preview

The planned financial dashboard will include:

- Revenue
- Operating profit
- Net income
- Total assets
- Total liabilities
- Total equity
- Operating margin
- Net profit margin
- Year-over-year revenue growth

Application screenshots will be added after
the initial implementation.

## 5. Technology Stack

The following technologies are proposed
for this project.

| Layer | Technology |
|---|---|
| Frontend | React |
| Frontend Language | TypeScript |
| Build Tool | Vite |
| Visualization | Recharts |
| Backend | Python |
| API Framework | FastAPI |
| Data Validation | Pydantic |
| Initial Data Source | Mock JSON |
| Future Database | SQLite |
| Future External API | Open DART |
| Backend Testing | Pytest |
| Frontend Testing | Vitest |
| End-to-End Testing | Playwright |
| Version Control | Git |
| Repository | GitHub |
| CI/CD | GitHub Actions |
| Containerization | Docker |

## 6. System Architecture

The application follows a layered architecture
with separate presentation and backend components.

```mermaid
flowchart TD
    A[Web Browser] --> B[React Frontend]
    B -->|REST API / JSON| C[FastAPI Backend]
    C --> D[Financial Analysis Service]
    D --> E[Data Repository]
    E --> F[Mock JSON Data]
    E -. Future .-> G[SQLite Database]
    E -. Future .-> H[Open DART API]
```

The initial architecture prioritizes simplicity,
maintainability, and extensibility.

## 7. Repository Structure

The current repository structure is:

```text
financial-statement-visualizer/
├── README.md
└── docs/
    └── 01-project-charter.md
```

The planned repository structure is:

```text
financial-statement-visualizer/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── SECURITY.md
├── LICENSE
├── .gitignore
├── .env.example
├── .editorconfig
├── docs/
│   └── adr/
├── .agents/
│   └── skills/
├── backend/
├── frontend/
├── data/
│   └── mock/
├── tests/
│   └── e2e/
├── scripts/
└── .github/
    └── workflows/
```

## 8. Getting Started

### Prerequisites

The planned development environment requires:

- Git
- Python
- Node.js
- npm
- Visual Studio Code

Exact runtime versions will be defined
during the implementation phase.

### Installation

Installation instructions will be added
after the initial application setup.

### Running the Application

The application is currently in the planning phase.

Backend and frontend execution instructions
will be added during implementation.

## 9. API Overview

The following REST API endpoints are proposed.

| Method | Endpoint | Description |
|---|---|---|
| GET | /health | Service health check |
| GET | /api/v1/companies | List or search companies |
| GET | /api/v1/companies/{id} | Retrieve company details |
| GET | /api/v1/companies/{id}/financials | Retrieve financial statements |
| GET | /api/v1/companies/{id}/ratios | Retrieve financial ratios |

The final API contract will be defined in
the API Specification document.

## 10. Documentation

### Available Documents

| Document | Description |
|---|---|
| [Project Charter](docs/01-project-charter.md) | Project objectives, scope, and success criteria |
| [Business Requirements](docs/02-business-requirements.md) | Business requirements, rules, and priorities |
| [Software Requirements](docs/03-software-requirements.md) | Functional and non-functional requirements, financial calculation rules |
| [User Personas](docs/user-personas.md) | Target user profiles, goals, pain points, and usage scenarios |
| [User Stories](docs/user-stories.md) | Epics, user stories, and initial product backlog |

### Planned Documents

| Document | Status |
|---|---|
| System Architecture | Planned |
| Data Model Specification | Planned |
| API Specification | Planned |
| UI/UX Design | Planned |
| Test Strategy | Planned |
| Deployment Guide | Planned |
| User Guide | Planned |
| Requirements Traceability Matrix | Planned |
| Architecture Decision Records | Planned |

## 11. AI-Assisted Development

This project adopts a structured AI-assisted
development methodology.

The AI development framework will include:

- Project-level agent instructions
- Reusable development skills
- Specification-driven implementation
- Automated testing
- Code review
- Requirements traceability
- Architecture decision records

### Planned AI Agent Configuration

```text
AGENTS.md
CLAUDE.md
.agents/
└── skills/
    ├── backend-development/
    │   └── SKILL.md
    ├── frontend-development/
    │   └── SKILL.md
    ├── financial-analysis/
    │   └── SKILL.md
    ├── testing/
    │   └── SKILL.md
    └── code-review/
        └── SKILL.md
```

AI-generated code and documentation must be
reviewed and validated before approval.

Agent-specific discovery and configuration
will be documented separately.

## 12. Testing

The project will implement multiple levels
of automated testing.

| Test Type | Framework |
|---|---|
| Backend Unit Testing | Pytest |
| Backend Integration Testing | Pytest |
| Frontend Testing | Vitest |
| End-to-End Testing | Playwright |

Test execution instructions will be added
during the implementation phase.

## 13. Development Workflow

The project follows a specification-driven
development workflow.

```mermaid
flowchart LR
    A[Requirements] --> B[Design]
    B --> C[GitHub Issue]
    C --> D[Implementation]
    D --> E[Testing]
    E --> F[Code Review]
    F --> G[Pull Request]
    G --> H[Merge]
```

All significant changes should be traceable
to documented requirements or approved
development tasks.

## 14. Roadmap

### Phase 1 — Project Foundation

- [X] Project Charter
- [X] README
- [X] Repository configuration
- [X] GitHub repository setup

### Phase 2 — Requirements Engineering

- [X] Business Requirements
- [X] Software Requirements
- [X] User Personas
- [X] User Stories
- [ ] Acceptance Criteria

### Phase 3 — Architecture and Design

- [ ] System Architecture
- [ ] Data Model
- [ ] API Specification
- [ ] UI/UX Design
- [ ] Architecture Decision Records

### Phase 4 — AI-Assisted Development

- [ ] Agent Instructions
- [ ] Backend Development Skill
- [ ] Frontend Development Skill
- [ ] Financial Analysis Skill
- [ ] Testing Skill
- [ ] Code Review Skill

### Phase 5 — Implementation

- [ ] Backend Application
- [ ] Mock Financial Data
- [ ] REST API
- [ ] Frontend Application
- [ ] Financial Dashboard

### Phase 6 — Quality Assurance

- [ ] Unit Testing
- [ ] Integration Testing
- [ ] End-to-End Testing
- [ ] Security Review

### Phase 7 — Deployment and Release

- [ ] GitHub Actions
- [ ] Docker Configuration
- [ ] Deployment Documentation
- [ ] MVP Release v0.1.0

### Phase 8 — Future Enhancements

- [ ] Open DART API Integration
- [ ] SQLite Database
- [ ] Multi-Company Comparison
- [ ] Cash Flow Visualization
- [ ] AI Financial Analysis

## 15. Contributing

Contribution guidelines will be provided
in CONTRIBUTING.md.

All contributions should follow the project's
requirements, coding standards, and testing
guidelines.

## 16. License

## 16. License

This project is licensed under the MIT License.

See the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 HB Lee.

## 17. Disclaimer

FinViz is intended for educational and
informational purposes only.

Financial information and analysis provided
by this application do not constitute
professional investment advice.

Sample financial data must be clearly
identified as simulated data.

## 18. Author

**HB Lee**

Project Owner and Developer

---

FinViz — Making Financial Data Understandable.
