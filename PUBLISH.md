# Publish @zepalang/sdk 0.3.0 — Smith steps

Status 2026-12-31: 0.2.0 is published on npm as `@zepalang/sdk`
(account `zepa-lang`, org `zepalang`); repo main is 0.3.0, pending
publish. Reuse the existing token/secret setup from the 0.2.0 publish
if still valid (steps 1–2 below are for a fresh/expired token). 2FA
was not enabled at first publish (npm offers security-key/passkey
only, no authenticator QR; Smith chose publish first, 2FA later).
Tests 12/12 (fake binary); real-`zepa`-binary integration test not done.

## Smith steps (token — only he can do these; never send token in chat)
1. npmjs.com signed in as `zepa-lang` → avatar → Access Tokens →
   Generate New Token → Granular Access Token:
   - Name: `zepa-sdk-js publish`
   - Expiration: short (e.g. 30 days)
   - Packages and scopes: `@zepalang` — Read and write (publish)
   - Organizations: `zepalang` if asked
   - Generate, copy token once.
2. GitHub repo ZepaLang-Dev/zepa-sdk-js → Settings → Secrets and
   variables → Actions → New repository secret:
   - Name: `NPM_TOKEN`
   - Value: paste token there only (never chat, never repo files).
3. Tell Muse "token ရပြီ" — Muse uploads this tree (incl.
   `.github/workflows/publish.yml`) to ZepaLang-Dev/zepa-sdk-js via
   Browser, then runs Actions → "Publish to npm" → Run workflow.
   Workflow runs `npm test` first, then
   `npm publish --access public` with `NPM_TOKEN`.
4. After publish: verify https://www.npmjs.com/package/@zepalang/sdk,
   `npm install @zepalang/sdk` smoke test, tag v0.3.0 in repo.
5. Later: enable 2FA (security key / fingerprint passkey), save
   recovery codes in password manager; long-term switch to npm
   Trusted Publisher (OIDC) for this repo/workflow and delete token.

Notes: scoped packages default restricted — publishConfig.access=public
+ `--access public` fix that. Version 0.3.0 is permanent once
published. If publish fails with 403/OTP, enable 2FA first and use a
token with "bypass 2FA" only if npm offers it for granular tokens.
