# Business Analysis Toolkit

![Analytics Dashboard](./assets/hero-analytics.jpg)
<sub>Photo by [Luke Chesser](https://unsplash.com/@lukechesser) on [Unsplash](https://unsplash.com)</sub>

A collection of lightweight, offline-first diagnostic and analysis tools for consultants and business analysts. Each tool is designed to be portable, self-contained, and operable without logins, cloud dependencies, or complex infrastructure.

## Design Principles

- **Portable**: Single-file tools that run in any modern browser
- **Offline-first**: No backend required; data persists locally
- **Consultant-owned**: No vendor lock-in or third-party data exposure
- **Judgment-supporting**: Tools sharpen analysis, they don't replace thinking

## Tools

| Tool | Description | Location |
|------|-------------|----------|
| **SDLC Diagnostic** | Guided interview tool for assessing software delivery lifecycle health, surfacing constraints, contradictions, and open unknowns | [sdlc-diagnostic-tool/](./sdlc-diagnostic-tool/) |

## Getting Started

Each tool lives in its own directory with a dedicated README containing usage instructions. To use a tool:

1. Navigate to the tool's directory
2. Open the HTML file in a modern browser (Chrome, Edge, Firefox, Safari)
3. Follow the tool-specific README for detailed guidance

## Contributing New Tools

New tools should follow the established patterns:

1. Create a directory named `{tool-name}-tool/`
2. Include a single-file HTML application
3. Add a README.md with usage instructions
4. Include a `docs/` subdirectory for architecture and design documentation
5. Ensure WCAG 2.1 AA accessibility compliance
6. Design for mobile responsiveness

## License

Internal use only unless otherwise specified.
