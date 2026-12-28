# Keycloak retirement rehearsal · 2026-12-23

**Decision — hold production retirement.** Local operation and a return to mixed mode worked. The follow-up below resolves the Flutter restore blocker and verifies cookie attributes behind a TLS proxy. Qualify the actual realm, devices and deployment before retiring the provider.

## Follow-up · HTTPS and fresh restore

The original findings below describe the first rehearsal. Items 1 and 3 under disaster recovery are now resolved. The English and German backup screens explain the separate credential archive and key custody. The settings text now matches the operator and MFA requirements.

1. Started a clean local installation without Keycloak. Served a Flutter release build through the app Caddyfile, Caddyfile.local and a separate Caddy TLS terminator on a loopback-only test domain. Used Mailpit to bootstrap an administrator and invite a user. Configured the administrator's subject as operator. Registered a virtual passkey and created one electricity meter.
2. Downloaded the application ZIP in Flutter, stopped the API and exported the encrypted authentication archive with a separate wrapping key. Ran auth-restore first in preview and then with confirmation on a new database. Started the API using the recovered key, original operator subject and unchanged HTTPS origin. Confirmed zero memberships and zero events before importing application data.
3. Signed in with password and TOTP as the ordinary user. No backup control appeared. The operator signed in with password and the restored passkey. With zero workspaces, **Backup and restore** opened directly from Home. Selected the ZIP in Flutter. The replacement button stayed disabled until the RESTORE confirmation. No manual operator API calls were needed.
4. Both sessions returned 401 after replacement. Both users authenticated again with their respective factors and original subjects. Both saw the same meter. Operator and member saw six and four navigation tabs respectively. Ordered row fingerprints matched for both memberships and all five events. This small fixture had no readings or photos.
5. Chrome reported a secure context. Both __Host- cookies (flow and session) had Secure, HttpOnly, SameSite=Lax and Path=/. JavaScript saw no cookies. Chrome returned no applicable cookies for the equivalent HTTP URL. The readiness check returned 200 with certificate verification enabled against the isolated certificate. Chrome used a test-only public key exception scoped to that certificate. Public CA trust, renewal, external ingress and physical devices were outside the test.

Flutter release build and static analysis passed. All 172 Flutter tests passed, including operator and non-operator navigation without workspaces.

## Test boundary

Issue 11 working trees based on meterya ca7fb01, API 87cb57c and app bd35031 included uncommitted pilot changes. These revisions alone cannot reproduce the build. Pin the reviewed image digests before repeating for release.

The test used a freshly built Linux Go API, PostgreSQL 18 with migrations 1–14, Flutter web release build with local web resources, Caddy on loopback HTTP, Mailpit and stock Keycloak 26.8.0 in development mode. Chrome used four isolated Playwright contexts, English Flutter semantics and virtual CTAP2 USB authenticators with user verification. Actions used Flutter controls and Keycloak pages. Automation read enrollment seeds and recovery codes from browser responses, generated TOTP locally and read test messages from Mailpit. Session assertions used the browser context's GET /api/v1/me. Visual transcription, physical devices, production TLS and SMTP delivery remain unverified.

The disposable realm used the template without its custom theme and factor selection extension. A separate proof client required password and WebAuthn with basic, profile, email and acr scopes. Both users had already registered a passkey through Keycloak before migration. This simplified fixture exercises the successful path only. **Do not deploy this fixture.** Follow the guarded flow in the [API runbook](https://github.com/roman-kiefer/meterya-api#migrate-multiple-keycloak-users).

## Repeatable sequence and observations

1. Use a disposable network and empty database. Seed two workspaces and the memberships below. Preserve the origin, subject identifiers, operator and runtime key. With API replicas stopped, run `meterya auth-migration -action begin -confirm` using bridge configuration. Both accounts started pending.
2. In separate profiles sign in, register the Keycloak factor and select **Profile → Local sign-in (pilot) → Verify Keycloak account**. Both users had to enter a fresh password and use a registered passkey despite existing sessions. Set a local password, confirm TOTP and perform a separate login. Check `meterya auth-migration` for two verified accounts, no open invitations and readiness.
3. Stop the API, run `meterya auth-migration -action cutover -confirm`, stop Keycloak and start local mode without OIDC variables. Both sessions returned 401. Both users signed in again. Run the local checks below, including the third account.
4. Restart Keycloak and wait for realm readiness. Stop the API and use the original bridge configuration with `meterya auth-migration -action rollback -confirm`. Start the bridge. All three accounts signed in locally with their current credentials. This rollback preserves local accounts and factors. It does not revert to an OIDC-only release.
5. Repeat cutover, remove the identity route and start only the local API. All three previous sessions returned 401. All three subsequent MFA sign-ins returned 200 with matching subjects. Verify role changes by switching from Nord to South.

| Synthetic user | Nord | South | Operator |
|---|---|---|---|
| Anna | ADMIN | ADMIN | Yes |
| Ben | MODERATOR | USER | No |
| Cara, invited after cutover | USER | No membership | No |

Ordered database row fingerprints for all members and events were unchanged across the first switch. After the intentional profile and invitation changes, a new baseline matched across rollback, second cutover and both application restores. The fixture had two workspaces, four application events and no meters, readings or photos. Ben saw six navigation tabs in Nord and four in South. Cara saw four in Nord.

## Local checks

| Workflow | Observed result |
|---|---|
| Password, TOTP and logout | Password alone left /me at 401. Valid TOTP opened the app. Logout returned to sign-in. |
| Passkeys | Registered and signed in with a virtual key. After recovery, registered another key, renamed it and removed it. |
| Recovery codes | Generated codes. Password and one code allowed replacement only. /me stayed at 401 until the new TOTP was confirmed. |
| Profile and email | Saved name, requested a code at the new address, confirmed it and lost the old session. Mailpit received notices for both addresses. |
| Password reset | Opened Mailpit link and submitted a new password. /me stayed at 401. TOTP completed reset and a separate login was required. |
| Lock and unlock | Operator locked Ben and the active session returned 401. After unlock Ben signed in via the new address. |
| Invitation | Invited Cara from Members. Link acceptance and password plus TOTP enrollment each left /me at 401. Separate MFA login opened Nord. |
| Password and TOTP changes | Changed Cara's password and Ben's authenticator. Each ended the session. Both new credentials worked after rollback. |
| Session list | Opened a second Anna session and ended it from the first. The selected session returned 401 and the first returned 200. |
| Emergency recovery | Operator issued auth-recover for Ben. Existing session and old TOTP were rejected. Password and emailed code permitted enrollment only. Confirming new TOTP opened the app. |
| Application backup | Downloaded ZIP, validated it, entered RESTORE and replaced the test data through Flutter. All three sessions ended. Sign-in worked again. |

## Disaster recovery and release gates

1. **Flutter restore access — blocked.** Exported a second application ZIP and a separate encrypted auth archive. Restored credentials into a fresh database and rotated the runtime key for all three accounts. Started the API with only the new key. The MFA-authenticated operator had operator=true and zero workspaces. Flutter displayed four tabs and no Settings entry. The only backup entry is in settings_view.dart. Provide an operator-only import entry on the empty-workspace screen and add a regression test. Keep server authorization and confirmation checks.
2. **Validated fallback.** Using that operator session and CSRF header, uploaded the ZIP to POST /api/v1/operator/backup/uploads, waited for GET /api/v1/operator/backup/jobs/{id} to report READY and submitted POST /api/v1/operator/backup/jobs/{id}/restore with the preview digest and explicit RESTORE confirmation. HTTP 200, then 401 for all profiles. Membership and event fingerprints matched the source database. The portable archives left auth.migration_mode empty. Preserve a matching database backup for deployment state and audit history. Do not assume the portable pair reconstructs rollback state.
3. **Backup guidance — incorrect.** The local backup screen still names Keycloak in app_en.arb backupScope. Explain separate credential archive, wrapping key custody, operator subject and matching snapshots in both languages. Prevent access changes between exports. Verify recovery with production-scale data.
4. **Realm and deployment — pending.** Qualify the exact guarded migration flow with absent factors, multiple factors, existing SSO and denied registration. Check inactive memberships, realm-only accounts and outstanding invitations separately. Test the actual published images, proxy and Compose project with the original PostgreSQL volume. Early API starts failed before realm initialization completed. Gate startup on readiness.
5. **Transport and devices — pending.** The local HTTP cookie observed was HttpOnly and SameSite=Lax without Secure. Require HTTPS and verify Secure through the deployed proxy. Exercise Windows Hello, Touch ID, Linux devices and sync providers, real SMTP with STARTTLS, message retries and delivery alerts. Verify device loss and recovery on supported browsers.
6. **Further coverage.** Run full fresh bootstrap in Flutter, reset by recovery code and passkey, expired and reused links, concurrent lockout/load, non-empty photo restores and failure during rotation. A previously open tab still showed its last dashboard after another session restored data while /me returned 401. Check stale display handling on shared devices. Keep Keycloak recoverable until these gates and an independent security review are complete.

## Regression evidence

After the fresh restore and rotation, all three users completed separate Flutter MFA logins. Each returned HTTP 200 and the expected subject.

Flutter build succeeded and 170 tests passed. Go tests and vet passed. Separate Linux test binaries ran against a disposable PostgreSQL test database with Mailpit enabled. The store, auth and httpapi suites passed 35, 11 and 20 top-level tests respectively with zero skips, including credential restore, migration rollback, bootstrap, invitation and reset.
