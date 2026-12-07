# Maintaining tic-tools

- Preserve the original interface, data and access rules. Database namespace: `/tic-tools` in `mismith`; Firebase project `firebase-mismith`.
- Archive Hosting site: `mismith-tic-tools`. Deploy only Hosting with `npx -y firebase-tools@15.38.1 deploy --project firebase-mismith --config firebase.archive.json --only hosting`.
- The original compiled site is tracked under `dist/`; source is in `src/`. Preserve both. The archive deployment uses this compiled site; no dependency installation is needed.
- Keep `robots.txt` and `X-Robots-Tag: noindex, nofollow` in the archive deployment.
- Never commit private database exports or credentials. Do not change shared database rules or other applications.
- Facebook login uses SDK 8.10.1 popup sign-in; retain the content version on `bundle.js` after changing the compiled file. Keep the source and preserved bundle in sync.
