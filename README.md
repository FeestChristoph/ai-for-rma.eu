# ai-for-rma.eu

Source for [ai-for-rma.eu](https://ai-for-rma.eu): recipes for giving research management and administration tasks to AI agents, with skill briefs that an agent can turn into a version for your own institution.

The site is adapted from [aiforscientists.eu](https://aiforscientists.eu), which covers the same approach for scientists.
Examples carried over from there are labelled as coming from research groups.
Each recipe links to the practices it follows on [aiforscience.eu](https://aiforscience.eu), a living record of best practices for agentic AI in science.

## Development

```sh
uv sync
uv run mkdocs serve          # preview at http://127.0.0.1:8000
uv run mkdocs build --strict # run before every PR
```

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/).
Recipe pages are in `docs/recipes/NN-slug.md`, skill briefs in `docs/skills/<name>.md`.
Page structure, frontmatter and writing rules are in [CLAUDE.md](CLAUDE.md).

## Contributing

What to contribute and through which route: [ai-for-rma.eu/about/contribute](https://ai-for-rma.eu/about/contribute/).
How to work in this repository: [CONTRIBUTING.md](CONTRIBUTING.md).
Everyone taking part is covered by the [code of conduct](CODE_OF_CONDUCT.md).

## Editors

- Christoph Feest (Helmholtz AI, Helmholtz Munich)

## License

Site configuration and code: [MIT](LICENSE).
Written content under `docs/`, including skill briefs: [CC-BY-4.0](LICENSE-CONTENT).
