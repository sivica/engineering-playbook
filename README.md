# Android Engineering Playbook

A practical, production-minded reference for Android engineers who want to build software that is easier to understand, maintain, test, measure, and evolve.

This repository is the first public component of **Project Atlas**: a long-term body of original Android engineering work built around clear reasoning, measurable quality, and professional integrity.

## Why this exists

Most Android resources explain APIs or present one preferred architecture. This playbook focuses on the engineering questions behind those choices:

- What problem are we solving?
- What constraints matter?
- Which alternatives were considered?
- What trade-offs are acceptable?
- How will we validate the result?
- How will the decision age over time?

The goal is not to prescribe one universal solution. The goal is to help engineers make better decisions in context.

## Current contents

- [Project constitution](PROJECT.md)
- [Engineering principles](docs/01-engineering-principles.md)
- [How we make decisions](docs/02-how-we-make-decisions.md)
- [ADR template](adr/ADR-000-template.md)
- [Design document template](templates/design-doc-template.md)
- [Article template](templates/article-template.md)
- [Case-study template](templates/case-study-template.md)

## Planned topics

Architecture, Kotlin, Jetpack Compose, Android TV, testing, performance, accessibility, networking, offline-first systems, security, observability, CI/CD, AI-assisted engineering, code review, and technical leadership.

## Project principles

1. Prefer simple solutions unless complexity is justified.
2. Explain why, not only what.
3. Measure before optimizing.
4. Test important behavior and risks.
5. Treat accessibility, reliability, privacy, and performance as product qualities.
6. Keep all published work original and independent of employer intellectual property.
7. Publish incrementally and improve through review.

## Status

Early foundation. The first milestone is to establish a consistent documentation and decision-making system before adding runnable Android examples.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions should be original, evidence-based, clearly written, and aligned with the project constitution.

## License

Code and documentation are available under the [MIT License](LICENSE), unless a file states otherwise.
