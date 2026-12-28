# Authentication release candidate · issue 11

Status — staged rollout only. Publish the API and Flutter web app as a matched pair. Record the reviewed commits and immutable image digests before deployment. Keep the existing provider available through the rollback window.

## Changes and compatibility

- Fresh installations can use local password and mandatory MFA without Keycloak. Use compose.local.yaml. Existing installations retain the OIDC default until the operator explicitly starts migration.
- Use a lowercase HTTPS origin without a trailing slash, credentials, query or fragment. HTTP is limited to localhost. Check the proxy and public hostname before registering passkeys.
- Configure the separate migration client and AMR mapper before deploying the new API. An older client without the required signed methods cannot migrate accounts. OTP remains available for regular login. Keep existing pilot paths and cookie names for compatibility.
- Include all database migrations through 00014. Plan for a database upgrade even if initially serving OIDC. Keep the original PostgreSQL volume and operator subject.
- A session expiry handled by the shared Flutter view model now clears cached account and workspace state. Operators can restore from the empty workspace screen.

## Deployment checklist

1. Follow the [installation instructions](README.md) and [migration guide](https://github.com/roman-kiefer/meterya-api#migrate-multiple-keycloak-users). Store secrets outside the checkout. Disable test mail delivery. Check SMTP delivery and security notification retries.
2. Freeze writes for matching snapshots. Verify database, provider, configuration, application ZIP and credential archive recovery. Keep the wrapping key separate. Portable archives exclude deployment mode and audit history.
3. Test the final images behind the target HTTPS proxy. Verify MFA on supported physical devices, recovery, invitation and reset. Verify denial for unregistered factors and a fresh password and passkey for accounts with OTP. Test multiple registered credentials and large photo archives.
4. Stop all replicas for each transition. Compare subjects, roles, active memberships and operator access before and after cutover. Verify that old sessions fail and new MFA sessions work. Monitor sign-in failures and pending security mail.
5. On regression stop writes, restore provider availability and use the original bridge configuration with `meterya auth-migration -action rollback -confirm`. Restart the matched bridge release. Migrated users continue with local MFA. A binary downgrade requires a separately rehearsed database recovery.

See the [rehearsal record](keycloak-rehearsal.md) for test boundaries. Require dependency and image scans and independent security sign-off before production retirement.
