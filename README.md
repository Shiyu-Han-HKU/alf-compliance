# ALF Compliance

Public static browser build for an HKU MSMK7026 course project. This is an unofficial product prototype for classroom demonstration and is not regulatory advice or a product-release approval system.

Open the site at <https://shiyu-han-hku.github.io/alf-compliance/>. Use the in-app **Download Sample Files** links to obtain the relevant workbook, ZIP package or packaging-label image, then import it through the normal workflow. The `downloads/` folder contains the same user-facing demo files.

## Updating the published site

From the development repository, run `npm test` and `npm run build`, replace the contents of this repository with the new `dist/` output, refresh the allowlisted files in `downloads/`, review `git diff --stat` and `git status`, then commit and push `main`.

The public repository intentionally excludes source code, tests, Electron files, internal documents, development history and local paths.

Developed as an academic project for HKU MSMK7026.
