# Working on ErrorProof Maths

ErrorProof Maths helps A-Level Maths, Further Maths and TMUA students track papers,
learn from mistakes and create revision worksheets.

## Before editing

- Inspect the current Git branch and working tree with `git status --short --branch`.
  Check task scope and preserve existing work. Resolve branch or file conflicts with the user before editing affected files.
- Preserve existing functionality. Make small, focused, maintainable changes.
  Avoid unrelated refactoring and unnecessary dependencies. Get approval before migrating frameworks.
- Never commit, push, merge or deploy without explicit permission.
- Never modify production data, database schemas or security policies without explicit approval.

## Architecture and conventions

- `index.html` contains the HTML, CSS and vanilla JavaScript. Follow nearby indentation,
  use descriptive camelCase functions, and reuse the existing render, save and validation helpers.
  Keep DOM IDs and event handlers consistent. Escape untrusted text with `esc()` in HTML templates
  or use `textContent` for plain text.
- Tailwind CSS is precompiled in `index.html`. Verify that the required styles exist
  before relying on a new utility class. Adding a class name alone generates no CSS.
- Treat the configured Supabase project as production unless explicitly verified
  otherwise. Localhost does not guarantee database isolation. Never use real
  student data for development testing.
- Preserve guest access without login or AI. Keep browser storage keys, legacy migrations,
  backup formats and existing records backward compatible. Keep guest and account data separate.
- Signed-in users rely on Supabase Auth, database records and private question photos.
  Keep browser configuration in `supabase-config.js` limited to public client settings.
  Preserve database access controls and account boundaries.
- `api/generate.js` implements the Vercel serverless endpoint for Gemini. Preserve
  authentication, usage checks, response validation and the browser's request and response formats.
  Keep privileged calls on the server.
- Never expose secret credentials in code, documentation, logs, browser output or chat.
  Treat student records, photos, backups, session tokens and signed URLs as private.
  Use synthetic examples and isolated development services for testing.
- Preserve MathJax rendering after dynamic updates and in print, including TeX escaping.
  Check Chart.js views and narrow mobile layouts. Keep forms labelled, controls keyboard accessible,
  focus visible and feedback understandable without relying on colour alone.

## Verification and handoff

- Read the README for local testing limits. Choose checks that cover the change.
  For frontend changes, check affected guest flows, refresh persistence, mobile layout and keyboard use.
  For cloud or AI changes, use development accounts and verify error paths and data isolation.
- For documentation or configuration changes, check referenced paths and settings against source.
  Review Git status and the diff, including new files. Do not report unrun checks as passing.
- Explain changes in beginner-friendly language. Report what was tested, what remains
  unverified and any risks or assumptions that matter to the user.
