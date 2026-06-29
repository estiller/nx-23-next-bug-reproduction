# `@nx/next` v23 — production build crashes: `Cannot find module './deprecation'`

Minimal reproduction of a regression in `@nx/next@23.0.1`.

The `@nx/next:build` executor generates a self-contained `.nx-helpers/`
folder in the production output so the bundle no longer depends on `@nx/next`
at runtime. In v23, `.nx-helpers/compose-plugins.js` gained a top-level
`require("./deprecation")`, but the executor (`createNextConfigFile`) was never
updated to emit a `deprecation.js` sibling. Loading the compiled config in the
production output therefore throws:

```
Error: Cannot find module './deprecation'
Require stack:
- .../dist/.nx-helpers/compose-plugins.js
```

## Affected versions

- `@nx/next@23.0.1` (still present on `master` at time of writing).

## Setup

This workspace was generated vanilla (see the first commit) with:

```sh
npx create-nx-workspace@23.0.1 nx-next-vanilla --preset=next --appName=web \
  --style=css --nextAppDir=true --e2eTestRunner=none --nxCloud=skip \
  --packageManager=pnpm
```

The second commit applies the two minimal changes needed to exercise the
`@nx/next:build` executor (the inferred `@nx/next/plugin` build runs `next build`
directly and does not call `createNextConfigFile`):

1. `apps/web/next.config.js` — import `composePlugins` / `withNx` from `@nx/next`
   (so the config is rewritten to load `./.nx-helpers/compiled.js`).
2. `apps/web/project.json` — add an explicit `build` target using the
   `@nx/next:build` executor with an `outputPath` distinct from the source.

## Reproduce

```sh
pnpm install
pnpm nx build web --skip-nx-cache

# .nx-helpers is missing deprecation.js, even though compose-plugins.js requires it:
ls apps/web/dist/.nx-helpers
#   compiled.js  compose-plugins.js  with-nx.js
grep deprecation apps/web/dist/.nx-helpers/compose-plugins.js
#   const deprecation_1 = require("./deprecation");

# Loading the compiled config the way the production server does crashes:
node -e "require('./apps/web/dist/.nx-helpers/compose-plugins.js')"
#   Error: Cannot find module './deprecation'
#   Require stack:
#   - .../apps/web/dist/.nx-helpers/compose-plugins.js
```

## Expected

`pnpm nx build web` should produce a `.nx-helpers/` folder that loads without a
missing-module error — i.e. `deprecation.js` (or a stub providing
`warnComposePluginsDeprecation`) should be emitted alongside `compose-plugins.js`.
