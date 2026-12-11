# Contributing

Thank you for helping improve AIQA Prompt Library.

## Contribution workflow

1. Search the repository for an existing prompt before creating a new one.
2. Open an issue for a major category, naming or structural proposal.
3. Create a focused branch and add a Markdown prompt under the closest category.
4. Follow `templates/prompt-template.md` and use a unique prompt ID.
5. Include realistic synthetic example input and an illustrative output.
6. Validate Markdown links, headings, code fences and placeholders.
7. Submit a pull request describing the QA problem solved and how you checked for duplication.

## Prompt acceptance criteria

- Solves a specific, recognizable QA engineering task.
- Has explicit objective, audience, inputs and expected output structure.
- Includes context-specific instructions rather than generic “test thoroughly” language.
- Covers meaningful negative, boundary, security or resilience cases where relevant.
- Does not invent product requirements, schemas, test outcomes or benchmark results.
- Separates facts, assumptions, recommendations and open questions.
- Uses synthetic data and contains no credentials, secrets or personal information.
- Documents limitations and human review requirements.

## Naming and metadata

Use lowercase kebab-case filenames, descriptive titles and unique IDs. Keep one primary task per prompt. Prefer updating an existing prompt over adding a near-duplicate.

## Pull request checklist

- [ ] Prompt follows the standard template.
- [ ] Example is synthetic and reproducible.
- [ ] Expected output format is explicit.
- [ ] Assumptions and missing inputs are handled.
- [ ] No secrets, private data or unsupported claims are included.
- [ ] Markdown and links are checked.
- [ ] README/category index updated if needed.

## Code of conduct

Be respectful, constructive and inclusive. Critique ideas and artefacts, not people. Do not submit confidential employer/customer material.
