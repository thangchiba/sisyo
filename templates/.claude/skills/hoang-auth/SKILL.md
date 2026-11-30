---
name: hoang-auth
description: >-
  The one sign-in flow every Hoang app uses with Hoang Auth (Keycloak realm `hoang`, https://auth.hoang.jp): what
  the app's own sign-in screen shows (Google, Apple, LINE, "Sign in with Hoang Account", "Create account"), how each
  button opens the shared Hoang Auth page (code flow + PKCE, kc_idp_hint, login_hint, prompt=create, ui_locales),
  what an app must never build itself (password fields, password grant, its own sign-up or reset mails, links to
  Keycloak's account pages), the app's account screen (change or set password, passkey, two-factor, recovery codes,
  link a provider, remove a credential, delete the account) through kc_action, server-side token checks, sign-out, and a test checklist.
  Use for any sign-in, sign-up, sign-out or account-settings work in a Hoang web app, game (Unity) or mobile app,
  and whenever someone says "Hoang Auth", "auth.hoang.jp", "đăng nhập", "đăng ký", "đổi mật khẩu", "liên kết tài
  khoản", "2FA", "passkey", "ログイン", "新規登録", "連携", "sign in with Google / LINE / Apple", "OIDC" or "Keycloak"
  for a Hoang app.
---

# Hoang Auth: the sign-in flow for every app

One person has **one Hoang Account**, shared by every Hoang app. Passwords, passkeys, two-factor, Google / Apple /
LINE, sign-up, password reset and email verification happen **only on the shared Hoang Auth page**. The app draws
its own screen with buttons, and every button opens that page. There is one place to fix bugs and one place to keep
secure, and no app ever handles a password.

## 1. The app's sign-in screen (the app's own design)

| Button | What it opens |
|---|---|
| Continue with Google | Hoang Auth with `kc_idp_hint=google`: straight on to Google |
| Continue with Apple | `kc_idp_hint=apple`. On iOS it is required as soon as any other social sign-in is offered (App Store guideline 4.8) |
| Continue with LINE | `kc_idp_hint=line` |
| Sign in with Hoang Account | The Hoang Auth sign-in page: email or username, then password or passkey. Optional: an email field in the app, sent as `login_hint` |
| Create account | The Hoang Auth sign-up page (`prompt=create`) |

- Offer only the providers Hoang Auth has turned on: today Google, Apple and LINE (Facebook is off). Use the same
  order as the Hoang Auth page: Google, Apple, LINE.
- The app has no password field and no sign-up form.
- After a provider button the person sees no Hoang Auth page, with two exceptions: someone who turned two-factor on
  gets a code step, and a first visit whose email already belongs to an account gets an "account already exists"
  page (the accounts are joined only after a link sent to that mailbox is clicked).
- The Hoang Auth page shows the app's name (the client's name) at the top, so people know where they are signing in.

## 2. Opening Hoang Auth (the authorize request)

```
GET https://auth.hoang.jp/realms/hoang/protocol/openid-connect/auth
  ?client_id=<the app's client>             one client per app (section 8)
  &response_type=code
  &scope=openid                             add "email profile" if the app shows them
  &redirect_uri=<exact registered URL>
  &code_challenge=<BASE64URL(SHA-256(verifier))>&code_challenge_method=S256    PKCE, required
  &state=<random, kept by the app>
  &nonce=<random, checked in the ID token>
  &ui_locales=<the app's language: vi | ja | en | ...>
  [&kc_idp_hint=google | apple | line]      provider buttons
  [&login_hint=<email typed in the app>]    an existing account opens at the password step; a new one at sign-up
  [&prompt=create]                          Create account
  [&prompt=login]                           ask for the password again (not for switching accounts: section 6)
  [&kc_action=<action>]                     the account screen, section 5
```

Where to open it:
- **Web**: a full-page redirect. No iframe (Hoang Auth refuses to be framed) and no popup. An app with a backend runs
  the code flow on the server; a single-page app uses keycloak-js or oidc-client-ts with PKCE.
- **Native, Unity, mobile**: the system browser (iOS `ASWebAuthenticationSession`, Android Custom Tabs). Never an
  embedded WebView: Google refuses sign-in there, and people cannot see that the page is really Hoang Auth's. The
  redirect goes back to the app's own scheme, for example `<bundle id>:/oauth2redirect`.

Callback: check that `state` is unchanged. On `error=...` (such as `access_denied`), show the app's sign-in screen
again. Otherwise exchange `code` together with the `code_verifier` at the token endpoint; a code works only once.
Discovery (all endpoints): `https://auth.hoang.jp/realms/hoang/.well-known/openid-configuration`.

## 3. What Hoang Auth already does (nothing for the app to build)

- Email or username first. An existing account goes to the password step (the provider buttons are there too); an
  unknown one goes to sign-up with what was typed filled in.
- Passkeys (browser autofill and a "sign in with passkey" button), and two-factor for people who turned it on:
  authenticator app, security key, recovery codes.
- Sign-up with email verification. Password rules: 8 to 128 characters, not the username.
- Forgot password by mail, without telling whether an account exists. Lockout after repeated wrong passwords.
- Asking to sign in again before account changes (password, passkey, two-factor, linking) when the last sign-in is
  older than 5 minutes.
- 29 languages, following `ui_locales`.
- Accounts are never merged by email without proof.

## 4. The app's server

- Verify the ID token: the signature (RS256, keys at `.../protocol/openid-connect/certs`), `iss` =
  `https://auth.hoang.jp/realms/hoang`, `aud` and `azp` = the app's client, `exp`, and `nonce`.
- Key people by `sub`. Never key them by email, and never merge accounts by email.
- Trust `email` only when `email_verified` is true. Accounts made with LINE (and others) may have no email at all,
  so the app must work with `sub` and a display name alone.
- Display name: `name` (or `given_name` / `family_name`). Accounts made through a provider have usernames like
  `google-<uuid>`, so never show `preferred_username` to people.
- Keep the app's own session. Do not store the providers' tokens.

## 5. The app's account screen

The app draws it. To show status (which providers are linked, whether there is a password, a passkey, two-factor),
the app's backend reads the account through Keycloak's Admin REST with a service-account client that the Hoang Auth
owner grants; the screen also works without status. Every action is a button that opens Hoang Auth: the same
authorize request as sign-in (section 2), plus `kc_action`.

| Button | `kc_action` | Credential type in the status |
|---|---|---|
| Change password / set a password | `UPDATE_PASSWORD` (it also gives a first password to an account made with Google, Apple or LINE) | `password` |
| Add a passkey | `webauthn-register-passwordless` | `webauthn-passwordless` |
| Turn on two-factor: authenticator app | `CONFIGURE_TOTP` | `otp` |
| Two-factor: security key | `webauthn-register` | `webauthn` |
| Recovery codes (offer them right after two-factor is turned on) | `CONFIGURE_RECOVERY_AUTHN_CODES` | `recovery-authn-codes` |
| Link Google / Apple / LINE | `idp_link:google`, `idp_link:apple`, `idp_link:line` | (a linked provider) |
| Remove a passkey or a two-factor method | `delete_credential:<credential id>` (Hoang Auth asks to confirm) | — |
| Delete my Hoang Account | `delete_account` (Hoang Auth warns that the account is every Hoang app's and asks to confirm) | — |

- The person comes back to `redirect_uri` with `code` and `kc_action_status=success`, `cancelled` or `error`.
  Exchange the code as after a sign-in (or drop it), show a one-line result, then reload the status.
- If the last sign-in is older than 5 minutes, Hoang Auth asks to sign in again first. The app does nothing for this.
- Never offer removing the password, and never remove the last way in. Unlinking a provider is done by the app's
  backend (Admin REST); there is no `kc_action` for it.
- Never link to Keycloak's own account pages (`/realms/hoang/account/...`): they look nothing like the apps.
- Deleting the Hoang Account (owner, 2026-11-30): the app first deletes its own data, then opens `kc_action=delete_account`.
  After the deletion Hoang Auth does **not** return to the app (no `kc_action_status`): it shows "account deleted" with a
  "Back to application" link to the client's **Base URL**. So every client needs a Base URL (section 8). A native app
  either uses its own scheme as the Base URL or closes the system browser itself. Cancel returns with
  `kc_action_status=cancelled`. The account is gone for every Hoang app; a later Google / Apple / LINE sign-in makes a
  new account (new `sub`).
- Two-factor is opt-in. Apps do not add re-authentication of their own before sensitive actions (owner decision,
  2026-11-25).

## 6. Sign-out

- `GET https://auth.hoang.jp/realms/hoang/protocol/openid-connect/logout?id_token_hint=<ID token>&post_logout_redirect_uri=<registered URL>&client_id=<client>`,
  then clear the app's own session. This ends the Hoang Auth session for every app in that browser.
- The sign-out request also works as one HTTPS call from the app or its server (the ID token as `id_token_hint`, no browser
  cookie needed): Hoang Auth ends that session on its side.
- **Another account, or a new one, while someone is signed in: sign out first** (the call above), then open the
  provider button, "Sign in with Hoang Account" or "Create account" as usual. Over a live session Keycloak 26.8 refuses
  another account's Google / Apple / LINE ("already authenticated as a different user ... sign out first"), and
  `prompt=create` makes the new account but does not sign it in. `prompt=login` alone only asks the same person again;
  switching from there needs "start over" on the page. (Checked by Hoang Auth's tests W01–W07, 2026-11-30.)
- After a Google / Apple / LINE sign-in the Hoang Auth session cookie lasts only as long as the browser session ("remember
  me" exists only on the password form). An app keeps its own session (or refresh token) and does not rely on that cookie;
  when it is gone the person sees the provider again (one tap), never a broken screen.

## 7. Never

- A password field or the password grant (`grant_type=password`). It fails for people with two-factor, passkeys
  cannot work there, and the app would hold everyone's Hoang password.
- A sign-up of the app's own that writes users into Keycloak, or the app's own reset-password or verification mails.
- The implicit flow, tokens in URLs, WebViews, iframes.
- Matching or merging accounts by email.
- Links to Keycloak's account pages.
- The legacy linking endpoint `/realms/hoang/broker/<alias>/link`, which Keycloak 27 removes. Use
  `kc_action=idp_link:<alias>`.

## 8. A client for a new app (ask the Hoang Auth owner)

Send the owner:
- the app's name as people should see it on the page (for example "Shipper Battle");
- the platform (web, iOS, Android, Unity);
- the exact redirect URIs (the web callback, the native `<bundle id>:/oauth2redirect`, the dev URLs);
- the post-logout redirect URIs;
- the Base URL: where "Back to application" leads from Hoang Auth's own pages (after deleting the account, error pages):
  the web home page, or the native app's scheme URL;
- whether a backend needs to read account status (a service account).

The owner creates a public client with only the standard flow, PKCE S256 and exact redirect URIs (no password
grant, no implicit flow). Its name is what the Hoang Auth page shows at the top.

## 9. Test checklist (each app, before release)

1. Google button: on to Google and back in the app. The second time, no Hoang Auth page at all.
2. Hoang Account button: the page shows the app's name. The email of an existing account goes to the password step;
   a new email goes to sign-up with the email filled in (`login_hint`).
3. Create account: sign-up, verification mail, the link, back in the app signed in.
4. Forgot password from the Hoang Auth page: mail, new password, back in the app.
5. Authenticator app turned on from the account screen: after signing out, the next sign-in asks the code (both
   with the password and with Google).
6. Passkey added: after signing out, sign in with the passkey and no password.
7. Link LINE: `kc_action_status=success`. Cancel: `cancelled`. A LINE account that belongs to someone else: Hoang
   Auth's error page.
8. Change password: works. Cancel: `cancelled`.
9. Sign out: back in the app, and signing in again shows the page.
10. Cancel at Google or close the system browser: the app shows its sign-in screen and does not crash.
11. The app in Japanese: the page is in Japanese (`ui_locales`).
12. Server: a tampered or expired ID token is refused, a wrong `nonce` is refused, and people are keyed by `sub`.
13. Delete account: the app's data first, then `kc_action=delete_account`; "Back to application" leads back into the app;
    signing in again with the same Google account makes a new account.
14. Switch account: signed in as A, sign out, then Google of B: B is signed in (never "already authenticated as a different
    user"). The same for Create account.

Hoang Auth has its own end-to-end suite for the shared page (sign-in, sign-up, passwords, passkeys, two-factor,
linking, sign-out, protocol security). An app tests its own side with this list.

## 10. Moving an existing app to this flow

- It has its own password form or sign-up (password grant, users created through the admin API): replace them with
  the buttons of section 1. Accounts stay the same (same `sub`).
- It opens Keycloak's account pages for linking or security: replace them with `kc_action` buttons (section 5).
- It links through `/broker/<alias>/link`: move to `kc_action=idp_link:<alias>` before Keycloak 27.
