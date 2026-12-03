# Everybody Votes — Final Design Report

**CS 5001 — Senior Design I | Fall 2026**

## Table of Contents

1. [Team names including the advisor](#1-team-names-including-the-advisor)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

## 1. Team names including the advisor

- **Hannah Krzywkowski** — Computer Science and Philosophy
- **Aryan Balyan** — Computer Science
- **Faculty Advisor:** Dr. Hrishikesh Vinayak Bhide

**Project abstract:** Everybody Votes is a polling website inspired by the Wii Everybody Votes Channel. Guests and registered users vote on scheduled polls and view permitted results. Optional features include predictions, history and demographic comparisons. The design uses Flask, Jinja2 and SQLite, with accessibility, privacy and a zero-cost local demonstration in mind.

## 2. Project Description

Everybody Votes is a web application where users can answer polls and view voting results. Guests can participate without creating an account, while registered users may access additional features such as predictions, voting history, and personal statistics.

The project focuses on creating a simple, accessible, and privacy-conscious voting experience.

[Full Project Description](Project-Description.md)

### Planned Features

- Guest and registered user voting
- Administrator-created and scheduled polls
- Multiple-choice questions with 2–6 answer options
- Voting results with counts and percentages
- Predictions, voting history, and personal statistics
- Optional demographic comparisons with privacy protections
- Accessible and responsive user interface

The Must release includes poll publication, guest and registered voting, accounts and gated results. Predictions, history, archive and demographic comparisons are Should features, implemented after the core workflow is stable. Basic keyboard navigation, labeled controls, visible focus, and readable text results and errors are required in the Must release; the timed volunteer usability target is Should. Duplicate voting is prevented for the same registered account or retained guest session. The system does not guarantee one vote per person across sessions or devices; registered-to-guest voting after logout is not linked to the prior account vote.

## 3. User Stories and Design Diagrams

### User Stories

Guests need to vote without registering; administrators need to publish scheduled polls; maintainers need safe troubleshooting information; keyboard-only users need accessible voting; and privacy-conscious users need optional demographic fields. Registered users may access personal features.

- [User Stories and Use Cases](Other_Design_Docs/04_User_Stories.md)
- [Requirements Document](Other_Design_Docs/09_Requirements_Document.md)
- [Technical Specification](Other_Design_Docs/09_Technical_Specification.md)
- [Test and Validation Plan](Planning/10_Test_Plan.md)

### Design Documents and Diagrams

#### D0 — High-Level Design

[Full D0 design](Design_Diagrams/D0_High_Level_Design.md). Rectangles represent logical modules; arrows represent interfaces or data flows. UI0 is browser interaction; I1–I4 are internal module calls and I5–I8 are database operations.

![D0 Block Diagram](Design_Diagrams/D0_Block_Diagram.svg)

![D0 Data Flow Diagram](Design_Diagrams/D0_Data_Flow.svg)

#### D1 — Detailed Design

[Full D1 design](Design_Diagrams/D1_Detailed_Design.md). Entity boxes represent relational records; arrows show foreign-key relationships and cardinalities. PK means primary key, FK means foreign key, and ? means nullable.

![D1 Data Model](Design_Diagrams/D1_Data_Model.svg)

#### D2 — Detailed Design

[Full D2 design](Design_Diagrams/D2_Detailed_Design.md). Rounded boxes represent actions or lifecycle states, diamonds represent decisions, and arrows represent transitions. Labeled terminal boxes show HTTP outcomes; crossed-out arrows indicate forbidden transitions.

![D2 Poll Lifecycle](Design_Diagrams/D2_Poll_Lifecycle.svg)

![D2 Vote and Error Flow](Design_Diagrams/D2_Vote_Error_Flow.svg)

[Peer Review Notes](Design_Diagrams/Peer_Review_Notes.md)

### Component Responsibilities

| Component | Purpose | Owner |
|---|---|---|
| C1 Web Interface | Present accessible voting, account, administration and results screens. | Hannah |
| C2 Account & Access | Verify identity, session and permissions. | Aryan |
| C3 Poll Management | Maintain official poll definitions and schedules. | Aryan |
| C4 Vote & Prediction | Validate and record eligible poll participation. | Hannah |
| C5 Results & Statistics | Provide permitted aggregate and personal statistics. | Hannah |
| C6 Data Store | Persist and retrieve application records consistently. | Aryan |

C1–C5 are logical modules in one application, not separate deployed services. C6 is SQLite. The final specification governs implementation: HTML forms and JSON endpoints share service functions; HTTP is used locally and HTTPS if publicly deployed. Results are available after voting or poll closure. The entire demographic breakdown is suppressed if any nonempty group has fewer than five votes.

### Technology Stack

The planned application uses:

- **Backend:** Python and Flask
- **Frontend:** HTML, CSS, Jinja2, and optional JavaScript
- **Database:** SQLite
- **Authentication:** Flask sessions and password hashing
- **Security:** CSRF protection, role-based access, and secure password storage
- **Testing:** Python unittest or pytest

The technology stack is planned for Spring 2027 implementation. Specific dependency versions will be selected and documented during development.

### Traceability Matrix

The matrix below follows the Week 9 technical specification and Assignment 10 test plan. A–C denotes all three individual test scenarios for the base ID. Status refers to design documentation, not executed tests.

| Req ID | Description | Design Component (D0/D1/D2) | Status | Test Case |
|---|---|---|---|---|
| REQ-01 | Admin publishes valid poll | C2/C3/C6 (D2 poll publishing) | Designed | TC-001A-C |
| REQ-02 | Three featured polls; UTC open/close | C3/C4 (D2 lifecycle) | Designed | TC-002A-C |
| REQ-03 | One vote per guest session | C2/C4/C6 (D1 vote transaction) | Designed | TC-003A-C |
| REQ-04 | Account access and account vote uniqueness | C2/C4/C6 (D2 account; D1 Vote) | Designed | TC-004A-C |
| REQ-05 | Correct gated aggregate results | C5/C6 (D1 results) | Designed | TC-005A-C |
| REQ-06 | Admin/history authorization | C2/C3/C5 (D2 role checks) | Designed | TC-006A-C |
| REQ-07 | Prediction after vote, before close | C4/C5/C6 (D1 prediction) | Designed | TC-007A-C |
| REQ-08 | Personal history and archive | C3/C5 (D2 pages and queries) | Designed | TC-008A-C |
| REQ-09 | Optional demographics; suppression | C2/C5/C6 (D1 suppression) | Designed | TC-009A-C |
| REQ-10 | Safe rejection and uncertain vote outcome | C1/C4/C6 (D2 error flow) | Designed | TC-010A-C |
| NFR-01 | 95th percentile local latency threshold | C1/C3/C5/C6 (D0 performance; D1 queries) | Planned | TC-011A-C |
| NFR-02 | Password, permission, and CSRF checks | C2/C6 (D2 access/security) | Designed | TC-012A-C |
| NFR-03 | Usability and keyboard success threshold | C1 (D2 accessible templates) | Planned | TC-013A-C |
| NFR-04 | Duplicate and failure reliability | C4/C6 (D1 transaction; D2 E14/E16) | Designed | TC-014A-C |
| CON-01 | Zero-cost project | C1–C6 (D0 layered monolith; D1 stack) | Designed | TC-015 |
| CON-02 | Ethical wording and gated results | C3/C5 (D2 publication; D1 results) | Designed | TC-016 |
| CON-03 | Data minimization and privacy | C2/C5/C6 (D1/D2 privacy rules) | Designed | TC-017 |
| CON-04 | Inclusive and accessible participation | C1/C3 (D2 UI/poll validation) | Designed | TC-018 |

All 10 functional requirements, 4 non-functional requirements and 4 constraints have design and test mappings. The 42 REQ/NFR scenarios and four constraint checks are represented. NFR-01 and NFR-03 thresholds remain pending approval; tests are planned for spring.

## 4. Project Tasks and Timeline

- [Task List](Planning/08_Tasklist.md)
- [Milestones, Timeline, and Effort Matrix](Planning/08_Assignment8_Plan.md)
- [Team Contract](Team/Team_Contract.md)

Hannah owns C1/C4/C5 and Aryan owns C2/C3/C6. Spring work begins with database and interface foundations, then accounts, polls, voting and results, followed by optional features, integration and testing. The plan reserves stabilization time.

## 5. ABET Concerns Essay

[Constraints Essay](Other_Design_Docs/03_Constraints_Essay.md) covers economic, ethical, security, and diversity and cultural constraints. The design prioritizes a zero-cost implementation, neutral poll wording, privacy and inclusive participation.

### Ethics and Responsible Use

The project's privacy, security, licensing, attribution, and AI-use decisions are documented in the [Ethics and Responsible-Use Statement](Ethics_Statement.md).

The statement addresses data collection and consent, retention and deletion, security protections, licensing obligations, third-party attribution, and responsible AI use.

### Third-Party Libraries and Attribution

The following libraries and tools are planned for implementation:

| Library or Tool | Source | License |
|---|---|---|
| Python | [Python Software Foundation](https://www.python.org/) | Python-2.0 |
| Flask | [Pallets](https://github.com/pallets/flask) | BSD-3-Clause |
| Jinja2 | [Pallets](https://github.com/pallets/jinja) | BSD-3-Clause |
| Werkzeug | [Pallets](https://github.com/pallets/werkzeug) | BSD-3-Clause |
| Flask-WTF | [Pallets](https://github.com/pallets-eco/flask-wtf) | BSD-3-Clause |
| SQLite | [SQLite Project](https://www.sqlite.org/) | Public domain |
| pytest (optional) | [pytest-dev](https://github.com/pytest-dev/pytest) | MIT |

No third-party datasets or adapted tutorial code have been identified in the current design documents. Original project diagrams and poll content are team-created. The presentation includes Nintendo Wii Everybody Votes Channel screenshots attributed to Nintendo.

The attribution list will be updated if additional libraries, datasets, assets, or external code are used during implementation.

### Project License

Everybody Votes uses the [MIT License](LICENSE) for the team's original project work. Third-party dependencies retain their respective licenses.

## 6. PPT Slideshow

- [PowerPoint presentation](Presentation/Everybody_Votes_Presentation.pptx)
- [Presentation PDF](Presentation/Everybody_Votes_Presentation.pdf)
- [Recorded presentation](Presentation/Everybody%20Votes%20Recorded%20Presentation.mp4)
- [Presentation Run Sheet](Presentation/Run_Sheet.md)

## 7. Self-Assessment Essays

- [Hannah Krzywkowski — Self-Assessment Essay](Team/Hannah-Krzywkowski-Self-Assessment.md)
- Aryan Balyan — public self-assessment pending.

## 8. Professional Biographies

- [Hannah Krzywkowski — Professional Biography](Team/Hannah-Krzywkowski-Professional-Biography.md)
- Aryan Balyan — biography pending.

## 9. Budget

The planned project budget is $0. No expenses have been incurred to date, and no donated items have been received. Required development tools and dependencies are free, and a local demonstration avoids hosting expenses.

## 10. Appendix

### Repository and References

- [Project repository](https://github.com/hannahkrzy/everybody-votes-project)
- [Commit history](https://github.com/hannahkrzy/everybody-votes-project/commits/main/)
- [Ethics statement and references](Ethics_Statement.md)
- [MIT License](LICENSE)
- Third-party library sources and licenses are listed in Section 5.

### Meeting Notes and Effort Evidence

- [Meeting Notes](Appendix/Meeting_Notes.md)
- [Contribution Evidence](Appendix/Contribution_Evidence.md)
- [Hannah Krzywkowski — Design Notebook](notebooks/krzywkowski_notebook.md)

| Team member | Recorded effort | Evidence |
|---|---:|---|
| Hannah Krzywkowski | 53 hours (retrospective estimate) | Reconstructed notebook, GitHub activity and project artifacts |
| Aryan Balyan | Pending confirmation | Notebook and contribution evidence pending |

### Spring 2027 Readiness

The project is currently in the design and planning phase for CS 5001 Senior Design I. Fall 2026 work includes project requirements, architecture, detailed design, planning, testing strategy, and responsible-use documentation. Implementation, integration, and testing are planned for CS 5002 in Spring 2027.

Guest voting under simultaneous requests, cookie loss and guest/account transitions remains a design uncertainty identified in Hannah's reflection. The planned response is to implement the core voting flow early and test duplicate requests, identity transitions and uncertain writes against a disposable database. Public hosting remains unconfirmed; the local Flask/SQLite demo is the zero-cost fallback.