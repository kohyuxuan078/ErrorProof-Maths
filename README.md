# ErrorProof Maths

ErrorProof Maths helps A-Level Maths, Further Maths and TMUA students record exam
results, revisit mistakes and prepare printable revision material.

## What the code supports

- Track past papers and review progress in dashboard charts.
- Save mistakes with question photos, notes and corrections. Mark mistakes as fixed.
- Select mistakes for printable worksheets and export or import JSON backups.
- Work as a guest in one browser or sign in for cloud storage.
- Request AI image analysis, practice questions and revision summaries when signed in.

These features and connections are visible in the source. The live deployment,
database permissions, service availability and end-to-end behaviour are unverified.

## Architecture

The browser runs a single HTML page with embedded CSS and vanilla JavaScript.
It loads Chart.js, MathJax 3 and Supabase JS 2 from jsDelivr. Startup calls
`setUpWelcome()` and `restoreSession()`.

```text
Browser (index.html)
  ├── Guest records ────────────> Browser localStorage
  ├── Accounts and records ─────> Supabase Auth, Database and Storage
  └── POST /api/generate ───────> api/generate.js
                                   ├── Supabase usage checks
                                   └── Google Gemini
```

The server function handles AI requests. Ordinary cloud saves go directly from
the browser to Supabase. The file layout suggests Vercel hosting. The actual
hosting project and runtime settings must be verified separately.

## Repository map

| Path | Purpose |
| --- | --- |
| `index.html` | Interface, styles, browser logic and startup |
| `supabase-config.js` | Browser-visible Supabase configuration |
| `api/generate.js` | AI request handler and usage accounting |
| `.env.example` | Empty server configuration template |
| `.gitignore` | Local files excluded from normal Git tracking |
| `AGENTS.md` | Shared development instructions |
| `CLAUDE.md` | Imports the shared instructions for Claude Code |
| `README.md` | Setup, testing and maintenance guide |

## Local preview on macOS

Use Terminal with Python 3 and a modern browser. The frontend has no build step.
Internet access is needed for the external libraries.

> [!WARNING]
> **Localhost can affect production data.** The existing `supabase-config.js`
> appears to point to production. This is unverified, so treat it as live.
> The browser can contact Supabase even during session restoration.
> Verify an isolated development target before opening the app. Start in a fresh
> browser profile with **guest mode and fictional data**.
>
> Python's static server cannot execute Vercel serverless functions.
> Never place secret files in a directory exposed by a static HTTP server.
> Before serving this folder, check for hidden credentials and student backups.
> Git ignore rules do not restrict HTTP access.

From the repository root, run the following command.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [localhost on port 8000](http://localhost:8000/) and choose guest mode.
Stop the server with **Control+C**. Use the same browser and address to revisit
guest records. Clearing site data can erase them.

AI is unavailable in this static preview, even with environment variables set.

## Cloud and AI setup

### Browser and Supabase

The browser reads `window.APEX_CONFIG.supabaseUrl` and
`window.APEX_CONFIG.supabaseKey` from `supabase-config.js`. Only use a browser-safe
publishable or anonymous key here. Never use a privileged server key.

The source expects the following resources in the development project.

- Supabase Auth with suitable local email confirmation and password recovery redirects.
- Tables named `papers`, `mistakes`, `reviews` and `contact_messages`.
- Private storage bucket `question-photos` with account-specific access.
- Database functions `start_ai_use` and `finish_ai_use` for AI usage tracking.

The repository does not include database migrations or policy definitions.
Confirm the schema and Row Level Security rules with the project maintainer.
These rules determine which rows each user can read or change.

### Server settings

Configure the following in the development server's environment. Use the same
development Supabase project as the browser. Keep `.env.example` empty of values.

| Name | Required by the AI handler | Purpose |
| --- | --- | --- |
| `GEMINI_API_KEY` | Yes | Authorize Gemini calls |
| `SUPABASE_URL` | Yes | Locate the Supabase project |
| `SUPABASE_SECRET_KEY` | Yes | Access privileged server operations |
| `GEMINI_SHEET_MODEL` | Optional | Override the model for requests other than image scans |

Set these values in the verified development project's **Development** environment
in Vercel. [Vercel's environment variable guide](https://vercel.com/docs/environment-variables)
explains that `vercel dev` loads those values into memory automatically.
You can skip `vercel env pull`, which writes values to disk. Server variables
do not override the browser settings in `supabase-config.js`.

**Suggested full local setup, unverified here.** With Node.js, Vercel CLI and an
isolated development project already configured, run `vercel dev` from the
repository root and open the address it prints. Confirm the project target before
linking or accepting any setup prompts. AI needs a signed-in development user,
working database functions and Gemini access. Requests may consume quota.
See the [Vercel development server guide](https://vercel.com/docs/cli/dev).

## Testing

There is no package manifest, automated test suite or repository-defined build
command. Use disposable data for these manual checks and record actual results.

1. Add a guest paper and mistake. Refresh and check both records and dashboard totals.
2. Try an invalid score. Check validation, mark a mistake fixed and test delete and undo.
3. Preview a worksheet with equations and check print layout, keyboard navigation
   and a narrow mobile viewport.
4. Export a backup and restore it in a disposable guest profile. Compare records.
   **Import replaces existing data.** A failed cloud import may leave partial changes.
5. In an isolated development project only, check sign-in, sign-out, photo access
   and account separation with two test users. Check AI success and error handling
   with synthetic material.

## Git workflow

Suggested workflow unless the maintainer specifies a different process.

1. Run `git status --short --branch` before editing. Confirm the intended branch
   and account for existing changes.
2. Use a focused branch such as `chore/project-setup` for repository maintenance.
   Confirm the base branch with the maintainer.
3. Review `git diff`, inspect new files separately and run relevant checks.
4. Share the scope, test results and outstanding risks for review. Obtain permission
   before committing, pushing, merging or deploying.

## Deployment and limitations

- Confirm the hosting project, production branch, deployment triggers and runtime
  before publishing. A push may trigger deployment depending on hosting settings.
- Verify that static assets and the server function share the expected origin,
  that server secrets stay private and that authentication redirects match the target.
- The repository alone cannot recreate the cloud backend. Verify permissions,
  backups and recovery in development before a release.
- External library versions are not fully pinned. Guest data is browser-specific.
  Cloud startup loads all record pages and requests temporary photo links, which
  may slow down large accounts.
