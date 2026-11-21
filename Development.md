# Development

## Set up

```bash
git clone https://github.com/Zxce3/simpeda.git
cd simpeda
composer install        # only installs PHPStan (dev tool). The app has no dependencies.
```

Needs PHP 8.2+, `curl`, `unzip`, and (for the e2e test) network access.

## Everyday commands

| Command | What it does |
| --- | --- |
| `php build.php build` | Build `build/index.php` |
| `php build.php serve 8000` | Build, rebuild on change, serve on `localhost:8000` |
| `composer lint` | `php -l` on every PHP file |
| `shellcheck src/agent-install.sh` | Lint the agent installer |
| `composer analyse` | PHPStan (level 1) |
| `composer test` | Smoke tests (fast, stub PocketBase) |
| `composer test:e2e` | End-to-end test with real PocketBase (~2 min) |
| `composer check` | lint, analyse, build, smoke |

To try the app by hand: build, copy `build/index.php` to a scratch folder, run `php index.php install` there, then `php -S localhost:8000 index.php`.

## Tests

**`tests/smoke.sh`** builds the app and runs it against `tests/stub_pocketbase.php` (a tiny fake PocketBase). It checks anonymous and forged-cookie access, login with special-character passwords, CSRF, remember-me cookies, token revocation, logout, 404s and redirects. It refuses to run if its ports (18000 and 18090) are busy.

**`tests/e2e.sh`** uses the real, pinned PocketBase. It covers the CLI installer, the agent installer script, schema, login, agents, history, monitors, the worker, webhook alerts and recovery, the public page (including that it leaks nothing), CSP, `migrate`, and cascade delete. Needs ports 18000, 18090 and 18099 free (override with `SIMPEDA_TEST_APP_PORT`, `SIMPEDA_TEST_PB_PORT`, `SIMPEDA_TEST_HOOK_PORT`). They are not the default ports on purpose, so the tests never touch a dashboard you run on the same machine.

Stop any local dev instance before running the tests.

## CI

`.github/workflows/ci.yml` runs on every push to `master` and every PR: lint on PHP 8.2, 8.3, 8.4 and 8.5, PHPStan, build, smoke tests and e2e. Actions are pinned by commit SHA, permissions are read-only, and Dependabot keeps actions and Composer up to date.

## Code rules that matter

1. **Files after `src/api.php` may only declare functions and classes.** `api.php` runs first and handles the request, so a top-level `const`/`define()` in a later file is not set yet.
2. A file without a closing `?>` is fine; the builder handles it.
3. Escape everything you put into HTML: `e()` in PHP, `esc()` in the JavaScript.
4. No inline event handlers (`onclick=`). The CSP blocks them. Use `addEventListener`.
5. Scripts need the nonce: `<script nonce="<?= e(cspNonce()) ?>">`.
6. API writes must be covered by CSRF (it is automatic for `/api/*`).
7. Do not collect process lists, command lines or logs.

## Add an API endpoint

1. Add a `case 'METHOD resource':` in `handleApi()` in `src/lib/http_api.php`.
2. Validate input with a function that throws `InvalidArgumentException` (it becomes a 400).
3. Use `Store::list/find/get/create/update/delete` for data.
4. Document it in [API Reference](API-Reference) and add a check to `tests/e2e.sh`.

## Add a page

1. Create `src/pages/<name>.php` with `page_<name>(array &$opt)` that sets `title` and `content`.
2. Register it in the `$routes` array in `web_router()` (`src/lib/helper.php`).
3. If it needs login, add it to the protected list in `handleGetRequests()` in `src/api.php`.
4. Add the page function to `pages` at the bottom of `src/lib/js_script.php`.

## Change the schema

Edit `schemaDefinition()` in `src/lib/schema.php`. New fields and collections are added by `php index.php migrate`; existing data is never changed or removed.

## Commits and pull requests

- Conventional commit messages: `feat:`, `fix:`, `docs:`, `test:`, `ci:`, `chore:`, with a scope when useful.
- Sign off every commit: `git commit -s`.
- One logical change per commit. Keep the build green between commits.
- Open a PR against `master`. CI must pass.

## Releases

Pushing a tag `v*` runs the release workflow: it runs the checks, builds `index.php`, writes a SHA-256 checksum, creates a build provenance attestation, and opens a **draft** GitHub release. Publish the draft when ready.

```bash
git tag v2.2.0 && git push origin v2.2.0
gh attestation verify index.php --repo Zxce3/simpeda   # check a downloaded file
```

Bump `POCKETBASE_VERSION` in `src/api.php` only after running `composer test:e2e` against the new PocketBase.
