# PAI Atom (`@pai/atom`)

Design tokens, visual specification (`DESIGN.md`), and the Sovereign Constellation `@pai/design-system` workspace package for the **PAI Universe**.

## Workspace Contents

| Path | Description |
|---|---|
| [`DESIGN.md`](./DESIGN.md) | Google `design.md` token specification (brand colors `#00FF41`, `#7C3AED`, `#00A36C`, dark surfaces `#0A0A0C` / `#121216`, typography, radii, spacing) |
| [`packages/pai-design-system/`](./packages/pai-design-system/) | `@pai/design-system` Style Dictionary configuration, `unified-design-system.ts`, surface helpers (`apply-*.ts`), and Vitest token tests (`test/tokens.test.ts`) |
| [`package.json`](./package.json) | Root workspace configuration (`npm` workspaces `packages/*`) |

## Scripts (`package.json`)

```bash
npm install
npm run build         # TypeScript build (`tsc`)
npm run build:tokens  # Build @pai/design-system Style Dictionary tokens
npm run lint:design   # Lint DESIGN.md with @google/design.md
```

Run design-system unit tests inside `packages/pai-design-system`:

```bash
npm test -w @pai/design-system
```

## Related Repositories

- [`pai-list/pai-skills`](https://github.com/pai-list/pai-skills) — Skills registry and worker
- [`pai-list/pai-agent-kit`](https://github.com/pai-list/pai-agent-kit) — Agent runtime & validator packages

## License

MIT — see [`LICENSE`](./LICENSE). Part of [PAI Universe (`pai-list`)](https://github.com/pai-list).
