# Preview the documentation locally

The site uses a MkDocs-compatible `mkdocs.yml` configuration and the [Zensical](https://zensical.org/) documentation builder with the [Catppuccin Zensical theme](https://pypi.org/project/catppuccin-zensical/).

## Prerequisite

Install [uv](https://docs.astral.sh/uv/).

## Start the local preview

From the repository root, run:

```bash
uv run --with zensical --with catppuccin-zensical zensical serve
```

Open the local address printed by the command. The server rebuilds the site as you edit Markdown files in `docs/`.

## Build the site

```bash
uv run --with zensical --with catppuccin-zensical zensical build
```

The generated site is written to `site/`.

These commands use an ephemeral uv environment, so they do not require adding documentation dependencies to the project's own Python environment.
