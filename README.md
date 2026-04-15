# useful-skills

Open-source Codex skills for code learning, source-level explanation, and practical development workflows.

This repository currently includes one teaching-focused skill designed to turn unfamiliar code into structured, beginner-friendly learning material without losing technical accuracy.

## Included Skills

### `analyze-code-indetail`

Transforms real source files into high-signal study material for learners who need more than a surface-level walkthrough.

Core behavior:

- Explains code in execution order rather than mechanically moving top to bottom.
- Encourages inspection of related definitions, callers, and consumers before explaining a symbol.
- Favors inline, statement-adjacent comments that clarify what a line does, what values represent, why they exist, and how their results are used later.
- Optimizes for beginner-friendly clarity while preserving exact program behavior.

### Typical Triggers

This skill is a strong fit for requests such as:

- Explaining an unfamiliar repository in a way a beginner can realistically follow.
- Adding learning-oriented inline comments to an existing source file without changing logic.
- Breaking down each important variable, helper call, return value, and data transformation in context.
- Turning a production file into a study version for onboarding, mentoring, or self-study.
- Teaching a project by following its real execution path across entry points, helpers, configs, and consumers.

## Repository Layout

```text
useful-skills/
  README.md
  analyze-code-indetail/
    SKILL.md
    agents/
      openai.yaml
```

## Usage

You can use this repository in either of the following ways:

1. Copy a skill directory into your local Codex skills directory.
2. Reference the `SKILL.md` file directly and adapt the workflow to your own environment.

## Notes

These skills are designed for teaching-heavy, collaboration-heavy workflows, especially when learning unfamiliar projects from real source files instead of isolated snippets.

## License

This repository is distributed under the MIT License. See [`LICENSE`](./LICENSE) for details.
