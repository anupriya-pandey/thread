# Deploy Thread to Vercel

## Preferred — GitHub integration

1. Open [vercel.com/new](https://vercel.com/new) and import **`anupriya-pandey/thread`**.
2. Framework: **Other** or leave auto-detect. This app is a **Next.js static export** (`output: "export"` → `out/`).
3. `vercel.json` sets `outputDirectory` to `out` (and `framework: null`) so leftover Vite/`dist` settings do not break the build.
4. No environment variables required for the fixture MVP.
5. Production URL will be something like `https://thread.vercel.app` (or the project slug Vercel assigns).

## CLI

```bash
npm i -g vercel
vercel login
vercel link   # select/create project for anupriya-pandey/thread
vercel --prod
```

Non-interactive:

```bash
vercel --prod --token "$VERCEL_TOKEN"
```

## Notes

- Thread never auto-sends messages; drafts are copy-only.
- Source extracted from Mot-à-Mot branch tip `99764bc` into this dedicated repo.
