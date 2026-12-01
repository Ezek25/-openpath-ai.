# OpenPath AI

**Making essential knowledge and opportunities easier to access.**

OpenPath AI is an early-stage, open-source project concept for helping people discover educational and career opportunities, understand complex documents, and find reliable, locally relevant information.

## The problem

People can miss scholarships, grants, jobs, public services, and other opportunities because information is fragmented, difficult to understand, or hard to access on low-bandwidth connections.

## Proposed MVP

- **Opportunity discovery:** searchable listings for scholarships, grants, internships, and jobs.
- **Document simplification:** plain-language explanations of uploaded documents.
- **Guided assistant:** answers grounded in trusted sources, with links and clear uncertainty.
- **Accessibility:** responsive design, low-bandwidth pages, and a foundation for multilingual support.

## Current status

**Concept / starter repository.** This repository is a project foundation, not evidence of a deployed product or existing user traction. Features, data sources, and impact metrics will be validated during development and pilot testing.

## Initial development roadmap

1. Validate the highest-priority user needs with students and community organisations.
2. Build a responsive opportunity directory using curated, attributable sources.
3. Add document summarisation with privacy safeguards and clear limitations.
4. Add source-grounded question answering and multilingual evaluation.
5. Pilot with a small group, measure task completion and answer quality, then iterate.

## Principles

- Cite sources and show when information was last checked.
- Never guarantee eligibility, selection, legal outcomes, or medical outcomes.
- Do not present AI-generated information as professional advice.
- Minimise personal data collection; obtain consent before processing documents.
- Make errors reportable and provide a way to correct listings.

## Suggested initial stack

- Next.js + TypeScript
- Tailwind CSS
- PostgreSQL
- A server-side AI integration (API keys must remain on the server)
- Source metadata and review dates for opportunity listings

The stack is a proposal and may change as the MVP is validated.

## Contributing

Contributions are welcome once the project structure and contribution process are established. Please open an issue to discuss a feature or report a problem before submitting a large change.

## License

MIT. See [LICENSE](LICENSE).
