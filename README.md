# Lua Master AI Workspace (online starter)

## What it does
- Android-friendly web interface served by a Node backend.
- Uploads source and approved template only after explicit consent.
- Calls an OpenAI-compatible Chat Completions endpoint from the server.
- Keeps API key on the server, never in browser JavaScript.
- Saves the approved template in browser IndexedDB.
- Produces a structured AI report: candidate login components, gameplay/shared/security classifications, dependencies, integration points, risks, review plan and validation checklist.
- Does not persist uploaded source files on the backend.
- Does not automatically rewrite or export modified Lua source.

## Run locally
Requires Node.js 18+.
1. Extract this folder.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Put your provider key in `AI_API_KEY` in `.env` (never in `public/index.html`).
5. Set `AI_BASE_URL` and `AI_MODEL` for your provider.
6. Run `npm start`.
7. Open `http://localhost:3000` in a browser.

## Deploy online
Deploy to a Node.js host that supports environment variables and HTTPS. Configure:
- `AI_API_KEY` as a secret environment variable
- `AI_BASE_URL` as the provider's OpenAI-compatible API base URL
- `AI_MODEL` as a model available to your account
Do not commit `.env`. Use HTTPS and consider authentication before exposing the service publicly.

## Important limitations
This is an online AI-assisted analysis starter, not a completed autonomous migration system. It does not yet include a Lua-dialect-specific parser, AST graph engine, sandboxed runtime validation, or automatic code transformation. AI findings can be wrong and must be reviewed. The model is instructed not to provide transformations that weaken authentication, authorization, licensing, anti-cheat, integrity checks or access controls. Large files may exceed provider context limits; chunking and cross-chunk symbol indexing are future work.
