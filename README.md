# REMIAN

REMIAN (Service Generation Context Management Engine) is an engine for systematically collecting, organizing, applying, and updating the context required to build services and solutions in agentic coding environments such as **Codex** and **Claude Code**.

Rather than being a simple document repository, REMIAN manages context in a format that agents can immediately use for real implementation work.

This project is specifically aimed at enabling the creation of sophisticated, complex enterprise service applications with high consistency, governance, and compliance.

---

## Why REMIAN

When teams try to generate services quickly, the biggest failure factors are typically:

- Not reflecting team/organizational engineering standards
- Breakdown of UI/UX style consistency
- Missing domain rules and policies
- Misinterpretation of data models and regulatory requirements
- Omitted authentication/security requirements

To reduce these issues, REMIAN turns context into reusable assets and provides them to agents in actionable units.

---

## Core Context Assets

Representative context assets managed by REMIAN include:

- Development Standards (coding conventions, architecture guides, test policies)
- UI Style Guide (design tokens, component rules, accessibility guidance)
- Domain Rule Set (business rules, state transition rules, validation rules)
- Policy (organizational policy, deployment policy, data retention policy)
- Data Model (entities, schema, relationships, event model)
- Regulation & Compliance (industry regulations, audit standards)
- Security & Authentication (authentication/authorization, secret management, security controls)

---

## Key Capabilities

1. **Context Ingestion**
   - Collect documents, policies, and rules in standardized formats
2. **Context Structuring**
   - Classify context from service-generation perspectives (domain/technology/policy/regulation)
3. **Context Retrieval for Agents**
   - Enable agents to load context precisely according to task context
4. **Context-aware Service Generation**
   - Generate initial service skeletons, components, and workflows based on context
5. **Context Lifecycle Update**
   - Track change history and manage versioning

---

## Operating Model: Tool + Skill

REMIAN can be used in two forms: **Tool** and **Skill**.

- **Tool**: An automation pipeline or executable command-based interface
- **Skill**: A task-rule/workflow package that agents can apply repeatedly

Context updates are also performed through Tool/Skill mechanisms,
so running services and context assets can remain continuously synchronized.

---

## Use Cases

### 1) Greenfield Service Bootstrap

- Input: Domain overview + organizational development standards + security policies
- Output: A generated service scaffold with standardized folder structure, baseline authentication architecture, shared components, and an initial data model

### 2) Regulated Domain Service (Finance/Healthcare/Public)

- Input: Regulatory documents + audit checklists + internal policies
- Output: A generated service with regulatory checklist coverage, auditable logging/tracing, and policy-driven access control

### 3) UI/Design System Consistent Product Line

- Input: Design-system tokens + UI component guidelines
- Output: Automated screen/component generation that maintains visual consistency across teams/products

### 4) Multi-team Standardization

- Input: Different development guides across teams
- Output: Consolidation into common standard context, then consistent code quality/structure during service generation

### 5) Continuous Context Update

- Input: Changes in policy/rules/security requirements
- Output: Impact analysis and incremental propagation into existing services through Tool/Skill-based updates

---

## Expected Outcomes

- Faster service generation
- Better quality and consistency
- Reduced regulatory/security risk
- Lower dependency on individual tacit knowledge
- Sustainable, context-centric service operations

---

## Vision

REMIAN's vision is to move agents beyond simply generating code and enable them to reliably generate
**services that internalize an organization's standards, rules, policies, and regulations**.
