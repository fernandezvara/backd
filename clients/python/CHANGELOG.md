# Changelog

## 0.9.15

No changes; released on the same version as the `backd` server.

## 0.9.14

- `auth.verify_email(token, password)`: the server verifies an account that has a password only with it (a `ValidationError` naming `password` without it, an `AuthenticationError` for a wrong one; the token stays usable).

## 0.9.13

- `orgs.domains(org)` (`list`, `add`, `verify`, `update`, `remove`), `auth.discover(email)`, `oidc` connections in `orgs.sso(org).set(..., issuer=, domains=)` (`dormant_identities` in the answer), the `OrgDomain` type and the errors `DomainTakenError`, `DomainExistsError` and `DomainsLimitError`.

## 0.9.12

- `fields=` on `list`, `get`, `create`, `replace`, `patch` and `restore` returns only those paths (`id` always) as plain dicts: the type checker sees `PartialDoc`, not the collection's `TypedDict`. New `PartialDoc` export.
- `client.as_user(id)` on a client made with an `api_key` (sync and async) returns a client that acts as one user of the realm (`X-Backd-On-Behalf-Of`), with a cache and an app configuration of its own. It cannot be chained and refuses the account routes.

## 0.9.11

- `schema_versions=` sends `X-Backd-Schema-Version` on every call (from `schema_versions` in `realm.json`; the generated file carries the map as a constant): the server stamps the program's writes with it and answers `426` when it is below a collection's `min_schema_version`, an `UpgradeRequiredError` (`collection`, `min`, `declared`) that is never retried. `Meta` gets `schema_version`; a versioned collection's generated document is a `Union` with guards.

## 0.9.10

- `strategy` on sign-in (per call, or once as a client option) and `strategies()`; `MfaChallenge` and `EnrollmentChallenge` carry `next` and `strategy`; sessions record their `strategy` and `roles_inactive`. See the server's [upgrade notes](https://fernandezvara.github.io/backd/docs/operate/#upgrading-to-the-strategy-release).
- `client.auth.passkeys`: `list`, `rename`, `remove` and the options and verify calls of each ceremony (`register_*`, `sign_in_*`, `step_options`, `enroll_*`, `reauth_options`), with the credential an authenticator made passed through as JSON. A program has no authenticator, so there is no `sign_in`. `verify_step(..., "passkey", credential=…)` and `reauth({"method": "passkey", "credential": …})` take a passkey; `EnrollmentChallenge` carries `next`.

## 0.9.9

No changes; released on the same version as the `backd` server.

## 0.9.8

No changes; released on the same version as the `backd` server.

## 0.9.7

No changes; released on the same version as the `backd` server.

## 0.9.6

From this version the package is released on the same version as the `backd` server (before, `0.0.x`).

- First version: `Client` and `AsyncClient` with the request pipeline, errors, retries, token storage and the size helpers.
- `client.auth`: sign-up, login and the sign-in steps, MFA, magic links, providers (redirect and ID token), `reauth`/`with_proof`, sessions, the email flows, `client.org` and `on_auth_change`.
- Collections: `list`, `iterate`, `search`, `aggregate`, `get`, `create`, `replace`, `patch`, `delete`, `restore`, `db.batch`, `in_team`/`in_org`, the query-language helpers, `expand` and `fill_buckets`.
- The revalidation cache (`If-None-Match`/`304`, LRU by entries and bytes, per credential; `cache_stats`, `clear_cache`, `cache=False` per read) and `client.config` (`load`, `get`, `get_sync`, `view`, `on`, persisted copies through `config_storage`).
- Files: `files(id, field)` (`list`, `get`, `put`, `delete`, `link`, `version`), `upload_file` (through backd, direct to the bucket, in parts), `prepare_upload`, `download_file` (streams to a path or file, checks the SHA-256), `file_url`, `public_url`, `version_status`, `Upload` and progress callbacks.
- Functions and jobs: `db.fn`, `collection.fn`, `client.functions.call` / `run`, `Job` with `status`, `wait` (polling, timeout, progress) and `steps`, and `JobTimeoutError`.
- `client.orgs` (organizations, members, teams and team-role windows, email templates, invitations, sign-in connections), `client.consents`, `client.push` (`register`, `devices`, `unregister`, `register_on_launch`) and `client.account` (data export: request, wait, download).
- Realtime: `client.realtime.subscribe` and `collection.subscribe` over one multiplexed SSE stream, `LiveView` (threads) and `AsyncLiveView` (tasks) with `LiveState`, resume tokens, reset with jitter, reconnect with backoff, references, `access_lost`, and `client.config.live` (the configuration follows the stream). Closing the client leaves no thread or task running.
- Generated types: `backd types --lang python` writes `types.py` (`TypedDict`s, `Literal`s, field constants, `Realm` and `AsyncRealm` wrappers); the Shelf example's types are checked with `mypy --strict` and for drift.
- Release tooling: `scripts/check-python-package.sh` (`make python-package`) builds the sdist and the wheel, checks their metadata and contents and uses the wheel from a fresh virtualenv; `publish-python.yml` publishes to PyPI on `py-v*` tags with trusted publishing.
