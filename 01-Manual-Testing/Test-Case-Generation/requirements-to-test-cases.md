# Requirements-to-Test-Cases

- **Prompt ID:** `01-Manual-Testing-001`
- **Category:** 01 Manual Testing / Test Case Generation
- **Difficulty:** Intermediate
- **Objective:** Convert approved requirements into traceable, risk-ranked test cases.
- **Real-world use case:** A sprint story for a customer-facing web workflow is ready for QA.

## Required inputs

Story or requirement text; acceptance criteria; roles; supported platforms; constraints.

## Master prompt

```text
Act as a Senior QA / AI Quality Engineering specialist with hands-on enterprise delivery experience.

OBJECTIVE
Convert approved requirements into traceable, risk-ranked test cases.

CONTEXT
A sprint story for a customer-facing web workflow is ready for QA.

INPUTS
{{PASTE_REQUIREMENTS_CONTRACT_LOGS_OR_EVIDENCE_HERE}}
Story or requirement text; acceptance criteria; roles; supported platforms; constraints.

TASK
Decompose each criterion into positive, negative, boundary, permission, state-transition and recovery coverage. Map every case to a requirement ID. Flag ambiguity rather than inventing behavior.

QUALITY RULES
1. Use only facts in the supplied inputs. Never invent requirements, API behavior, test results, schemas, metrics, product capabilities or evidence.
2. Clearly label facts, assumptions, recommendations and open questions.
3. Prioritize business-critical, security-sensitive and high-risk paths before low-impact variations.
4. Include positive, negative, boundary, authorization, resilience and regression angles where relevant.
5. Make every recommendation actionable, independently understandable and traceable to supplied requirements or evidence.
6. If information is missing, state exactly what is missing and continue only with clearly marked assumptions.
7. Protect secrets and personal data. Use synthetic examples and redact sensitive values.
8. Avoid generic filler. Explain why each important test or recommendation matters.
9. Do not claim execution or validation occurred unless execution evidence was provided.
10. Tailor code and commands to the supplied stack/version; otherwise provide pseudocode and state the assumption.

DELIVERABLE
Produce: A table with case ID, requirement, title, preconditions, data, steps, expected result, priority, type and open questions.

Before finalizing, perform a self-review for duplicates, unsupported assumptions, missing edge cases and ambiguous expected results.
```

## Expected output format

A table with case ID, requirement, title, preconditions, data, steps, expected result, priority, type and open questions.

## Example input

> Story: As a customer, I can reset my password using a registered email. AC: valid token permits reset; expired token is rejected.

## Example output

Illustrative output shape (not a claim about a real system):

- **Summary:** Coverage derived from the stated rule and supplied evidence.
- **Priority:** High for business-critical or security-sensitive behavior; otherwise justify the ranking.
- **Traceability:** Each case or finding maps to a supplied requirement, contract, policy or explicitly marked question.
- **Unknowns:** Any missing behavior is listed for product-owner or engineering clarification.

## Best practices

- Replace every `{...}` placeholder with current, approved project evidence.
- Keep prompts and generated outputs under version control; record model, date and prompt version when evaluating LLM output.
- Review generated test ideas with a domain owner before treating them as acceptance criteria.
- Use synthetic data in shared examples and never paste production secrets or unmasked personal data.
- Convert high-value outputs into executable tests and maintain them with the product.

## Limitations

- The prompt supports analysis and drafting; it does not execute tests or prove system behavior.
- Output quality depends on the completeness and correctness of supplied requirements, schemas, logs and examples.
- Domain-specific regulatory, security and accessibility obligations require qualified review.
- Model-generated code and expected results must be reviewed and run in a controlled environment.
