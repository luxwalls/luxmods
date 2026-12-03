# LuxMods — Engineering Upgrade (Phase 1)

Fixes the weaknesses flagged in the repo audit (12/F):
- [x] No package manifest / lockfile → `package.json` added
- [x] No linter configuration → ESLint (flat config) + Prettier added
- [ ] Split inline CSS/JS out of `index.html` → **follow-up PR** (done carefully, not rushed)
- [ ] CI pipeline → next phase
- [ ] Env/secret management → next phase

## How to use locally

```bash
npm install
npm run lint
npm run format
```

## Safety note

The big `index.html` (48KB, inline CSS/JS) is untouched in this PR. Splitting it will be done in a separate, carefully reviewed PR so the live site is never broken.
