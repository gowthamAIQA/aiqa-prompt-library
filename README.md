# AIQA Prompt Library

[![Prompt Library](https://img.shields.io/badge/AIQA-Prompt%20Library-2563eb)](#)
[![Prompts](https://img.shields.io/badge/prompts-145%2B-16a34a)](#prompt-categories)
[![Markdown](https://img.shields.io/badge/content-Markdown-0f172a)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)](CONTRIBUTING.md)

A practical, open-source prompt collection for **Software Testing, AI Quality Engineering, GenAI evaluation and AI Agent validation**. The library helps QA professionals use AI across the Software Testing Life Cycle (STLC)—from requirements analysis and test design to automation, release readiness and production evaluation.

> Prompts are accelerators for engineering judgement, not substitutes for product requirements, domain expertise or execution evidence.

## Table of Contents

- [Vision and mission](#vision-and-mission)
- [Why this library?](#why-this-library)
- [Who should use it?](#who-should-use-it)
- [Prompt quality principles](#prompt-quality-principles)
- [Prompt categories](#prompt-categories)
- [Repository architecture](#repository-architecture)
- [How to use a prompt](#how-to-use-a-prompt)
- [Example prompt](#example-prompt)
- [Technology coverage](#technology-coverage)
- [Learning roadmap](#learning-roadmap)
- [Contributing](#contributing)
- [Future enhancements](#future-enhancements)
- [License and disclaimer](#license-and-disclaimer)

## Vision and mission

**Vision:** Make AI-assisted quality engineering practical, repeatable and accessible to QA professionals worldwide.

**Mission:** Curate reusable, evidence-driven prompts that improve test coverage, engineering productivity and the quality of AI-enabled systems.

## Why this library?

QA teams often start with broad prompts and receive generic outputs. This repository aims to improve that experience through:

- Consistent prompt structure and explicit input placeholders.
- Real-world workflows across manual, automation, API, data and performance testing.
- Dedicated LLM, RAG, AI agent and MCP testing coverage.
- Risk-based thinking, negative cases and security considerations.
- Expected output formats that can be reviewed, traced and converted into engineering artefacts.
- Clear limitations: prompts must not invent requirements or claim tests were executed.

## Who should use it?

Manual QA engineers, automation engineers, SDETs, API and performance testers, QA leads, AI Quality Engineers, GenAI testers, LLM evaluators, AI agent engineers, engineering managers and learners building practical QA skills.

## Prompt quality principles

Every prompt file follows a common structure: ID, title, category, difficulty, objective, real-world use case, required inputs, master prompt, expected output, example input/output, best practices and limitations.

All prompts should:
1. Treat supplied requirements and evidence as the source of truth.
2. Mark assumptions and unanswered questions explicitly.
3. Include risk-based, negative and boundary coverage.
4. Produce actionable, structured deliverables.
5. Protect secrets and personal data; use synthetic examples.
6. Avoid claiming execution, compliance or correctness without evidence.

## Prompt categories

| Area | Coverage |
|---|---|
| Manual Testing | Test cases, scenarios, defects, exploratory testing, BVA, equivalence partitions |
| Automation Testing | Selenium Java, Playwright TypeScript, Cypress, Appium, framework design, locators, flaky tests |
| API Testing | REST, Postman, Rest Assured, test data, contracts, microservices |
| Performance Testing | JMeter, k6, load models, performance analysis |
| SQL & Database | SQL, reconciliation, data validation, ETL, data quality |
| GenAI Testing | LLM factuality, hallucinations, prompt testing, RAG, embeddings, evaluation, guardrails |
| AI Agent Testing | Goal completion, tool calls, memory, multi-agent, MCP, safety, observability |
| AI Quality Engineering | Strategy, risk, data, metrics, release readiness |
| CI/CD & DevOps | Jenkins, GitHub Actions, Docker, pipeline automation |
| Interview Preparation | Manual, automation, API, Playwright, GenAI and agent testing |
| Real-World Projects | E-commerce, banking, healthcare, insurance and SaaS |

## Repository architecture

```text
AIQA-Prompt-Library/
├── README.md
├── CONTRIBUTING.md
├── LICENSE
├── CHANGELOG.md
├── ROADMAP.md
├── 01-Manual-Testing/
├── 02-Automation-Testing/
├── 03-API-Testing/
├── 04-Performance-Testing/
├── 05-SQL-and-Database-Testing/
├── 06-GenAI-Testing/
├── 07-AI-Agent-Testing/
├── 08-AI-Quality-Engineering/
├── 09-CICD-and-DevOps/
├── 10-QA-Interview-Preparation/
├── 11-Real-World-Projects/
└── templates/
```

Each category folder contains prompt files or a category README explaining its intended contribution scope. Browse folders by workflow, not by model vendor.

## How to use a prompt

1. Open the relevant category and select a Markdown prompt.
2. Read the required inputs and limitations.
3. Replace placeholders with approved, non-sensitive project information.
4. Include relevant acceptance criteria, API contracts, schemas, logs or examples.
5. Ask the AI to identify missing information before making assumptions.
6. Review the output with a QA/domain owner.
7. Convert useful outputs into test artefacts and validate them in the target environment.

**Do not paste production credentials, access tokens, personal data or confidential customer records into an unapproved AI tool.**

## Example prompt

A shortened illustration; use the full prompt file for complete instructions.

```text
Act as a Senior QA Engineer. Convert the supplied acceptance criteria
into risk-ranked test cases.

Rules:
- Do not invent requirements or expected behavior.
- Cover positive, negative, boundary and authorization paths.
- Map every test to a requirement.
- List ambiguities as open questions.

Output:
Case ID | Requirement | Preconditions | Test Data | Steps |
Expected Result | Priority | Test Type
```

## Technology coverage

**UI automation:** Selenium, Java, TestNG, Maven, Playwright, TypeScript, Cypress, Appium  
**API and integration:** REST, Postman, Rest Assured, OpenAPI, contract testing, microservices  
**Performance:** JMeter, k6, workload modelling, latency and throughput analysis  
**Data:** SQL, relational databases, ETL, reconciliation and data quality  
**AI quality:** LLM evaluation, prompt regression, RAG retrieval/grounding, embeddings, guardrails  
**Agents and protocols:** tool calling, memory, multi-agent workflows, MCP, authorization and observability  
**Delivery:** Jenkins, GitHub Actions, Docker and CI/CD quality gates

Technology examples are illustrative. Verify compatibility against the versions used in your project.

## Learning roadmap

1. **QA foundations:** requirements analysis, test design, defect reporting and risk-based testing.
2. **Automation engineering:** framework architecture, stable locators, synchronization, API/UI integration and CI.
3. **Data and non-functional quality:** SQL validation, ETL, load modelling and observability.
4. **GenAI testing:** prompt behavior, factuality, hallucination, safety and regression evaluation.
5. **RAG quality:** retrieval metrics, chunking, embedding evaluation, grounding and citation checks.
6. **Agent quality:** goal completion, tool correctness, memory, approvals, failure recovery and MCP.
7. **Quality leadership:** AI test strategy, governance, metrics and release readiness.

## Contributing

Contributions are welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), use the [prompt template](templates/prompt-template.md), check for duplicates and include realistic synthetic examples. Open an issue for substantial new categories or proposed structural changes.

## Future enhancements

- AIQA Prompt Generator and interactive prompt playground.
- AI test-case and test-strategy generation workflows.
- Agent evaluation harness with trace and tool-call scoring.
- Prompt versioning, benchmark datasets and regression reports.
- Community-contributed prompts, review labels and curated collections.
- AIQA web platform with search, tagging and team workspaces.

## License and disclaimer

Released under the [MIT License](LICENSE). Prompts are provided “as is” for educational and professional productivity use. Review generated content before use. This repository does not guarantee software correctness, regulatory compliance, security or suitability for a particular system. You remain responsible for validating outputs, protecting data and following your organization’s policies.
