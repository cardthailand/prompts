# AGENTS.md

## Cursor Cloud specific instructions

- This repository is **documentation-only**. It currently contains a single file, `README.md`, which is a Thai-language collection of front-end AI benchmark prompts (plain HTML/CSS/JavaScript challenges). There is no application source code, no dependency manifest (`package.json`, `requirements.txt`, etc.), no build system, and no services to run.
- Because there is nothing to compile or serve as a product, there is no lint/test/build/run command in the repo. The update script is intentionally a near no-op; do not add dependency installs unless a real manifest is introduced.
- The prompts explicitly forbid frameworks/libraries (no Bootstrap, Tailwind, etc.), so any generated projects described here would be vanilla HTML/CSS/JS with no build step.
- To preview the documentation as rendered HTML (useful for reviewing the prompts), you can render the markdown without adding repo dependencies, e.g.:
  - `npx --yes marked -i README.md -o /tmp/preview/body.html` then wrap it in an HTML shell and serve with `python3 -m http.server` from that directory.
- Node.js (`v22`), npm, and Python 3.12 are available on the VM by default.
