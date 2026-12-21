# knip: `--production` drops files that a development script names with a glob

`src/main.ts` is the only production entry. It imports `src/emails/welcome.ts`, which imports `button` from `src/components/button.ts`.

The development script `dev` runs `node --watch src/emails/*.ts`. Since knip 6.45.0, that glob excludes `src/emails/welcome.ts` from the `--production` analysis, even though the production entry imports it. Its import of `button` is lost, so `button` is reported as an unused export.

```sh
pnpm install
pnpm knip       # knip 6.57.0: reports `button` as an unused export
pnpm knip:good  # knip 6.44.2: no issues
```

Expected: no issues in both versions, since every export is reachable from the production entry.

Removing the `dev` script, or renaming `src/emails` so the glob no longer matches, makes the report go away.
