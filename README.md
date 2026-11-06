# Expanded MLOps GitHub Wiki source

This package contains the expanded Wiki pages, including the Google whitepaper inspiration, technical details for all seven phases, evidence, platform comparisons, production patterns, limitations, FAQ and test catalogue.

## Publish to GitHub Wiki

1. Open the repository's **Wiki** tab and enable/create it.
2. Select **Clone this wiki** and copy its Git URL.
3. Clone the Wiki repository.
4. Copy all `.md` files from this package into the clone.
5. Commit and push.

```bash
git clone <WIKI_GIT_URL> mlops-wiki
cp /path/to/MLOps-pipeline-design-wiki-expanded/*.md mlops-wiki/
cd mlops-wiki
git add .
git commit -m "Expand MLOps Wiki with technical phase documentation"
git push
```

The Wiki is a separate Git repository. It is not GitHub Pages and is not published by pushing Markdown files to the source repository's normal branch.

## Before publishing

- Upload the companion PDF and LaTeX source ZIP to `docs/` or a GitHub Release.
- Update the two report links on `Research Report and References.md` to the actual URLs.
- Check current workflow files and CLI options before adding exact commands.
- Revalidate run IDs and metrics when new workflow runs supersede this evidence.
