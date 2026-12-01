# pnpm-v6-packagemanager-fix-test

One small pnpm project with an **older lock file format** (`lockfileVersion: '6.0'`), for seeing which pnpm a
dependency-fixing tool runs. Its `package.json` names the team's pnpm: `"packageManager": "pnpm@8.15.9"`.

**Intentionally vulnerable. Do not use it for anything else.**

`pnpm-lock.yaml` was written by **pnpm 8.15.9** and passes `pnpm install --frozen-lockfile` there. pnpm 9 and 10 write
`lockfileVersion: '9.0'`, and pnpm 8 cannot install a `'9.0'` lock. `index.js` uses `minimist`, `mkdirp` and
`lodash.template`.

| Dependency | `package.json` | Locked | Vulnerability | Fixed in |
|---|---|---|---|---|
| `minimist` | `"^1.2.5"` | 1.2.5 | CVE-2021-44906, critical | 1.2.6 |
| `lodash` | `"4.17.20"` (exact pin) | 4.17.20 | CVE-2021-23337, high | 4.17.21 |
| `mkdirp` | `"0.5.1"` | 0.5.1, with its own `minimist` 0.0.8 | CVE-2021-44906 through that transitive copy | `mkdirp` ≥ 0.5.6 |

## What to look at in a fix

- The first line of `pnpm-lock.yaml`: does it stay `lockfileVersion: '6.0'` (the fix ran pnpm 8), or become
  `'9.0'` (it ran pnpm 9 or 10)? Staying `'6.0'` here but not in the other repo means the tool follows the `packageManager` line.
- Compare with [hk19810/pnpm-v6-fix-test](https://github.com/hk19810/pnpm-v6-fix-test), the same project with one difference: the
  `packageManager` line in `package.json`.
- Does the result still pass on the project's own pnpm:

```sh
npx pnpm@8.15.9 install --frozen-lockfile --ignore-scripts
node index.js --name test --dir out
```
