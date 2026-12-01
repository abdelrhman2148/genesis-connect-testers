# Genesis Connect — your terminal only

Local clone: `d:\GitHub\genesis-connect-testers`  
Template: [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers)  
App under test: **website** `https://connect-staging.genesiscreations.co` (not a native build).

**Never** paste Claude tokens or results private keys into Cursor chat.  
**Never** push these steps to `main` / `develop` of `Genesis-Creations/genesis-connect`.

---

## 0. Fix GitHub CLI (this machine’s `gh` token was invalid)

```powershell
gh auth refresh -h github.com
gh auth status
```

## 1. Create the public testers repo and push this clone

```powershell
cd d:\GitHub\genesis-connect-testers
git remote rename origin upstream
git checkout -b connect-web
git add briefs/connect-phone.md personas.json YOUR-TERMINAL.md
git status
git commit -m "Add Genesis Connect phone-web brief and persona goals (pre-auth staging)."

# Public repo under your user or org (pick one):
gh repo create genesis-connect-testers --public --source=. --remote=origin --push
# Or: gh repo create Genesis-Creations/genesis-connect-testers --public --source=. --remote=origin --push

git push -u origin connect-web
```

If you prefer a clean template create instead:

```powershell
gh repo create genesis-connect-testers --public --template pierridotite/mobile-agent-testers --clone
# then copy briefs/connect-phone.md + personas.json edits from this folder
```

## 2. Setup — Claude secret (required; do this in your terminal only)

Keys + `ARTIFACT_PASSPHRASE` + `results_public.pem` are already on
`abdelrhman2148/genesis-connect-testers`. Agents still need a Claude credential:

```powershell
cd d:\GitHub\genesis-connect-testers
gh repo set-default abdelrhman2148/genesis-connect-testers
claude setup-token
# then paste the token into THIS prompt only (never into Cursor chat):
gh secret set CLAUDE_CODE_OAUTH_TOKEN -R abdelrhman2148/genesis-connect-testers
# or: gh secret set ANTHROPIC_API_KEY -R abdelrhman2148/genesis-connect-testers
```

## 3. Demo once (Tiny Todo, planted bugs)

```powershell
gh workflow run agent-testers.yml
gh run list --workflow=agent-testers.yml --limit 5
bash scripts/collect.sh <run-id>
# Read runs/<run-id>/SUMMARY.md and open screenshots before trusting findings
```

## 4. Connect web run (android/ios = none, batch ≤ 4 first)

**Scope:** Phase A pre-auth only (Entra wall). Brief: `briefs/connect-phone.md`.

```powershell
gh workflow run agent-testers.yml `
  -f android_personas=none `
  -f ios_personas=none `
  -f web_personas=tom,amelie `
  -f web_url=https://connect-staging.genesiscreations.co `
  -f brief=briefs/connect-phone.md

# After green/red finish:
bash scripts/collect.sh <run-id>
```

Grow to `tom,amelie,lena,arjun` (still ≤ 10). Keep `android_personas=none` and `ios_personas=none`.

## 5. Triage

1. `runs/<id>/SUMMARY.md`
2. Open PNGs for every blocker/major before filing tickets
3. Note usage-limit warnings from `collect.sh`
4. Confirmed issues → tickets with persona id + screenshot numbers

## Phase B later

When you have **staging Entra test users** (created outside Cursor), extend the brief with
how agents should sign in — never put passwords in git or chat; use a secret the workflow
already documents, or a short-lived instruction you type only into the Actions UI if the
template supports it. Until then stay on Phase A.
