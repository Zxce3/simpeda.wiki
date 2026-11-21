# Project History

How SIMPEDA went from a single status script to a multi-server monitor, told from the commit history. 115 commits on `master` so far.

| Era | When | Commits | In one line |
| --- | --- | --- | --- |
| [1. First script](#1-first-script) | Oct 2023 – Jun 2024 | 14 | One `index.php` that prints server info |
| [2. V2 and PocketBase](#2-v2-and-pocketbase) | Jan 10 – 22, 2025 | 62 | Build script, PocketBase, login, CI releases, restructure |
| [3. Overhaul](#3-the-overhaul-pr-2) | Nov 21, 2026 | 39 | Security fixes, CLI install, agents, history, monitors, alerts, new UI, agent installer script |

```mermaid
flowchart LR
    A["Oct 2023<br/>single index.php"] --> B["Jan 2025<br/>V2: build.php + PocketBase"]
    B --> C["Jan 19, 2025<br/>tag v2.1"]
    C --> D["Jan 22, 2025<br/>lib/pages/components split"]
    D --> E["Nov 2026<br/>overhaul: security, CI,<br/>multi-server monitoring"]
```

## 1. First script

**Oct 11 – 24, 2023 · 11 commits.** The project starts as a single `index.php` (316 lines) that shows basic system information: hostname, OS, CPU, memory, disk, uptime, load, network interfaces and a process list, with a light/dark toggle. The early commits have no messages; they refine the same file.

**Feb 29, 2024.** A small tweak to `index.php`.

**Jun 8, 2024.** A bot adds `techstack.yml` and `techstack.md` (PR #1). They are removed again on Jan 14, 2025.

Takeaway: a handy one-file page with no auth and no storage.

## 2. V2 and PocketBase

**Jan 10, 2025 · "Update the server dashboard to V2".** The code is split into `src/` and a new `build.php` minifies and concatenates it into `build/index.php` (`build`, `watch`, `serve`). README and MIT license are added. First PocketBase installer and API routing.

**Jan 11 – 14.**
- PocketBase health check, `PocketBaseClient` class (API calls, realtime subscription).
- Login form, sessions and logout button, custom error page.
- GitHub Actions workflow: a `v*` tag builds and creates a release (`1165245`, then fixes for the tag pattern, write permission and release assets).
- Installation flow with email and password input.
- Tech stack files removed.

**Jan 18 – 21.**
- Auth moved to the PocketBase **superuser** collection.
- `PocketBaseClient` can create collections and authenticate; first system-information schema (later modularised).
- Minifier improvements that preserve strings.
- More system information: swap, users, security (ufw), logs, temperature.
- **v2.1 tagged on Jan 19, 2025** (`562832d`).
- Restructure into `src/lib`, `src/pages`, `src/components`: router and page loader, 404 and login pages, stricter API error handling and install checks.

**Jan 22.** Schema refactor, `update` and `patch` methods on the client, and CSS for layout, responsiveness and dark mode (`e955af6`).

State at the end of this era: a single-host dashboard with login, PocketBase installed from the web, and a database schema that nothing wrote to.

## 3. The overhaul (PR #2)

**Nov 21, 2026 · 31 commits in [PR #2](https://github.com/Zxce3/simpeda/pull/2), then follow-ups ([PR #3](https://github.com/Zxce3/simpeda/pull/3), [PR #4](https://github.com/Zxce3/simpeda/pull/4)).** Started as a build-system audit and grew into a rebuild. In order:

### Build, CI and tooling
| Commit | Change |
| --- | --- |
| `7ff2619` | CI workflow: lint, build, smoke test |
| `a8a3591` | Release workflow: actions pinned by SHA, PHP 8.3, least-privilege jobs |
| `a43d716` | Dependabot for GitHub Actions |
| `b3641e0` | `.editorconfig`; `.gitignore` fix (its last line was malformed) |
| `81cf099` | Tokenizer-based minifier, reproducible output, real exit codes |
| `fdd737c` | Composer scripts, PHPStan, PHP 8.2+ required |
| `cc69833` | Fixes for what PHPStan found |
| `71fc8a5` | Remove the stale root `index.php` |
| `4bb2af7` | CI runs PHPStan and smoke tests; release adds checksum and provenance |
| `735422d`, `13e0596` | `serve` stops cleanly; builder handles files without `?>` |

### Security fixes (all reproduced on `master` first)
| Commit | Fix |
| --- | --- |
| `2ea2377` | `?api=1` was public (processes, users, syslog); any JWT-shaped cookie was accepted unverified; `POST /install` could add a superuser on an installed instance; passwords were HTML-escaped; PocketBase download is now checksum-verified |
| `a559543` | Shell escaping mangled passwords; they are now stored exactly as typed |
| `3c893c5` | Web installer removed. First superuser is created from the CLI, as the PocketBase docs describe |
| `7d5064b` | One login/logout flow, CSRF tokens, visible error messages, `/dashboard` redirects when signed out |
| `fa0be51` | Content-Security-Policy with script nonces |

### Tests
| Commit | Change |
| --- | --- |
| `348d0aa` | Smoke test against a stub PocketBase (fails on the old code) |
| `9b2c6ac` | End-to-end test against a real PocketBase |
| `f7dd69d` | Login, CSRF, remember-me, token revocation, logout, PocketBase restart |
| `5d8fa85` | Agents, history, monitors, worker, alerts, public page, CSP |

### PocketBase
`08a8cf7` upgraded PocketBase from **0.24.2 to 0.40.6**. The real-PocketBase test also caught three bugs the stub missed (install page 500, password mangling, a dashboard fallback).

### Multi-server monitoring
| Commit | Change |
| --- | --- |
| `a2d15d8` | Backend: schema v2 (`servers`, `metrics`, `monitors`, `monitor_results`, `alert_events`, `settings`), service account, `migrate`, agent, ingest API, JSON API, worker, alerts, notifications, public status |
| `fa0be51` | UI: Nezha-style server grid, detail charts, monitors, settings, public status page, light/dark theme, mobile layout |
| `332d802` | CI also runs the e2e test |

### Docs and after
`08ecea0` README rewrite with screenshots, `8ce9d0a` logo restored, `b082cec` architecture flowchart, [PR #3](https://github.com/Zxce3/simpeda/pull/3) (ImgBot) compressed the screenshots. Repository description and topics were updated and this wiki was written.

### Agent installer ([PR #4](https://github.com/Zxce3/simpeda/pull/4))
| Commit | Change |
| --- | --- |
| `418ff9f` | `/install/agent.sh`: one-line bash installer that installs PHP if needed, tests the token, and creates a hardened systemd service. The script lives in `src/agent-install.sh` and `build.php` embeds it. Also adds `SIMPEDA_PB_PORT` and the agent env vars `SIMPEDA_URL` and `SIMPEDA_INTERVAL` |
| `8e20e3a` | End-to-end checks for the installer (bad token, root check, env file mode, no database downloaded, update, uninstall). Tests moved to ports 18000/18090/18099 so they cannot clash with a dashboard on the same machine |
| `d3693ea` | README documents the installer and the new settings |

The agent never downloads or runs a database; only the dashboard host runs PocketBase.

### First run on GitHub
The new workflows ran for the first time on PR #2: lint on PHP 8.2 to 8.5, PHPStan, build, smoke and e2e all passed. GitGuardian flagged the dummy password in `tests/smoke.sh`, which is only used against the stub PocketBase (a false positive).

## What changed for users (v2.1 → now)

| Area | Before (v2.1) | Now |
| --- | --- | --- |
| Scope | One host | Many servers with agents |
| Data | Live only | History (1h–7d), monitors, alerts |
| Setup | Web installer | `php index.php install` |
| Adding servers | n/a | One-line `curl … | sudo bash` agent installer |
| PHP | 8.0 | 8.2+ |
| PocketBase | 0.24.2 | 0.40.6 |
| Auth | Cookie trusted without verification | Verified against PocketBase, CSRF tokens |
| API | `?api=1` public | Login required; `/api/*` for everything |
| UI | Single page | Dashboard, detail, monitors, settings, public page |
| Processes/logs | Shown | No longer collected or shown |
| Extra process | none | `php index.php worker` for monitors and alerts |

### Upgrading from v2.1
1. Replace `index.php`, make sure PHP is 8.2+.
2. Run `php index.php migrate` (the old unused collections stay in place, nothing is deleted).
3. Start `php index.php worker` and add servers with agents. See [Deployment](Deployment#upgrading).
4. PocketBase moves from 0.24.2 to 0.40.6 on the next `install` of a fresh instance. For an existing instance, back up `pocketbase/` first and replace the binary with the pinned release (see `POCKETBASE_VERSION` in `src/api.php`).

## Contributors

Commits on `master`: Memet Zx (maintainer), `stacksharebot` (tech stack files, Jun 2024) and ImgBot (image optimisation). Dependabot keeps GitHub Actions and Composer up to date.

See the full list: [commit history](https://github.com/Zxce3/simpeda/commits/master).
