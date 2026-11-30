# Catalog accessibility

We aim to make it possible to find a tool, understand its review status and
compare adoption guidance using text. This statement covers the repository's
README, generated indexes and record pages, and maintained decision guides.
Linked tools, vendor documentation and GitHub's own interface have separate
maintainers.

## Reading the catalog

- To read one record at a time, open the [category index](docs/categories/README.md),
  choose a category and navigate by tool heading. Each record includes its
  status, guidance on when to use it and links to supporting resources.
- For a list of tools with short summaries, start with the
  [lifecycle index](docs/lifecycle/README.md) and choose a stage.
- The [role index](docs/roles/README.md) leads to comparison tables. Some are
  long or wide. Use the category pages to read individual records without moving
  between table columns.
- The [catalog build overview](README.md#how-the-catalog-is-built) describes the
  review and generation sequence in text alongside the diagram.

## Evaluation and known limitations

The November 29, 2026 source review covered Markdown heading levels on all 30
generated category pages, the README diagram and badges, and a sample decision
guide. The generator test checks the category, section and tool heading order.
Run `python -m pytest tests/test_generation.py` and
`python -m scripts.generate_docs --check` to reproduce the repository checks.

In a local Windows test, Edge 158 rendered the Markdown with Marked 17.0.5.
Using Tab and Enter, the test followed the category index link, opened the
foundations category and reached the first tool's official-site link.

Resource links such as “Official site” recur across tool records. Navigate to
the tool heading first to establish which record a link belongs to. Screen
reader announcements, keyboard focus, zoom and contrast on GitHub still need
manual evaluation.

## Reporting a barrier

Use the [documentation issue form](https://github.com/goozcena-gnl/devops-tools-catalog/issues/new?template=documentation.yml).
Include the page or heading, what you tried to do, what happened and what you
expected. If helpful, add the browser, reading tool or input method you used.
The page location and the obstacle are enough to start a report. Keep personal
details out of the issue. For sensitive information, follow the
[private security reporting process](SECURITY.md).

## Keeping this statement current

When navigation, generation or reporting changes, review the affected reading
path and update this statement with the checks performed and any remaining
barriers. The [documentation contribution guidelines](CONTRIBUTING.md#editing-documentation-for-accessibility)
apply to human and automated contributions.
