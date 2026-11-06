# MLOps Pipeline Design — GitHub Wiki source

This directory contains Markdown pages ready to publish to the repository Wiki.

## Publish

1. Open the source repository on GitHub.
2. Open the **Wiki** tab and enable/create the Wiki if prompted.
3. Use **Clone this wiki** to copy its Git URL.
4. Clone that Wiki repository locally.
5. Copy these `.md` files into the Wiki clone.
6. Commit and push.

```bash
git clone <WIKI_GIT_URL> mlops-wiki
cp /path/to/MLOps-pipeline-design-wiki/*.md mlops-wiki/
cd mlops-wiki
git add .
git commit -m "Add structured MLOps project wiki"
git push
```

The Wiki is backed by a separate Git repository. It is distinct from GitHub Pages (`.github.io`) and from the source repository's normal files.

## Before publishing

- Confirm intended readers have Wiki access.
- Upload the companion PDF and LaTeX ZIP as repository files or release assets, then update `Documentation-and-References.md`.
- Verify workflow names and CLI commands against the current repository before adding exact commands.
- Refresh run IDs and metrics if newer workflow runs supersede this evidence.
