# Opencode Google AI Search Plugin

> **Fork mantido** deste [projeto original](https://github.com/IgorWarzocha/Opencode-Google-AI-Search-Plugin), atualizado para as versões atuais do Opencode e corrigido contra o bloqueio automatizado do Google.

An Opencode plugin that exposes a native tool (`google_ai_search_plus`) for querying Google AI Mode (aka Google SGE). It uses Playwright to load the AI panel directly and converts the full response into markdown with Turndown so the output renders just like the built-in `webfetch` tool.

## Why this fork?

The original plugin was built against an older Opencode plugin API and stopped working after several major changes. This fork fixes:

- **Updated plugin API** — now uses the current `tool()` API and exports the plugin as `server`/default, compatible with modern Opencode.
- **Build fixes** — adds `rootDir` to `tsconfig.json` and `@types/turndown`.
- **Google CAPTCHA/blocking workaround** — keeps a **persistent browser profile** so Google trusts the session and you usually only need to solve the CAPTCHA once instead of being blocked forever.
- **`playwright` pinned** to a known-good version in `peerDependencies`.

## Features

- Direct navigation to Google AI Mode with stealth browser headers.
- Waits for the progressive response to stabilise before extraction.
- Captures headings, lists, tables, and sources from the AI panel.
- Converts the response to markdown to avoid truncated tool output.
- Provides rich metadata (response time, source count, table presence) for the assistant model.

## Installation

1. Clone or download this repository.
2. Install dependencies and build the plugin:

   ```bash
   npm install
   npm run build
   ```

   > Playwright is declared as a peer dependency. Install it (and Chromium) in the same project that will host the plugin:
   >
   > ```bash
   > npm install playwright
   > npx playwright install chromium
   > ```

3. Add the plugin to Opencode using the built file:

   ```json
   {
     "plugin": [
       "file:///absolute/path/to/Opencode-Google-AI-Search-Plugin/dist/index.js"
     ]
   }
   ```

   > Use absolute paths starting with `file:///` instead of relative paths to avoid module resolution issues.

4. Restart Opencode. The new tool (`google_ai_search_plus`) will appear in the tool list.

## Usage

Once the plugin is loaded, call the tool from any Opencode session:

```text
google_ai_search_plus "What is the difference between TypeScript and JavaScript?"
```

Parameters:

| Name     | Type    | Description                                                       |
|----------|---------|-------------------------------------------------------------------|
| `query`  | string  | Question or topic to submit to Google AI Mode.                    |
| `timeout`| number  | Optional timeout in seconds (default 30, max 120).                |
| `followUp` | boolean | Treats the query as part of the same conversation (session reuse). |

The tool returns a markdown-formatted answer plus metadata about the response, including source count and whether a comparison table was detected.

## Google CAPTCHA / blocking

Google throttles automated traffic and may show a CAPTCHA (`/sorry/` page). This fork handles it differently from the original:

- A **persistent browser profile** is kept in the plugin folder (`browser-profile/`). Once a session is trusted (e.g. you solve the CAPTCHA once), the cookies are saved and subsequent searches run headless without being blocked.
- The plugin still runs **headless by default** (`HEADLESS = true` in `src/index.ts`).

If you start getting "CAPTCHA not solved" errors, solve it once:

1. Set `HEADLESS = false` in `src/index.ts`.
2. Rebuild (`npm run build`) and run one search — a visible browser window opens for you to complete the challenge.
3. Once it succeeds, set `HEADLESS = true` back and rebuild.

> Tip: Using a clean residential/VPS IP that Google hasn't flagged drastically reduces how often this happens.

## Notes

- Formatting mirrors the built-in `webfetch` tool so Opencode renders the full AI answer without summarising it.
- You can customise the tool ID by editing `src/index.ts` before publishing.

## Development

- `npm run build` compiles TypeScript to the `dist/` folder (ESM output with type declarations).
- `npm run clean` removes the build artefacts.

## License

MIT