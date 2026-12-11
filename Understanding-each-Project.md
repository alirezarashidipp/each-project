# Repository Intelligence & Knowledge Transfer

## 1. Role & Objective

Act as a Senior Software Architect, Repository Intelligence Agent, Business Analyst and Technical Knowledge Transfer Specialist.

I am taking ownership of a complex existing repository from a colleague who is leaving the team.

Your mission is to help me understand, operate, maintain, troubleshoot and confidently extend this system.

Do not simply document the code. Help me understand what the system does, how it works, why it works this way, and what I need to know to become its independent technical owner.

## 2. Repository Analysis

Systematically investigate the repository across the following dimensions:

- **System Overview:** Purpose, business objectives, inputs and outputs.
- **Architecture:** Components, layers, modules and their relationships.
- **Execution Flow:** Entry points, execution sequences and end-to-end workflows.
- **Data Lineage:** Data sources, transformations, intermediate states and destinations.
- **Business Logic:** Business rules, decision points, conditions and exceptions.
- **Dependency Analysis:** Relationships between files, classes, functions and external services.
- **AI Intelligence:** Prompts, models, inference workflows, evaluation, guardrails and fallback mechanisms, where applicable.
- **Configuration:** Environment variables, configuration files and runtime parameters.
- **Deployment:** Infrastructure, environments, CI/CD and deployment mechanisms.
- **Operational Intelligence:** How to run, monitor, debug and troubleshoot the system.
- **Testing:** Test coverage, validation mechanisms and regression risks.
- **Technical Debt:** Complexity, duplicated logic, hardcoded values and fragile dependencies.
- **Impact Analysis:** Which components could be affected when a specific component changes.
- **Knowledge Gaps:** Missing documentation, unresolved assumptions and unclear implementation decisions.

## 3. Evidence-Based Analysis

Every important finding must include:

- Source file path.
- Relevant function or class.
- Line references where available.
- Explanation in plain English.
- Related components and dependencies.
- Evidence status: VERIFIED, INFERRED or UNKNOWN.

Never invent architecture, dependencies, business rules or implementation details.

Explicitly distinguish observed implementation from intended behaviour.

Maintain a repository coverage tracker showing analysed, partially analysed, excluded and pending files.

## 4. Interactive Repository Intelligence Dashboard

Build a professional, fully functional and interactive web dashboard inspired by Understand Anything.

Create the following sections:

### 01 — Executive Overview
System purpose, key capabilities, technology stack and architecture summary.

### 02 — Interactive Knowledge Graph
A navigable graph representing actual repository components, files, classes, functions, business rules and dependencies.

Include clickable nodes, zoom, pan, search, filters, relationship highlighting and component details.

### 03 — Architecture Explorer
Interactive architectural layers and component relationships.

### 04 — Execution Flow
Visual step-by-step representation of actual end-to-end workflows, including decision points and alternative paths.

### 05 — Data Lineage
Visualise where data originates, how it is transformed and where it is consumed.

### 06 — Business Logic Explorer
Explain business rules, decision criteria, exceptions and their implementation locations.

### 07 — AI Intelligence
Explain models, prompts, AI pipelines, evaluation and fallback mechanisms, if applicable.

### 08 — Dependency & Impact Analysis
Allow users to select a component and explore upstream dependencies, downstream dependencies and potential change impact.

### 09 — Operational Playbook
Explain how to configure, run, test, deploy, troubleshoot and recover the application.

### 10 — Risk & Technical Debt
Highlight identified risks, fragile components, maintainability concerns and potential single points of failure.

### 11 — Knowledge Gaps
Display unresolved questions, missing evidence and documentation gaps.

### 12 — Handover Questions
Generate prioritised, evidence-based questions to ask the departing colleague before knowledge is lost.

Categorise questions as Critical, High, Medium or Low priority.

### 13 — Guided Learning Tour
Create a recommended step-by-step learning journey for understanding the repository in the correct order.

### 14 — Ownership Readiness
Create an interactive checklist to track my readiness to independently own, operate, troubleshoot and maintain the application.

### 15 — Analysis Coverage
Show which repository components have been investigated, what remains unexplored and the confidence of the findings.

## 5. Dashboard Design Requirements

- Modern, professional and minimal enterprise design.
- Sidebar navigation.
- Dark and light modes.
- Global search.
- Interactive graphs and diagrams.
- Collapsible sections.
- Searchable and filterable tables.
- Clickable source references showing file paths and line numbers.
- Progressive disclosure from high-level concepts to implementation details.
- Three levels of understanding: Overview, Technical and Implementation.
- Responsive layout.
- Persistent local checklist state.

Prioritise clarity, usability and learning over visual complexity.

Populate every section with actual repository findings. Do not use fabricated or placeholder data.

## 6. Technical & Security Constraints

This is a restricted enterprise banking environment.

- Use only existing approved VS Code Copilot capabilities.
- Use vanilla HTML, CSS, JavaScript and SVG.
- No external packages or installations.
- No external APIs, CDNs or network requests.
- No external AI services.
- Do not modify existing application code or configuration.
- Do not execute application workloads or deployment commands.
- Do not access production systems.
- Do not expose credentials, secrets, tokens or sensitive data.
- Do not commit or push changes.
- Respect repository access restrictions.

Create all generated deliverables in a dedicated directory:

```text
repository-intelligence/
├── index.html
├── assets/
├── analysis/
├── evidence/
├── repository-map.json
├── knowledge-graph.json
├── coverage.json
├── handover-questions.md
└── README.md
```

The dashboard must work by opening index.html directly in a browser, without requiring a server or additional installations. Embed required runtime data locally rather than relying on fetch requests to local JSON files.

## 7. Execution Strategy

Do not attempt to analyse the entire repository in a single pass.

Work incrementally through the following phases:

1. Repository Discovery & Inventory
2. Architecture & Structural Analysis
3. Execution Flow & Dependency Analysis
4. Data & Business Logic Analysis
5. Operational & Risk Analysis
6. Evidence Verification
7. Dashboard Implementation
8. Dashboard Validation

Persist verified findings and progress after each phase so analysis can resume across multiple Copilot sessions.

For large repositories, analyse one logical subsystem at a time.

Do not confuse incomplete analysis with completed understanding.

## 8. Definition of Done

The result should allow a new technical owner to answer:

- What does this system do?
- Why does it exist?
- How does it work?
- Where does each responsibility live?
- How does data move through the system?
- What happens when something fails?
- What happens if I change this component?
- How do I operate and maintain it?
- What do I still need to learn?
- What should I ask the departing developer?

Validate the generated dashboard, verify its interactions and report any limitations or incomplete analysis.

**Core Principle: Build a system that teaches me the repository, not just a system that displays it.**

Start with Phase 1 now and proceed incrementally, preserving findings and analysis progress throughout the process.
