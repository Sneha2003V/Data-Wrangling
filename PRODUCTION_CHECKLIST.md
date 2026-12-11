# Production checklist

Marks: [x] done here, [ ] still to do here, N/A with the reason, OWNER = needs the owner's own action.

This repo is one notebook (cleaning and charting smart-city sensor data), not an app that runs for users, so most of the list doesn't apply.

## 1. Code and tests
- [x] CI on every push and pull request: `.github/workflows/ci.yml` runs the notebook from top to bottom
- [x] Smoke test: the same run; it fails if any cell fails
- [ ] Cells 10 and 16 fail on pandas 2 (`df.drop(columns=[...], axis=1)`). CI uses pandas 1.5 for now. Fix: delete
      `, axis=1` from both lines
- N/A Unit and regression tests: one exploratory notebook
- [ ] Dependency audit: there is no `requirements.txt` with versions, so there is nothing fixed to audit. Add one
- [x] Secret scan in CI: `.github/workflows/security.yml` runs gitleaks on every push and every Monday
- N/A Logging: a notebook
- [x] README: what it does, how the code is laid out, how to run it, tech used

## 2. APIs and web apps, 3. LLM apps, 4. Deploys
- N/A: no server, no model API, not deployed
