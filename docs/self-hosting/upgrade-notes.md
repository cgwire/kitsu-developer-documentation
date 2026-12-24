# Upgrade Notes

This page lists, for each version of Zou, the changes that can need an action
from the administrator of a self-hosted instance. To install a new version,
follow the [update guide](/self-hosting/update).

## Zou 1.2.0

::: danger SAML
In version 1.2.0, the SAML login fails on the instances that use HTTPS. If your
studio logs in with SAML, stay on version 1.1.10 and wait for the version after
1.2.0. The other login methods are not affected.
:::

### Before the update

* **Check `DOMAIN_PROTOCOL`.** If it is set to `https`, the session cookies are
  now `Secure`: the browsers send them over HTTPS only. If people open your
  instance over HTTP, set it to `http`, or nobody can log in.
* **Check the client address that your proxy sends.** Zou now limits the failed
  logins to 100 for each IP address in 10 minutes, and the password reset, email
  code and FIDO requests to the same number. The proxy must set `X-Real-IP`, as
  the Nginx configuration of the [setup guide](/self-hosting/setup) does. Change
  the limit with `AUTH_RATE_LIMIT`, or set it to `0` to disable it.
* **Look for duplicate schedule bars.** If a production has two schedule bars for
  the same task type, the database update keeps the one that was changed last and
  deletes the others.

### During the update

* Restart `zou-events` before `zou`. The new API sends the events of a project
  only to the team of that project and to the administrators, and an older event
  stream does not know these groups.
* The database update builds several indexes while the instance runs. If it is
  interrupted, PostgreSQL can keep an invalid index, which the next try does not
  build again. Before you run `zou upgrade-db` again, list the invalid indexes
  and drop them:

```sql
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
```

### After the update

* Run `zou probe-preview-files` one time. It records which preview files exist in
  your storage.
* If you store the files on S3 or Swift, run `zou remove-old-cache-files` each day
  on each host that serves files. It deletes the local copies that nobody read for
  30 days. Without it, the local cache only grows.

### Accounts and access

* A bot token without an expiration date now expires after one year. This applies
  when you create a bot or renew its token. Set an expiration date on the bot to
  choose another duration.
* The old API tokens that belong to a person, not to a bot, are refused. Create a
  bot for each script that uses one.
* If `ENFORCE_2FA` is set, a person without two-factor authentication must
  configure it at once, even with a session that is already open.
* When a password changes, the other sessions of the person are closed.
* The user limit now also applies to the accounts that the single sign-on
  creates.

### Integrations

* A script that listens to the events gets the events of the projects whose team
  includes its account, and the events without a project. Add its bot to the
  teams, or give the bot the administrator role, to get more.
* The body of a request that is not a file upload is limited to 50 MiB. Change
  the limit with `MAX_JSON_CONTENT_LENGTH`.
* In the CSV exports, a text that starts with `=`, `+`, `-` or `@` now has an
  apostrophe before it, so that a spreadsheet does not run it as a formula. The
  CSV imports remove it.
* The API no longer serves the Swagger interface on `/apidocs`.

### Changed defaults

| Variable | Before | Now |
|---|---|---|
| `MEDIA_MAX_CONCURRENT_REQUESTS` | 0 (no limit) | 20 |
| `SENTRY_SR` | 1.0 | 0.1 |

The information logs now go to the standard output, and the warnings and errors to
the error output. If you collect only one of them, check your log configuration.
