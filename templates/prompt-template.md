# [Prompt Title]

- **Prompt ID:** `CATEGORY-000`
- **Category:** [Category]
- **Difficulty:** Beginner / Intermediate / Advanced
- **Objective:** [Specific outcome]
- **Real-world use case:** [Concrete project situation]

## Required inputs

- [Input 1]
- [Input 2]
- [Constraints / versions / policies]

## Master prompt

```text
Act as a [specific QA role].

OBJECTIVE
[What the prompt must achieve.]

CONTEXT
[Realistic application and workflow context.]

INPUTS
{{PASTE_APPROVED_PROJECT_EVIDENCE_HERE}}

TASK
[Detailed, ordered instructions.]

QUALITY RULES
- Do not invent requirements, schemas, results or evidence.
- Separate facts, assumptions, recommendations and open questions.
- Include risk-based positive, negative, boundary and security coverage where relevant.
- Use synthetic data and protect secrets/PII.
- State limitations and do not claim execution without evidence.

DELIVERABLE
[Exact output schema, table columns, code requirements or report sections.]
```

## Expected output format

[Define exact sections, fields, ordering and level of detail.]

## Example input

[Use a small synthetic example.]

## Example output

[Show a representative output structure; label illustrative values.]

## Best practices

- [How to supply context]
- [How to validate output]
- [How to maintain/version the prompt]

## Limitations

- [What the prompt cannot verify or execute]
- [Dependencies on supplied evidence]
- [Required human review]
