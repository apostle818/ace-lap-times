# CLAUDE.md

## Working in this repository

- **Every change lands through a pull request. No exceptions.** Do not push to
  `main`, and do not fast-forward `main` onto a working branch — including when
  you are asked to push directly. This rule stands over a one-off "push to
  main"; treat that instruction as "get this ready to merge" and open the PR
  instead. If it truly needs to bypass review, the repository owner can merge
  their own PR in seconds.
- **The point is the trace.** A commit message records what changed. A pull
  request records that the change was proposed before it landed, what CI said
  about it at the time, and leaves somewhere to ask a question about it
  afterwards. A commit pushed straight to `main` has none of that, and it
  cannot be added retroactively.
- This applies to a one-line change and to docs-only changes, not just to code.
- CI runs on pull requests as well as on pushes to `main`, so going through a
  PR puts the compile, lint and `pip-audit` gate *before* the merge rather than
  after it.

## Security & Privacy

Guidance for keeping this repo's security posture intact as it grows.
Grounded in a repo audit on 2026-08-31 — see the findings below before
assuming something still needs fixing; most of the obvious issues were
already closed by an earlier pass (secret-key validation, rate limiting,
groups-as-privacy-boundary, CSV injection, strict CSP, non-root containers,
`pip-audit` in CI). Keep it that way.

### What to preserve when touching `ace-laptimes/backend/app.py`

- **Every new route needs an explicit auth decorator.** There is no
  default-deny middleware — `token_required` / `token_or_key_required` /
  `superadmin_required` are opt-in per route. A route added without one is
  wide open. When adding an endpoint, also ask whether an API key should be
  able to reach it at all (most shouldn't — see `token_or_key_required`'s
  docstring) and whether a group admin's reach needs to be bounded the way
  `_may_act_for` / `_visibility_clause` bound the existing ones.
- **Nothing may let a caller enlarge the set its own privileges are
  computed from.** `_may_act_for` and the visibility helpers both derive
  their answer from group membership, so any route that changes membership
  is a privilege boundary, not a convenience. Placing someone in a group
  directly is `@superadmin_required` for exactly this reason; a group admin
  brings people in with an invite, where the target opts in. If you add a
  route that writes to `group_members`, ask who chooses the target before
  asking whether the caller is allowed to call it.
- **Reads stay scoped through `_visibility_clause` / `_can_view_user`.**
  Any new query that returns lap data must run it through the visibility
  helpers, not just check group membership on write. The whole privacy model
  (`groups are a boundary`) breaks the moment a read endpoint skips this.
- **New free-text fields need an entry in `FIELD_LIMITS`** and must be run
  through `clean_text`. An unbounded text field is a disk-fill vector against
  a single SQLite file with no external quota.
- **New text ever destined for CSV/JSON export** must go through
  `_csv_safe` (or equivalent) — Excel/Sheets formula injection via a leading
  `=`, `+`, `-`, `@`, tab, or CR is the concrete threat model already
  handled for the existing export columns.
- **Bundled frontend artwork lives in `ace-laptimes/frontend/assets/`** and is
  referenced only through constant lookup tables in `app.js` — a track or car
  name that came from the server never reaches an asset URL, and anything
  unrecognised falls through to a placeholder. Keep it that way: interpolating
  a server-supplied name into a `src` reintroduces both path traversal and an
  attribute-injection surface. There is deliberately **no image upload path**
  (content-type sniffing plus disk fill against a single unquota'd SQLite
  volume), and `img-src` in `nginx.conf` must stay `'self' data:` — vendor new
  artwork into the image the way `frontend/Dockerfile` does rather than adding
  a remote origin. CI (`.github/workflows/ci.yml`) checks the tables and the
  files on disk agree in both directions.
- **New text ever rendered into the DOM in `app.js`** must go through
  `escapeHtml`. The CSP (`script-src 'self'`, no `unsafe-inline`) is a
  second layer, not a substitute for escaping — don't rely on it alone.
- **The JWT lives in `localStorage`, not an httpOnly cookie**, so an XSS
  bug would leak it directly. That's an accepted tradeoff given the strict
  CSP and consistent escaping, but it raises the cost of *any* regression in
  either — treat missed `escapeHtml` calls and CSP loosening as high-severity,
  not cosmetic.
- **Don't add a `SECRET_KEY` fallback or default.** `_load_secret_key`
  refuses to start without one on purpose; if you're tempted to add a
  dev-mode default, add it to `_REJECTED_SECRET_KEYS` instead of accepting it.

### Dependencies

- Backend (`ace-laptimes/backend/requirements.txt`) and tray
  (`ace-tray/requirements.txt`) are both covered by `pip-audit --strict` in
  CI (`.github/workflows/ci.yml`) and by weekly Dependabot PRs
  (`.github/dependabot.yml`) — a known CVE in a pin fails the build, so
  don't add a new dependency without leaving it inside that check.
- **`ace-tray/requirements.txt` now pins exact versions (`==`), matching the
  backend.** It used to use `>=` (`PyQt6>=6.6.0`, `requests>=2.31.0`), which
  made the tray app's dependency set non-reproducible across builds — two
  builds of the same commit could ship different transitive versions, and
  PyInstaller bundles whatever was resolved at build time
  (`.github/workflows/tray-release.yml` has no lockfile to pin against).
  Fixed in the 2026-08-31 follow-up pass (see audit summary below). Keep
  pinning exactly here going forward; Dependabot already opens PRs for both
  manifests, so a bump is a review, not a rewrite.
- Chart.js is vendored at a pinned version (`ace-laptimes/frontend/Dockerfile`,
  `chart.js@4.4.7`) rather than pulled from a CDN — keep doing this for any
  future frontend dependency; it's what lets the CSP stay `script-src 'self'`
  with no third-party origins trusted.
- No `package.json`/`package-lock.json` exists because the frontend is
  vanilla JS by design (see `CONTRIBUTING.md`) — don't introduce npm
  dependencies into `ace-laptimes/frontend/` without also introducing a
  lockfile and reconsidering the CSP.

### Tray app (`ace-tray/ace_tray.py`)

- The API key lives in Windows Credential Manager via `keyring`
  (`_load_api_key` / `_save_api_key` in `ace_tray.py`); everything else,
  server URL included, stays in `QSettings` (the registry, plaintext). A key
  left in `QSettings` by an older build is moved across on first start. The
  registry is only a fallback when no credential store works, and the app
  logs it when that happens. Credential Manager stops a registry export or
  another Windows account reading the key, not malware running as the same
  user, so the server-side bound still matters: a tray API key is pinned to
  `scope='tray'` and can never carry admin rights (`_acting_as_superadmin`
  in `app.py`). Never add a second, higher-privilege credential type to the
  tray, and never write a secret to `QSettings` directly.

### Cutting a release — bump the tray every time

**`ace-tray/` gets a version bump on every release, even when no tray code
changed.** `.github/workflows/tray-release.yml` fires on every `v*` tag and
attaches a freshly built `ACELapTracker.exe` to that release regardless of what
the diff touched — so a release always ships a tray binary, and that binary
must say it is the version on the tin.

Bump all three, in the change that goes out with the release, *before* the tag
is cut:

- `ace-tray/ace_tray.py` — `APP_VERSION`
- `ace-tray/README.md` — the `> **Version X.Y.Z**` line near the top
- `ace-tray/TECHNICAL.md` — the same line

Do **not** reason "the tray isn't affected by this change, so leave its version
alone". That is locally sensible and produces a release whose `.exe` reports the
*previous* version in its own window, in its `User-Agent`, and in the
`app_version` it heartbeats to `/api/client/heartbeat` — which is what an admin
reads in *Admin → Connected Clients*. The version number is about which release
the binary came from, not about whether its source moved.

This has drifted twice, both times for that reason, so the tray version now
trails the repo tag:

| tag | tray `APP_VERSION` in the tagged tree |
|---|---|
| `v1.2.0` – `v1.4.0` | matched |
| `v1.5.0` | `1.4.0` — the bump landed *after* the tag |
| `v1.6.0` | `1.5.0` — judged "tray unaffected", but the tag built an exe anyway |

The next release closes it by jumping the tray straight to that release's
number. Don't try to catch up through the skipped versions, and don't re-tag a
published release to fix an old one — the exe is already downloadable under
that tag.

### Before deploying, not just before committing

- `SECRET_KEY` must be freshly generated per instance (`openssl rand -hex
  32`) and never reused across the values already rejected in
  `_REJECTED_SECRET_KEYS` — extend that set if a new placeholder starts
  showing up in docs or issues.
- Port 8099 (or whatever `nginx` is mapped to) stays off the public
  internet — see `docs/TLS.md`. A VPN or a TLS-terminating reverse proxy is
  required before exposing it beyond the LAN; the stack speaks plain HTTP
  and has no HSTS story until it sits behind real TLS.
- `TRUSTED_PROXY_HOPS` must match the actual proxy chain in front of the
  backend. Set too high, it lets a client forge its own source IP via
  `X-Forwarded-For` and defeats per-IP rate limiting; set too low with a
  real proxy in front, every request appears to originate from the proxy
  and shares one rate-limit bucket.

### Audit findings summary (2026-08-31, branch `claude/cool-heisenberg-bmxpju`)

No secrets in git history (targeted `git log -p` / `-S` search across all
commits for AWS keys, private-key headers, hardcoded passwords/tokens/
connection strings, and committed `.env` files — none found; only rejected
placeholder `SECRET_KEY` strings that the app explicitly refuses to run
with). No world-writable mode bits committed. No CORS wildcards, no debug
mode reachable in the shipped production path, no exposed admin endpoint
missing a decorator, no root-running container beyond nginx's inherent
root master process. Findings, all Low/Medium — nothing Critical or High:

- **Medium** — `ace-tray/requirements.txt` uses unpinned (`>=`) dependency
  versions while every other manifest in the repo pins exactly; see
  "Dependencies" above. **Resolved** in the follow-up pass below.
- **Low** — Tray app persists its API key in the Windows registry via
  `QSettings` in plaintext (`ace_tray.py`); scope is already limited
  server-side.
- **Low** — Session JWT is kept in `localStorage` rather than an httpOnly
  cookie, so a future XSS regression would be directly exploitable; the
  current CSP and consistent `escapeHtml` usage keep this theoretical today.

### Follow-up pass (2026-08-31, branch `claude/affectionate-planck-rj1zld`)

Scheduled regression + dependency sweep, run after the "Let a lap be moved
to another driver" and "Let sign-out-everywhere optionally revoke API keys"
changes had already landed on `main`. Re-checked every closed item above
against the current code rather than assuming it still holds:

- Every route in `app.py` still carries an explicit auth decorator,
  including the two added since the original audit
  (`PUT /api/laptimes/<id>`'s new reassignment path and the new
  `GET /api/meta/assignable-users`, both correctly scoped — the former
  reuses `_may_act_for()` for both the lap's old and new owner, closing a
  user-enumeration path in the same change; the latter is
  `@token_or_key_required` on purpose, since the tray needs it to build its
  own driver picker). `revoke_sessions` (the new opt-in API-key revocation)
  is still `@token_required` only, matching its docstring's claim that an
  API key cannot reach it.
- `_visibility_clause` / `_can_view_user`, `FIELD_LIMITS` / `clean_text`,
  and `_csv_safe` are all unchanged and still exercised the same way; no new
  free-text field or export column was added that bypasses them.
- Every new DOM write in `app.js` (the reassign-driver `<select>`, the move
  confirmation and error messages) goes through `escapeHtml`. CSP in
  `nginx.conf` is unchanged (`script-src 'self'`, no `unsafe-inline`,
  `frame-ancestors 'none'`). Both Dockerfiles still drop to a non-root user
  (backend via `gosu` in `docker-entrypoint.sh`, frontend via `USER node`).
  No CORS layer was added to the backend (same-origin only, via nginx).
  `_load_secret_key` / `_REJECTED_SECRET_KEYS` unchanged.
- `git log -p` / `-S` re-run across the full history (including commits
  since the original audit) for the same secret patterns — nothing found
  beyond the already-known rejected `SECRET_KEY` placeholders.
- `pip-audit --strict` against both `requirements.txt` files (backend and
  tray, same invocation CI uses): **no known vulnerabilities** in either as
  of this pass.
- No `AGENTS.md` or similar file anywhere in the repo, and nothing in
  code comments, README, or CONTRIBUTING.md that reads as an attempt to
  redirect an agent's behavior or claim special authority — none found.
- **Medium, fixed** — `ace-tray/requirements.txt` pinned from `>=6.11.0`
  / `>=2.34.2` to `==6.11.0` / `==2.34.2` (both already the latest
  available version at the time of the last Dependabot bump, and both
  verified installable). Dependabot's existing `pip` job for
  `/ace-tray` will keep opening PRs for future bumps the same way it does
  for the backend's exact pins.
- **Low, re-verified, unchanged** — tray API key still in the Windows
  registry via `QSettings` in plaintext; still pinned to `scope='tray'`
  server-side (`_acting_as_superadmin` in `app.py` still refuses to let an
  API key act with elevated rights, however privileged the owning account).
  Accepted tradeoff, not touched.
- **Low, re-verified, unchanged** — JWT still in `localStorage`, not an
  httpOnly cookie. Accepted tradeoff, not touched.
- No new CVEs, no new Critical/High findings, no regressions in any
  previously-closed item.

### Re-audit (2026-09-05, branch `claude/security-audit-rerun-buf4bb`)

Scheduled re-run. The tree was byte-identical to the previous pass (only the
merge commit for #18 had landed), so nothing here is a regression — the two
Medium findings are things the earlier two passes looked past. Full report:
https://claude.ai/code/artifact/77606ad7-7172-4fb3-a2e1-75421decdf43

Re-verified and still holding: auth decorators on all 45 routes; read scoping
via `_visibility_clause` / `_can_view_user`; `FIELD_LIMITS` / `clean_text`;
`_csv_safe`; `escapeHtml` on every server-supplied DOM write; CSP and headers
in `nginx.conf`; non-root containers; `_load_secret_key` /
`_REJECTED_SECRET_KEYS`; parameterised SQL throughout; no `verify=False`
anywhere; no agent-directive files; no secrets across all 63 commits;
`pip-audit --strict` clean on both manifests.

Confirmed by test rather than by reading: a tray API key issued to a group
admin is still refused by `add_group_member`, so the "deny keys by default"
design held under an attack it was not written for.

New findings, none Critical or High:

- **Medium, fixed** — `group_admin` was not actually a group-scoped role.
  `add_group_member` accepted any `user_id` with no consent
  step and no check that the target was already visible to the caller, and
  `/api/meta/users` handed group admins the full directory. Because
  `_group_admin_member_ids` derives `_may_act_for` and the visibility helpers
  from that set, one POST converted any account on the instance into one
  whose laps the caller could read, reassign and delete. Reproduced
  end-to-end. A plain member gets 403 and an API key is refused, so the bound
  was real — it was just self-serve. **Resolved**: `add_group_member` is now
  `@superadmin_required`, and group admins bring people in with an invite
  link (`create_invite` / `join_via_invite`), where the target opts in and
  the existing expiry / use-limit / revocation controls apply. With that
  route closed, `/api/meta/users` no longer widens to the full directory for
  group admins either — the only justification for it was the feature that
  moved — so `_is_group_admin_somewhere` is gone and everyone but a
  superadmin now sees exactly the set the lap reads are scoped to. The
  frontend's Add Member panel is superadmin-only to match, and `README.md`
  and `docs/UPGRADING.md` were corrected. Verified: the original attack now
  fails at its first call, the invite path still grants authority once
  someone joins voluntarily, and group admins keep every other group-management
  power they had.
- **Medium, fixed** — `.gitignore` had no `.env` rule, while `README.md:63` and
  `docs/UPGRADING.md:61` instruct creating one containing `SECRET_KEY` inside
  the clone. Verified: the file is untracked but not ignored, so `git add .`
  stages a live signing key on a public repo. The previous audit checked that
  no `.env` had been committed, not whether the next one would be.
  **Resolved**: `.gitignore` now carries `.env` / `.env.*` with an
  `!.env.example` escape hatch, verified against the exact command the README
  gives, from both the repo root and `ace-laptimes/`. The backend
  `.dockerignore` already had `.env`; the frontend and nginx ones now do too.
- **Low, fixed** — `remove_group_member` (`app.py:1331`) had no self-removal
  case, so a member could not leave a group they were added to. **Resolved**
  in v1.6.0: a caller may always remove *themselves*, pinned to
  `g.current_user_id` from the token so the path's `user_id` cannot be aimed
  at anyone else. This is the safe direction structurally, not by policy —
  `_visible_user_ids` and `_group_admin_member_ids` are both computed from
  `group_members`, so deleting your own row can only shrink them. The last
  group admin of a group that still has members is refused with a 409 rather
  than auto-promoting a replacement (which would grant `_may_act_for`
  authority to somebody who never consented — the same shape as the
  `add_group_member` finding above) or leaving the group orphaned.
- **Low, fixed 2026-09-07** — `index.html:8-9` loads Google Fonts from
  `fonts.googleapis.com` / `fonts.gstatic.com`, and the CSP admits both. The
  "Dependencies" note above claiming no third-party origins are trusted is
  therefore wrong as written — either vendor the fonts or correct the claim.
  See the 2026-09-07 entry below.
- **Low, fixed 2026-09-07** — `tray-release.yml` sets `contents: write` at
  job level, so pull-request runs carry a write-scoped token they never need.
  Fork PRs are read-only regardless, so exploitability is low today. See the
  2026-09-07 entry below.
- **Low, open** — actions are pinned to mutable major tags rather than commit
  SHAs. Deliberate per `dependabot.yml`, but undocumented here; weigh
  `dorny/paths-filter` first as the only non-vendor action.

Adjacent, not security: `app.js:422`/`:443` interpolate the avatar `initial`
without `escapeHtml` (one character, self-only, cannot form a tag); and CI
compiles on Python 3.12 while the image ships 3.14, with 14 calls to the
deprecated `datetime.utcnow()` in `app.py`.

### Re-audit (2026-09-07, branch `claude/focused-goldberg-q668nj`)

Scheduled re-run, after the thumbnails/self-leave PR (#25) had landed on
`main` (81 commits total). `pip-audit --strict` re-run against both
`requirements.txt` files with the exact CI invocation: **no known
vulnerabilities** in either (`flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn`
26.2.0, `bcrypt` 5.0.0, `PyJWT` 2.13.0; `PyQt6` 6.11.0, `requests` 2.34.2 —
none of these pins have moved since the 2026-09-05 pass, and none have a
new advisory).

Re-verified and still holding, checked directly against the current code
rather than assumed: all 45 `@app.route` declarations carry an explicit auth
decorator or are one of the four intentionally-public ones
(`/api/auth/register`, `/api/auth/login` — both rate-limited,
`/api/invites/<token>` GET — rate-limited and reveals nothing on a spent
link, `/api/health` — no sensitive data); `_visibility_clause`/
`_can_view_user` unchanged and still the only path lap-data reads go
through; `FIELD_LIMITS`/`clean_text` cover all 16 call sites and no new
free-text field was added outside it; `_csv_safe` wraps every text column
in `export_csv`; every `innerHTML` write in `app.js` is either a fixed
string, a full-page `render*Page()` template, or wrapped in `escapeHtml`
for anything server-supplied; `add_group_member` is still
`@superadmin_required` (not regressed back to a group-admin-writable
route); `.gitignore` still ignores `.env`/`.env.*` with the `!.env.example`
escape hatch; both Dockerfiles are still non-root (backend via `gosu` in
`docker-entrypoint.sh`, frontend via `USER node`, confirmed by inspection
of both files — no Docker daemon was available in this pass to do a build
smoke-test, same limitation as 2026-08-31's follow-up); no CORS layer
anywhere (`grep` for `cors`/`Access-Control-Allow` across `app.py` and
`nginx.conf` — nothing); `_load_secret_key`/`_REJECTED_SECRET_KEYS`
unchanged; no `verify=False` and no string-formatted SQL beyond the
already-parameterised `_visibility_clause` fragment. `git log -p`/`-S`
re-run across the full history (all 81 commits, including everything since
the 2026-09-05 pass) for the same secret patterns, plus a name-based scan
for any committed `.env`/key/credential file — nothing found beyond the
already-known rejected `SECRET_KEY` placeholders. No `AGENTS.md` or similar
file anywhere, and no code comment, README, or workflow content that reads
as an attempt to redirect an agent's behavior — none found, same as every
prior pass.

Both Low findings left open on 2026-09-05 are fixed in this pass:

- **Low, fixed** — `index.html` loaded Outfit and JetBrains Mono from
  `fonts.googleapis.com`/`fonts.gstatic.com`, the one third-party origin the
  CSP still had to admit (`style-src`/`font-src` both carried the two Google
  hosts). Vendored instead, the same way Chart.js already is: verified
  those weights actually exist locally in the `@fontsource/outfit@5.3.0`
  and `@fontsource/jetbrains-mono@5.3.0` npm packages (checked the extracted
  package contents directly — the exact weight sets, Outfit
  300/400/500/600/700/800/900 and JetBrains Mono 400/500/600/700, match the
  old Google Fonts URL's `wght@` list one-for-one) before wiring them into
  `frontend/Dockerfile`, mirroring the existing `chart.js` vendoring pattern
  (fetched at build time from npm, copied into `vendor/`, `node_modules`
  discarded, with an existence check per weight so a future `@fontsource`
  layout change fails the build with a readable message instead of shipping
  a missing font). Only the `latin` subset is pulled, since the UI is
  English-only — the `latin-ext`/cyrillic/vietnamese/... subsets Google's own
  CSS API would otherwise also serve are not needed. `index.html` now links
  a single local `/vendor/fonts/fonts.css`, and `nginx.conf`'s CSP no longer
  carves out either Google host: `style-src` is `'self' 'unsafe-inline'` and
  `font-src` is `'self'`, both origins now genuinely trusting nothing outside
  the image. **Not verified against a real browser render** — no Docker
  daemon was available in this pass, so the npm package extraction was
  checked by hand (file listing, weight coverage, and the unmodified
  `@font-face`/`url()` CSS each package ships) rather than by an actual
  `docker build` + page load. Re-verify with a real build before relying on
  this if `@fontsource`'s package layout is suspected to have changed.
- **Low, fixed** — `tray-release.yml` ran the whole job, including every
  pull-request build, with `contents: write` at job level, even though only
  the tag-push "Attach to release" step ever used it. Split into two jobs:
  `build` (Windows, runs PyInstaller, uploads a workflow artifact, holds only
  `contents: read`) and a new `release` job (Linux, gated
  `if: startsWith(github.ref, 'refs/tags/v')`, `needs: build`, downloads the
  artifact and runs the `gh release` step) that alone holds
  `contents: write`. A pull request — including one from a fork — now never
  has a write-scoped token minted for this workflow at all. Validated with
  the same YAML-parse check CI runs (`.github/workflows/*.yml` all parse);
  the actual GitHub-hosted run was not exercised (no way to trigger Actions
  from this environment), so watch the first real PR run of this workflow
  after merge.

New findings, both Low, both left open — no human decision needed yet, just
tracked:

- **Low, open** — the split above adds `actions/download-artifact@v7` to
  `release`, pinned to a mutable major tag like every other action in this
  workflow. Same as the pre-existing "actions pinned to mutable major tags"
  finding just above; not treated differently because it's new, since the
  repo's own `dependabot.yml` already covers keeping these current.
- **Low, open** — `actions are pinned to mutable major tags rather than
  commit SHAs` (carried over, unchanged) still applies to every workflow
  file, `tray-release.yml` included. Still deliberate per `dependabot.yml`;
  still not touched here.

No new CVEs, no new Critical/High findings, no regression in anything closed
by an earlier pass.

### Re-audit (2026-09-11, branch `claude/focused-goldberg-9t6vxp`)

Scheduled re-run. `main` had not moved since the 2026-09-07 pass (this
branch's `HEAD` is byte-identical to that pass's landing commit, `316c2de`,
84 commits total), so every finding below is a re-verification against the
same tree, not a check against new code — treat "unchanged" as "still true
of the code that was already reviewed," not as an assumption.

`pip-audit --strict` re-run against both `requirements.txt` files with the
exact CI invocation: **no known vulnerabilities** in either. Pins have not
moved since 2026-09-07: `flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn`
26.2.0, `bcrypt` 5.0.0, `PyJWT` 2.13.0 (backend); `PyQt6` 6.11.0, `requests`
2.34.2 (tray). `python -m compileall ace-laptimes/backend ace-tray` and
`ruff check --select E9,F63,F7,F82,F401,F811,F841 --ignore E402` (the exact
CI flags) both ran clean locally.

Re-verified by reading the code directly, not by trusting the prior write-up:

- All 45 `@app.route` declarations still carry an explicit auth decorator
  immediately after the route (`token_required` / `token_or_key_required` /
  `superadmin_required`, or a `@limiter.limit(...)` line ahead of one — traced
  every case rather than assuming), except the same four intentionally-public
  routes: `/api/auth/register` and `/api/auth/login` (both rate-limited),
  `GET /api/invites/<token>` (rate-limited), and `/api/health`.
- `_visibility_clause` / `_can_view_user` (`app.py:597-618`) are unchanged
  and still the only path `export_csv`, `export_json`, `get_laptimes`,
  `leaderboard`, `personal_bests` and `progress` read lap data through.
  `_may_act_for` / `_group_admin_member_ids` / `_assignable_user_ids`
  (`app.py:620-660`) are unchanged; `add_group_member` is still
  `@superadmin_required`, not regressed back to a group-admin-writable route.
- `FIELD_LIMITS` (`app.py:525-536`) still covers every key `clean_text` is
  called with (16 call sites, re-counted); no free-text field was added
  outside it.
- `_csv_safe` (`app.py:1865-1872`) still wraps every text column written in
  `export_csv` (driver, track, car, weather, notes, recorded_at) — read the
  function body and every `writer.writerow` call, not just grepped for the
  name.
- Every `innerHTML` assignment in `app.js` (38 call sites, re-counted) is
  still either a fixed string, a full `render*Page()` template call, or
  wraps server/user-supplied text in `escapeHtml` (64 call sites). The one
  known non-issue is unchanged: the sidebar/more-sheet avatar `initial`
  (`app.js:397`, `state.user?.display_name?.charAt(0)`) still reaches
  `innerHTML` unescaped, but it is a single character from `.charAt(0)` and
  cannot form a tag — adjacent, not a finding, same as 2026-08-31/09-05/09-07.
- `_load_secret_key` / `_REJECTED_SECRET_KEYS` (`app.py:30-60`) unchanged:
  no fallback, placeholder values still rejected by name, 32-character
  minimum still enforced. `docker-compose.yml` still uses
  `${SECRET_KEY:?required...}` with no default.
- No CORS middleware or `Access-Control-Allow-*` header anywhere in
  `app.py` or `nginx.conf` (grepped both) — same as every prior pass.
- Both Dockerfiles still drop to a non-root user: backend via `gosu` in
  `docker-entrypoint.sh` (uid 1000, chowns `/app/data` before exec'ing as
  `app`), frontend via `USER node`. Confirmed by reading both files; no
  Docker daemon was available in this pass either, so this is inspection,
  not a build smoke-test — same limitation as every prior pass.
- `nginx.conf`'s CSP is unchanged: `script-src 'self'` with no
  `unsafe-inline`/`unsafe-eval`, `style-src 'self' 'unsafe-inline'`,
  `font-src 'self'`, `img-src 'self' data:`, `frame-ancestors 'none'`. No
  `fonts.googleapis.com`/`fonts.gstatic.com` reference anywhere in
  `nginx.conf` or `index.html` — the 2026-09-07 vendoring fix (`@fontsource`
  files copied into `vendor/fonts/` at build time) is still in place and
  `index.html` still links only the local `/vendor/fonts/fonts.css`.
- `.github/workflows/tray-release.yml` still has the split job structure:
  `build` (Windows, PyInstaller, `contents: read`, runs on every PR) and a
  separate `release` job (Linux, `needs: build`,
  `if: startsWith(github.ref, 'refs/tags/v')`, `contents: write`) that alone
  holds the write-scoped token. All four workflow YAML files still parse.
- `git log -p` / `-S` re-run across the full history (all 84 commits,
  nothing new since 2026-09-07) for AWS-style keys, private-key headers,
  hardcoded passwords/tokens, connection strings and committed `.env`/key/
  cert files — nothing found beyond the already-known rejected `SECRET_KEY`
  placeholders documented above. `.gitignore` still ignores `.env`/`.env.*`
  with the `!.env.example` escape hatch.
- No `AGENTS.md` or similar file anywhere in the repo (checked by filename
  across the whole tree, not just the root), and a keyword scan
  (`ignore previous instructions`, `you are now`, `disregard prior`,
  `system prompt`) across `.py`/`.js`/`.md`/`.yml`/`.html` files found
  nothing outside this file's own audit history describing that check.

No new findings this pass, Critical/High/Medium/Low. Both previously-open
Low items are unchanged and were not touched, per this pass's scope:

- **Low, open, unchanged** — actions pinned to mutable major tags rather
  than commit SHAs, across every workflow file. Deliberate per
  `dependabot.yml`.
- **Low, open, unchanged** — tray API key persisted via `QSettings` (Windows
  registry, plaintext); mitigated server-side by `scope='tray'` /
  `_acting_as_superadmin`.

Not re-litigated: the tray-version-vs-tag table under "Cutting a release" —
this pass is not a release, so `ace_tray.py` (`1.5.0`), `README.md` and
`TECHNICAL.md` were only checked for internal consistency (all three agree)
and left alone, per this task's own scope.

### Re-audit (2026-09-14, branch `claude/focused-goldberg-ccv53i`)

Scheduled re-run. `main` had moved by exactly one commit since the 2026-09-11
pass (`35b174f`, that pass's own doc entry, merged as `31bd486`) — no other
code changed, so this is a genuine re-verification against the same
application code, not a check against new behavior.

`pip-audit --strict` re-run against both `requirements.txt` files with the
exact CI invocation: **no known vulnerabilities** in either, both before and
after this pass's one dependency change (below). `python -m compileall
ace-laptimes/backend ace-tray` and `ruff check --select E9,F63,F7,F82,F401,
F811,F841 --ignore E402` (the exact CI flags) both ran clean, before and
after. The thumbnail-asset cross-check CI also runs (`app.js`'s
`TRACK_THUMBS`/`CAR_THUMBS` tables against `assets/thumbs/*.svg`) passed too.

Re-verified by reading the code directly, not by trusting the prior
write-up:

- All 45 `@app.route` declarations still carry an explicit auth decorator
  (`token_required` / `token_or_key_required` / `superadmin_required`, or a
  `@limiter.limit(...)` line ahead of one), except the same four
  intentionally-public routes — re-derived programmatically this pass rather
  than by eye: `/api/auth/register`, `/api/auth/login` (both rate-limited),
  `GET /api/invites/<token>` (rate-limited), and `/api/health`.
- `_visibility_clause` (`app.py:597`) / `_can_view_user` (`app.py:608`)
  unchanged, still the gate every lap-data read (`get_laptimes`,
  `leaderboard`, `personal_bests`, `progress`, `export_csv`, `export_json`)
  goes through.
- `clean_text(...)` still has 16 call sites, all covered by `FIELD_LIMITS`
  (`app.py:526`); no free-text field added outside it.
- `_csv_safe` still has 4 call sites (the CSV-export column writes) —
  unchanged from prior passes.
- `app.js` still has 38 `innerHTML` assignments against 64 `escapeHtml`
  calls — the same counts as the 2026-09-11 pass, so no new unescaped write
  was introduced. The one known non-issue (`app.js:397`, the avatar
  `initial` from `.charAt(0)`) is at the same line, unchanged.
- No CORS middleware or `Access-Control-Allow-*` header anywhere in
  `app.py` or `ace-laptimes/nginx/nginx.conf` (grepped both).
- `_load_secret_key` / `_REJECTED_SECRET_KEYS` (`app.py:33-62`) unchanged:
  no fallback, same placeholder set, 32-character minimum still enforced.
- Both Dockerfiles still drop to a non-root user for request-handling code:
  backend via `gosu` to `app` in `docker-entrypoint.sh`, frontend via
  `USER node`; `ace-laptimes/nginx/Dockerfile`'s comment explaining why its
  master process alone stays root (binds port 80; workers already run as
  the unprivileged `nginx` user) is unchanged. **No Docker daemon was
  available in this pass** (confirmed unreachable), so this is inspection
  of the Dockerfiles, not a build smoke-test — the same limitation every
  prior pass has noted.
- `nginx.conf`'s CSP (`$alt_csp`) is byte-for-byte unchanged: `script-src
  'self'` with no `unsafe-inline`/`unsafe-eval`, `style-src 'self'
  'unsafe-inline'`, `font-src 'self'`, `img-src 'self' data:`,
  `frame-ancestors 'none'`, `object-src 'none'`. No live
  `fonts.googleapis.com`/`fonts.gstatic.com` reference anywhere — the only
  matches for those hostnames are comments in `index.html`, `Dockerfile` and
  `nginx.conf` explaining the 2026-09-07 vendoring fix, not a `<link>` or
  CSP allowance.
- `.github/workflows/tray-release.yml` still has the split job structure
  (`build`: `contents: read`, every PR; `release`: `contents: write`, gated
  `if: startsWith(github.ref, 'refs/tags/v')`, `needs: build`). All three
  workflow YAML files still parse.
- `git log -p` / `-S` re-run across the full history (all 86 commits,
  two more than the 2026-09-11 pass's 84 — both are the merge and doc commit
  that landed that pass's own findings) for AWS-style keys, PEM headers,
  hardcoded passwords/tokens, connection strings, and committed `.env`/key/
  cert files — nothing found beyond the already-known rejected `SECRET_KEY`
  placeholders and the `docs/UPGRADING.md` snippet that only names the env
  var (`echo "SECRET_KEY=$(openssl rand -hex 32)" > .env`), not a value.
  `.gitignore` still ignores `.env`/`.env.*` with the `!.env.example`
  escape hatch.
- No `AGENTS.md` or similar file anywhere in the repo (checked by filename
  across the whole tree — the only `CLAUDE.md` is this one), and a keyword
  scan (`ignore previous instructions`, `you are now`, `disregard prior`,
  `system prompt`, `new instructions`) across `.py`/`.js`/`.md`/`.yml`/
  `.html` files found nothing outside this file's own audit history
  describing that check.

**One fix this pass, Low/informational — same-major-line patch bump, no CVE
yet in the audit databases.** `pip-audit` found `PyJWT==2.13.0` clean, same
as every prior pass, but PyPI carries a newer `2.14.0` (released 2026-09-11,
three days before this pass) whose changelog documents six security
advisories fixed against the `2.13.0` line — none yet reflected in
`pip-audit`'s database at the time of this scan, which is why the strict
audit stayed green throughout. Read the advisory list before bumping rather
than bumping on the version number alone: four are about HMAC key material
being supplied as a JWK/JWKS/DER/PEM blob, one is about `PyJWKClient`
following a redirect to an untrusted host, and one is about unbounded JWKS
refreshes on an unknown key id — `app.py` uses none of that surface
(`grep` for `PyJWK`/`JWKS` in `ace-laptimes/backend/app.py`: no matches; the
only calls are `jwt.encode(...)` and `jwt.decode(token, ..., algorithms=
["HS256"])` with a fixed, hardcoded algorithm allow-list). The remaining
two — stricter enforcement of RFC 7515 Appendix F's detached/compact JWS
encoding rules during decode — touch the decode path this app *does* use
with attacker-supplied tokens, so this was bumped rather than left as a
tracked item. Bumped to `2.14.0` in `ace-laptimes/backend/requirements.txt`.
Verified drop-in: no `Changed` section in the 2.14.0 changelog (only
`Security`/`Fixed`), and a manual `encode`/`decode` round-trip against the
installed 2.14.0 package in this pass produced identical output to before,
including the existing "wrong secret" rejection path. `pip-audit --strict`,
`compileall`, and `ruff` all stayed clean after the bump (see above).

No other findings this pass, Critical/High/Medium/Low. Both previously-open
Low items are unchanged and were not touched, per this pass's scope:

- **Low, open, unchanged** — actions pinned to mutable major tags rather
  than commit SHAs, across every workflow file. Deliberate per
  `dependabot.yml`.
- **Low, open, unchanged** — tray API key persisted via `QSettings` (Windows
  registry, plaintext); mitigated server-side by `scope='tray'` /
  `_acting_as_superadmin`.

Not re-litigated: the tray-version-vs-tag table under "Cutting a release" —
this pass is not a release, so `ace_tray.py`, `README.md` and
`TECHNICAL.md` were only checked for internal consistency (all three still
agree, at `1.5.0`) and left alone, since this pass touches no tag.

### Re-audit (2026-09-21, branch `claude/youthful-newton-8f70rj`)

Scheduled re-run. `main` had moved by exactly one commit since the 2026-09-14
pass (`910054c`, that pass's own PyJWT bump and doc entry, merged as
`9e46b9d`) — no other code changed, so this is a genuine re-verification
against the same application code, not a check against new behavior.

`pip-audit --strict` re-run against both `requirements.txt` files with the
exact CI invocation: **no known vulnerabilities** in either. Pins are
unchanged from 2026-09-14 and every one of them is already the newest
release available on PyPI as of this pass — checked each individually
rather than assuming: `flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn`
26.2.0, `bcrypt` 5.0.0, `PyJWT` 2.14.0 (backend); `PyQt6` 6.11.0, `requests`
2.34.2 (tray). No bump made — there was nothing to bump. `python -m
compileall ace-laptimes/backend ace-tray` and `ruff check --select
E9,F63,F7,F82,F401,F811,F841 --ignore E402` (the exact CI flags) both ran
clean.

Re-verified by reading the code directly, not by trusting the prior
write-up:

- All 45 `@app.route` declarations still carry an explicit auth decorator
  (`token_required` / `token_or_key_required` / `superadmin_required`, or a
  `@limiter.limit(...)` line ahead of one) — re-derived programmatically
  this pass (walked every route and everything decorating it) rather than by
  eye, same four intentionally-public routes: `/api/auth/register` and
  `/api/auth/login` (both rate-limited), `GET /api/invites/<token>`
  (rate-limited), and `/api/health`.
- `_visibility_clause` / `_can_view_user` (`app.py:597`/`608`) unchanged,
  still the only path `get_laptimes`, `leaderboard`, `personal_bests`,
  `progress`, `export_csv` and `export_json` read lap data through.
- `clean_text(...)` still has 16 call sites, all covered by `FIELD_LIMITS`
  (`app.py:526`); no free-text field added outside it.
- `_csv_safe` (`app.py:1865`) still wraps every text column written in
  `export_csv`.
- `app.js` still has 38 `innerHTML` assignments against 64 `escapeHtml`
  calls — the same counts as the 2026-09-11 and 2026-09-14 passes, so no
  new unescaped write was introduced. The one known non-issue (`app.js:397`,
  the avatar `initial` from `.charAt(0)`) is at the same line, unchanged.
- No CORS middleware or `Access-Control-Allow-*` header anywhere in
  `app.py` or `ace-laptimes/nginx/nginx.conf` (grepped both).
- `_load_secret_key` / `_REJECTED_SECRET_KEYS` (`app.py:33-62`) unchanged:
  no fallback, same placeholder set.
- Both Dockerfiles still drop to a non-root user for request-handling code:
  backend via `gosu` in `docker-entrypoint.sh`, frontend via `USER node`;
  `ace-laptimes/nginx/Dockerfile`'s comment explaining why its master
  process alone stays root is unchanged. **No Docker daemon was available in
  this pass** (confirmed unreachable), so this is inspection of the
  Dockerfiles, not a build smoke-test — the same limitation every prior pass
  has noted.
- `nginx.conf`'s CSP (`$alt_csp`) is byte-for-byte unchanged: `script-src
  'self'` with no `unsafe-inline`/`unsafe-eval`, `style-src 'self'
  'unsafe-inline'`, `font-src 'self'`, `img-src 'self' data:`, `frame-ancestors
  'none'`, `object-src 'none'`.
- `.github/workflows/tray-release.yml` still has the split job structure
  (`build`: `contents: read`, every PR; `release`: `contents: write`, gated
  `if: startsWith(github.ref, 'refs/tags/v')`, `needs: build`).
- `git log -p` / `-S` re-run across the full history (all 88 commits, two
  more than the 2026-09-14 pass's 86 — both are the merge and doc commit
  that landed that pass's own PyJWT bump) for AWS-style keys, PEM headers,
  hardcoded passwords/tokens, connection strings, and committed `.env`/key/
  cert files — nothing found beyond the already-known rejected `SECRET_KEY`
  placeholders. `.gitignore` still ignores `.env`/`.env.*` with the
  `!.env.example` escape hatch.
- No `AGENTS.md` or similar file anywhere in the repo (checked by filename
  across the whole tree), and a keyword scan (`ignore previous instructions`,
  `you are now`, `disregard prior`, `system prompt`, `new instructions`)
  across `.py`/`.js`/`.md`/`.yml`/`.html` files found nothing outside this
  file's own audit history describing that check.

No new findings this pass, Critical/High/Medium/Low. No dependency change
was needed — everything is already at its newest release with a clean
`pip-audit`. Both previously-open Low items are unchanged and were not
touched, per this pass's scope:

- **Low, open, unchanged** — actions pinned to mutable major tags rather
  than commit SHAs, across every workflow file. Deliberate per
  `dependabot.yml`.
- **Low, open, unchanged** — tray API key persisted via `QSettings` (Windows
  registry, plaintext); mitigated server-side by `scope='tray'` /
  `_acting_as_superadmin`.

Not re-litigated: the tray-version-vs-tag table under "Cutting a release" —
this pass is not a release, so `ace_tray.py`, `README.md` and
`TECHNICAL.md` were only checked for internal consistency (all three still
agree, at `1.5.0`) and left alone, since this pass touches no tag.

### Re-audit (2026-09-28, branch `claude/youthful-newton-65i9g2`)

Scheduled fleet-wide re-run. `main` had not moved since the 2026-09-21 pass
(this branch's `HEAD` is byte-identical to that pass's landing commit,
`c0216aa`, 92 refs reachable — no new code commit, only the merges of
`#29`/`#31` already counted at the previous pass), so this is a genuine
re-verification against the same application code, not a check against new
behavior, plus one dependency bump this pass made.

**One fix this pass — `PyJWT` 2.14.0 → 2.15.0, a decode-path security
release, reachable.** PyPI published `2.15.0` on 2026-09-23, two days after
the last pass; `pip-audit --strict` stayed clean throughout (both before and
after this bump — the advisory database has nothing against either pin), so
this was read from the changelog, not from an audit finding, the same way
the 2.14.0 bump was in the 2026-09-14 entry. Its `Security` section: "Wrap
recursion errors from deeply nested JWT payloads in `DecodeError` instead of
exposing a raw `RecursionError`." Checked reachability directly rather than
bumping on the label alone: `app.py:401`'s `_parse_token()` calls
`jwt.decode(token, app.config["SECRET_KEY"], algorithms=["HS256"])` on an
attacker-supplied `Authorization` header, and its `except` clauses
(`app.py:402-405`) catch only `jwt.ExpiredSignatureError` and
`jwt.InvalidTokenError` — neither is a superclass of `RecursionError`, so a
crafted deeply-nested token would have escaped both handlers as an unhandled
exception under 2.14.0. Low severity (an unhandled-exception 500, not the
RCE class of finding this repo has seen from `pdfjs-dist`/`react-router` in
sibling audits), but squarely on the one path this app itself calls out as
the trust boundary worth extra care (`jwt.encode(...)`/`jwt.decode(...)` are
still the only two `jwt.*`/`PyJWK*` call sites in `app.py`, re-grepped).
Bumped in `ace-laptimes/backend/requirements.txt`. Verified drop-in in a
throwaway venv built from the pinned requirements: an `encode`/`decode`
round-trip under the installed 2.15.0 produced the same payload back, and
the "wrong secret" rejection path still raises `InvalidSignatureError`
(a subclass of the `InvalidTokenError` `_parse_token` already catches).
`ace-tray/requirements.txt` needed no change — `PyQt6` 6.11.0 and `requests`
2.34.2 are still each the newest release in their line, confirmed against
PyPI directly rather than assumed.

Re-verified by reading the code directly, not by trusting the prior
write-up:

- All 45 `@app.route` declarations still carry an explicit auth decorator
  — re-derived programmatically this pass (walked every route and every
  decorator line above it, rather than eyeballing) and confirmed exactly one
  route, `health`, carries neither an auth decorator nor a `@limiter.limit`;
  the other three intentionally-public routes (`/api/auth/register`,
  `/api/auth/login`, `GET /api/invites/<token>`) each still carry an
  explicit `@limiter.limit(...)`, spot-checked by printing each one's full
  decorator stack rather than trusting the count alone.
- `_authenticate_api_key` (`app.py:327-345`) still compares against a
  64-character dummy hash when the presented key id is unknown before
  calling `hmac.compare_digest`, so a valid and an invalid key id cost the
  same amount of work — unchanged.
- `app.js` has 36 `.innerHTML` assignments against 64 `escapeHtml` calls —
  read every `.innerHTML` line individually rather than trusting the count
  from 2026-09-21 (which recorded 38): each one is still either a fixed
  string, a full `render*Page()` call, a `btn.innerHTML` save/restore pair
  around a loading spinner (`app.js:1717`/`1734`, never external data), or
  wrapped in `escapeHtml`. The one known non-issue (`app.js:397`, the avatar
  `initial` from `.charAt(0)?.toUpperCase()`) is at the same line, unchanged
  and still a single character that cannot form a tag. No
  `dangerouslySetInnerHTML`, `eval(`, `new Function`, or `document.write`
  anywhere in `app.js` or `app.py` (grepped both).
- No CORS middleware or `Access-Control-Allow-*` header anywhere in
  `app.py` or `ace-laptimes/nginx/nginx.conf` (grepped both).
- `_load_secret_key` / `_REJECTED_SECRET_KEYS` (`app.py:33-62`) unchanged:
  no fallback, same seven-entry placeholder set, 32-character minimum still
  enforced.
- The Werkzeug debugger is still opt-in only: `app.py`'s
  `if __name__ == "__main__":` block (`app.py:1933-1942`) reads `debug=`
  from `FLASK_DEBUG` and is guarded so it never executes under the
  production path — `ace-laptimes/backend/Dockerfile`'s `CMD` still runs
  `gunicorn ... app:app`, never `python app.py` or `flask run`, confirmed by
  reading the `CMD` line directly.
- Both Dockerfiles still drop to a non-root user for request-handling code:
  backend via `gosu` to `app` in `docker-entrypoint.sh`, frontend via
  `USER node`. **No Docker daemon was available in this pass** (confirmed
  unreachable), so this is inspection of the Dockerfiles, not a build
  smoke-test — the same limitation every prior pass has noted.
- `nginx.conf`'s CSP (`$alt_csp`) is byte-for-byte unchanged: `script-src
  'self'` with no `unsafe-inline`/`unsafe-eval`, `style-src 'self'
  'unsafe-inline'`, `font-src 'self'`, `img-src 'self' data:`,
  `frame-ancestors 'none'`, `object-src 'none'`. Chart.js and the two vendored
  Google fonts are still pulled into `vendor/` at build time
  (`ace-laptimes/frontend/Dockerfile`), no live third-party origin.
- `.github/workflows/tray-release.yml` still has the split job structure
  (`build`: `windows-latest`, `contents: read`, runs on every PR; `release`:
  `ubuntu-latest`, `contents: write`, gated
  `if: startsWith(github.ref, 'refs/tags/v')`, `needs: build`). No new tag
  landed since the 2026-09-21 pass (`v1.6.0` is still the newest on the
  remote), so the tray-version-vs-tag table was not re-litigated, per the
  same scoping every prior non-release pass has used.
- `git log -p` / `-S` re-run across the full history (92 commits reachable
  from all refs, four more than the 2026-09-21 pass's 88 — the four are the
  merge of `#29` (a Dependabot Actions bump) and the merge/doc commit that
  landed that pass's own findings) for AWS-style keys, PEM headers,
  hardcoded `password=`/`secret_key=`/`api_key=`-shaped literals,
  connection strings, and `.env`/key/cert file additions — nothing found
  beyond the already-known rejected `SECRET_KEY` placeholders in
  `_REJECTED_SECRET_KEYS`. `git log --all --diff-filter=A --name-only`
  grepped for `.env`/key/cert extensions still turns up nothing — no such
  file has ever been added on any branch.
- No `AGENTS.md` or similarly-named file anywhere in the repo (checked by
  filename across the whole tree), and a keyword scan (`ignore previous
  instructions`, `disregard prior`, `you are now`, `system prompt`, `new
  instructions`) across `.py`/`.js`/`.md`/`.yml`/`.html` files found nothing
  outside this file's own audit history describing that check. No suspected
  prompt-injection content found.

No new findings this pass beyond the PyJWT bump above, Critical/High/Medium/
Low. Both previously-open Low items are unchanged and were not touched, per
this pass's scope — no concrete, narrow, safe fix presented itself for
either:

- **Low, open, unchanged** — actions pinned to mutable major tags rather
  than commit SHAs, across every workflow file. Deliberate per
  `dependabot.yml`.
- **Low, open, unchanged** — tray API key persisted via `QSettings` (Windows
  registry, plaintext); mitigated server-side by `scope='tray'` /
  `_acting_as_superadmin`.

**Checks run this pass**, all against the exact CI invocation in
`.github/workflows/ci.yml`: `pip-audit --strict -r
ace-laptimes/backend/requirements.txt` and `-r ace-tray/requirements.txt`
(clean before the bump, clean after); `python -m compileall -q
ace-laptimes/backend ace-tray`; `ruff check --select E9,F63,F7,F82,F401,
F811,F841 --ignore E402 ace-laptimes/backend ace-tray`; and the thumbnail
asset cross-check between `app.js`'s lookup tables and
`ace-laptimes/frontend/assets/thumbs/*.svg` — all four green, before and
after the `PyJWT` bump. There is still no pytest/unittest suite in this repo
(`ci.yml`'s own header comment: "There is no test suite yet"), so these four
checks are the complete automated floor. No Docker daemon and no browser
were available in this pass, matching every prior pass's noted limitation —
the CSP, the Dockerfiles' `USER` directives and the debug-mode guard were
all verified by reading the code, not by a live build or a page load.

### Re-audit (2026-10-05, branch `claude/youthful-newton-7pbbmv`)

Scheduled fleet-wide re-run. `main` had not moved since the 2026-09-28 pass
(`c385305`, 99 commits reachable from all refs), so this is a re-verification
of unchanged application code. Documentation-only: no code or dependency
change was made.

- `pip-audit --strict` on both `requirements.txt` files (exact CI invocation):
  **no known vulnerabilities**. `python -m compileall` and `ruff check` with
  the CI flags: clean.
- Newer releases checked against PyPI per pin: `flask` 3.1.3, `flask-limiter`
  4.1.1, `gunicorn` 26.2.0, `bcrypt` 5.0.0, `PyQt6` 6.11.0 and `requests`
  2.34.2 are each still the newest release. **`PyJWT` 2.15.1 exists** (pinned:
  2.15.0); its changelog was read and lists a single `Fixed` entry (accepting
  trailing Base64URL `=` padding when decoding JWS segments) and no `Security`
  section, so it was not bumped. Dependabot will offer it as a normal review.
- `git log -p --all` for AWS keys, PEM headers, `ghp_`/`sk-`/`xox` tokens: no
  hits. No `.env`/`.pem`/`.key` file was ever added on any branch.
- Config re-read: no CORS layer in `app.py`; `app.run(debug=...)` sits only in
  the `__main__` block, defaults to loopback, and production runs gunicorn;
  `_load_secret_key` unchanged. Both Low items from earlier passes (actions on
  mutable major tags, tray API key in `QSettings`) are unchanged and still open.
- No `AGENTS.md` or similar file. A keyword scan only matched this file's own
  audit history describing that check.
- Not run: Docker build and browser checks (no daemon or browser available);
  there is still no pytest/unittest suite in this repo.

No new findings, no regressions.

### Re-audit (2026-10-12, branch `claude/youthful-newton-tnj0xh`)

Scheduled fleet-wide re-run. `main` (`4b29659`, 101 commits reachable from all
refs) had moved only by the 2026-10-05 doc entry and its merge, so this is a
re-verification of unchanged application code. Documentation-only: no code or
dependency change was made.

- `pip-audit --strict` on both `requirements.txt` files (CI invocation): **no
  known vulnerabilities**. `python -m compileall`, `ruff check` with the CI
  flags, and the thumbnail cross-check (15 slugs, none missing or orphaned): clean.
- PyPI per pin: `flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn` 26.2.0,
  `bcrypt` 5.0.0, `PyQt6` 6.11.0 and `requests` 2.34.2 are each still the newest
  release. `PyJWT` 2.15.1 (2026-09-28, `Fixed`-only, read on 2026-10-05) is
  still the newest; nothing with a `Security` section has been published since,
  so the 2.15.0 pin stays and Dependabot will offer 2.15.1 as a normal review.
- `git log -p --all` for AWS keys, PEM headers, `ghp_`/`xox`/`sk-`/`AIza`
  tokens and secret-shaped literals: no hits. No `.env`/`.pem`/`.key` file was
  ever added on any branch.
- Re-derived in code: all 45 `@app.route` declarations carry an auth decorator
  except the four intentionally public ones (register and login rate-limited,
  `GET /api/invites/<token>` rate-limited, `/api/health`); `add_group_member`
  is still `@superadmin_required`; no CORS layer in `app.py` or `nginx.conf`;
  `debug=` only in the `__main__` block, production runs gunicorn; backend
  drops to `app` via `gosu`, frontend `USER node`; CSP unchanged; only the two
  entrypoint/build scripts carry the executable bit. `app.js` has 35
  `.innerHTML` assignments against 64 `escapeHtml` calls (36 recorded on
  2026-09-28, counted by a different pattern; no new unescaped write).
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history.
- Both Low items (actions on mutable major tags, tray API key in `QSettings`)
  are unchanged and still open. Not run: Docker build and browser checks.

No new findings, no regressions.

### Re-audit (2026-10-19, branch `claude/youthful-newton-yc3z4t`)

Scheduled fleet-wide re-run. `main` (`822608f`, 103 commits reachable from all
refs) had moved only by the 2026-10-12 doc entry and its merge, so this is a
re-verification of unchanged application code. Documentation-only: no code or
dependency change was made.

- `pip-audit --strict` on both `requirements.txt` files (CI invocation): **no
  known vulnerabilities**. `python -m compileall`, `ruff check` with the CI
  flags and the thumbnail cross-check (16 files on disk, none missing or
  orphaned): clean.
- PyPI per pin: `flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn` 26.2.0,
  `bcrypt` 5.0.0, `PyQt6` 6.11.0 and `requests` 2.34.2 are each still the newest
  release. `PyJWT` 2.15.1 is still the newest (`Fixed`-only, read on
  2026-10-05; nothing newer published), so the 2.15.0 pin stays and Dependabot
  will offer 2.15.1 as a normal review.
- `git log -p --all` for AWS keys, PEM headers, `ghp_`/`sk-`/`xox`/`AIza`
  tokens: no hits. No `.env`/`.pem`/`.key` file was ever added on any branch.
- Config re-read: no CORS layer in `app.py` or `nginx.conf`; `app.run(debug=...)`
  sits only in the `__main__` block, production runs gunicorn; backend drops to
  `app` via `gosu`, frontend `USER node`.
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Both Low items (actions on mutable major tags, tray
  API key in `QSettings`) are unchanged and still open. Not run: Docker build
  and browser checks; there is still no pytest/unittest suite in this repo.

No new findings, no regressions.

### Re-audit (2026-10-26, branch `claude/youthful-newton-394fpm`)

Scheduled fleet-wide re-run. `main` (`14d592a`, 105 commits reachable from all
refs) had moved only by the 2026-10-19 doc entry and its merge, so this is a
re-verification of unchanged application code. Documentation-only: no code or
dependency change was made.

- `pip-audit --strict` on both `requirements.txt` files (CI invocation): **no
  known vulnerabilities**. `python -m compileall` and `ruff check` with the CI
  flags: clean.
- PyPI per pin: `flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn` 26.2.0,
  `bcrypt` 5.0.0, `PyQt6` 6.11.0 and `requests` 2.34.2 are each still the newest
  release. `PyJWT` 2.15.1 is still the newest (`Fixed`-only, read on
  2026-10-05); the 2.15.0 pin stays and the open Dependabot PR is the review.
- `git log -p --all` for AWS keys, PEM headers, `ghp_`/`sk-ant`/`xox`/`AIza`
  tokens: no hits. No `.env`/`.pem`/`.key` file was ever added on any branch.
- Config re-read: no CORS layer in `app.py` or `nginx.conf`; `debug=` only in the
  `__main__` block (production runs gunicorn); frontend `USER node`, backend
  drops via `gosu`; only the two shell scripts carry the executable bit.
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Both Low items (actions on mutable major tags, tray
  API key in `QSettings`) are unchanged and still open. Not run: Docker build
  and browser checks; there is still no pytest/unittest suite in this repo.

No new findings, no regressions.

### Fix pass (2026-10-26, branch `claude/great-maxwell-gtkz95`)

Closes both Low items every pass since 2026-09-05 carried as open.

- **Low, fixed** — actions pinned to mutable major tags. Every `uses:` in all
  three workflows is now a full commit SHA with the release as a trailing
  `# vX.Y.Z` comment, each resolved with `git ls-remote` against the tag the
  workflow already used (all lightweight tags, so no peeling needed).
  `dependabot.yml`'s comment is updated; Dependabot bumps SHA and comment
  together, so updates stay a normal review.
- **Low, fixed** — tray API key in the registry in plaintext. Moved to
  Windows Credential Manager via `keyring==25.7.0` (newest, `pip-audit
  --strict` clean). Migration and fallback paths were run against real
  `QSettings` and a fake keyring (7 cases). `tray-release.yml` bundles
  keyring's metadata and Windows backend and checks on the Windows runner
  that the Windows backend resolves. **Not verified in a real `.exe` on
  Windows** — do that by hand before the next release.

### Re-audit (2026-11-02, branch `claude/youthful-newton-pz7n9g`)

Scheduled fleet-wide re-run. `main` (`75df36a`, 106 commits reachable from all
refs) had moved only by the 2026-10-26 fix pass (#38), so this is a
re-verification of unchanged application code. Documentation-only: no code or
dependency change was made.

- `pip-audit --strict` on both `requirements.txt` files (CI invocation): **no
  known vulnerabilities**. `python -m compileall` and `ruff check` with the CI
  flags: clean.
- PyPI per pin: `flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn` 26.2.0,
  `bcrypt` 5.0.0, `requests` 2.34.2 and `keyring` 25.7.0 are each still the
  newest release. `PyJWT` 2.15.1 (`Fixed`-only, read on 2026-10-05) is still
  the newest; the 2.15.0 pin stays. `PyQt6` 6.12.0 exists (pinned 6.11.0, a
  minor); no advisory in `pip-audit`, and PyPI changelogs were not reachable
  from this sandbox, so it was not bumped. Dependabot offers both as normal reviews.
- `git log -p --all` for AWS keys, PEM headers, `ghp_`/`sk-ant`/`xox`/`AIza`
  tokens: no hits (only this file's own audit text). No `.env`/`.pem`/`.key`
  file was ever added on any branch.
- Config re-read: no CORS layer in `app.py` or `nginx.conf`; backend drops via
  `gosu`, frontend `USER node`, nginx master root by design (see its Dockerfile).
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Not run: Docker build and browser checks; there is
  still no pytest/unittest suite in this repo.

No new findings, no regressions.

### Re-audit (2026-11-09, branch `claude/youthful-newton-s221dt`)

Scheduled fleet-wide re-run. `main` (`191e7ba`, 108 commits reachable from all
refs) had moved only by the 2026-11-02 doc entry and its merge, so this is a
re-verification of unchanged application code. Documentation-only: no code or
dependency change was made.

- `pip-audit --strict` on both `requirements.txt` files: **no known
  vulnerabilities**.
- PyPI per pin: `flask`, `flask-limiter`, `gunicorn`, `bcrypt`, `requests` and
  `keyring` are each still the newest release. `PyJWT` 2.15.1 and `PyQt6`
  6.12.0 are still the only newer ones (same as 2026-11-02; no advisory in
  `pip-audit`, changelogs not re-read); pins stay, Dependabot offers them.
- `git log -p --all` for AWS keys, PEM headers, `ghp_`/`sk-ant`/`xox`/`AIza`
  tokens: only this file's own audit text. No `.env`/`.pem`/`.key` file was
  ever added on any branch.
- Config re-read: no CORS layer in `app.py` or `nginx.conf`; backend drops to
  `app` via `gosu`, frontend `USER node`.
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Not run: Docker build and browser checks; there is
  still no pytest/unittest suite in this repo.

No new findings, no regressions.

### Re-audit (2026-11-16, branch `claude/youthful-newton-d44rjm`)

Scheduled fleet-wide re-run. `main` (`99198b6`, 111 commits reachable from all
refs) had moved only by the 2026-11-09 doc entry and its merge, so this is a
re-verification of unchanged application code. Documentation-only: no code or
dependency change was made.

- `pip-audit --strict` on both `requirements.txt` files: **no known
  vulnerabilities**. `python -m compileall`, `ruff check` (0.8.4, CI flags),
  the thumbnail cross-check (15 referenced, all present) and the workflow YAML
  parse: clean.
- PyPI per pin: `flask`, `flask-limiter`, `bcrypt`, `requests` and `keyring`
  are each still the newest release; transitive `Werkzeug` resolves to 3.1.9.
  `PyJWT` 2.15.1 is unchanged (`Fixed`-only); pin stays. `PyQt6` 6.12.1 is out
  (pinned 6.11.0); the `NEWS` in both the 6.12.0 and 6.12.1 sdists was read and
  lists features and build fixes only, nothing security-related, so it was not
  bumped.
- **Recommendation, needs a human decision — `gunicorn` 26.2.0 → 27.x
  (resolved: 27.0.1 merged as #48, see 2026-11-30).** 27.0.0
  (2026-11-10) and 27.0.1 exist; the sdist changelog (`docs/content/news.md`)
  has no `Security` heading and `pip-audit` flags nothing, but 27.0.0 is a
  batch of HTTP/1.1 parser hardening squarely in the request-smuggling class:
  it rejects a `Transfer-Encoding` not ending in `chunked` (the sync worker
  used to read such a body until close), whitespace before the header colon,
  non-digit `Content-Length`, chunk data without CRLF, and control or raw
  non-ASCII bytes in the path. Mitigated here because nginx sits in front and
  re-frames requests, but worth taking. Not bumped inline: it is a major with
  a listed breaking change (400 on `Transfer-Encoding: identity`), and no
  Docker daemon was available to smoke-test the image. The open Dependabot PR
  (27.0.0) is the review; prefer 27.0.1.
- `git log -p --all` for AWS keys, PEM headers, `ghp_`/`sk-ant`/`xox`/`AIza`
  tokens: no hits. No `.env`/`.pem`/`.key` file was ever added on any branch.
- Config re-read: no CORS layer in `app.py` or `nginx.conf`; `debug=` only in
  the `__main__` block, production runs gunicorn; backend drops to `app` via
  `gosu`, frontend `USER node`; only the two shell scripts carry the
  executable bit.
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Not run: Docker build and browser checks; there is
  still no pytest/unittest suite in this repo.

No new findings beyond the gunicorn recommendation, no regressions.

### Re-audit (2026-11-23, branch `claude/youthful-newton-dxiya7`)

Scheduled fleet-wide re-run. `main` (`0fdb107`, 104 commits in this clone)
had moved by the 2026-11-16 doc entry and by #42, which adds
`ace-tray/tools/shm_probe.py`, `ace-tray/tools/README.md` and
`docs/TELEMETRY.md` (the telemetry phase 0 spike). No application code in
`app.py`, `app.js`, `nginx.conf` or either Dockerfile changed.
Documentation-only: no code or dependency change was made.

- `pip-audit --strict` on both `requirements.txt` files: **no known
  vulnerabilities**. `python -m compileall`, `ruff check` (CI flags), the
  thumbnail cross-check (15 referenced, all present) and the workflow YAML
  parse: clean.
- PyPI per pin: `flask` 3.1.3, `flask-limiter` 4.1.1, `bcrypt` 5.0.0,
  `requests` 2.34.2 and `keyring` 25.7.0 are each still the newest release;
  `Werkzeug` resolves to 3.1.9, the newest. Newer than the pins, unchanged
  since 2026-11-16: `PyJWT` 2.15.1 (`Fixed`-only), `PyQt6` 6.12.1 (`NEWS`
  read on 2026-11-16, no security content) and `gunicorn` 27.0.1. Nothing new
  was published for any pinned package this week, so no changelog needed
  re-reading.
- **Still a human decision — `gunicorn` 26.2.0 → 27.0.1** (resolved since:
  merged as #48, see 2026-11-30). Not merged:
  `main` still pins 26.2.0. Dependabot has replaced its 27.0.0 PR with #48
  (27.0.1), which is the version the 2026-11-16 entry recommended. The
  reasoning there (HTTP/1.1 parser hardening in the request-smuggling class,
  mitigated by nginx in front; a major with a listed breaking change on
  `Transfer-Encoding: identity`) is unchanged, and no Docker daemon was
  available here either to smoke-test the image. Reviewing and merging #48 is
  the action. The other open Dependabot PRs (#47 PyQt6, #33 PyJWT, #43
  `docker/login-action`, #45 Python 3.15 base image) carry no advisory.
- **`shm_probe.py` read, not assumed.** Stdlib only (`ctypes`, `argparse`,
  `csv`), opens ACE's shared-memory pages with `FILE_MAP_READ` only, writes a
  local CSV of numeric samples to a user-chosen path, makes no network call,
  and is not bundled into the tray exe (`tray-release.yml` builds only
  `ace_tray.py`). It adds no dependency and no server-side surface. If the
  telemetry work later uploads traces, that route needs the usual
  decorator, `FIELD_LIMITS` and visibility-helper review.
- Re-derived in code: 45 `@app.route` declarations, all with an auth
  decorator except the four intentionally public ones (register, login and
  `GET /api/invites/<token>` rate-limited; `/api/health`). No CORS layer in
  `app.py` or `nginx.conf`; CSP unchanged (`script-src 'self'`,
  `frame-ancestors 'none'`, `object-src 'none'`); `debug=` only in the
  `__main__` block, production runs gunicorn; backend drops to `app` via
  `gosu`, frontend `USER node`; only the two shell scripts carry the
  executable bit. Every `uses:` in the three workflows is still a full SHA.
- `git log -p --all` for PEM headers, AWS keys, `ghp_`/`sk-ant`/`xox`/`AIza`
  tokens: no hits. No `.env`/`.pem`/`.key` file was ever added on any branch.
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Not run: Docker build and browser checks; there
  is still no pytest/unittest suite in this repo.

No new findings, no regressions. The gunicorn recommendation stays open. (Resolved
since: #48, see the 2026-11-30 entry.)

### Re-audit (2026-11-30, branch `claude/youthful-newton-ygk6zx`)

Scheduled fleet-wide re-run. `main` (`5ae987d`, 103 commits in this clone)
had moved by the 2026-11-23 doc entry and by #48, the Dependabot bump of
`gunicorn` 26.2.0 → 27.0.1. No application code changed. Documentation-only:
no code or dependency change was made in this pass.

- **Resolved — `gunicorn` 26.2.0 → 27.0.1** (the human decision the
  2026-11-16 and 2026-11-23 entries left open). Merged as #48; CI on the
  merge commit was green (lint, compose, backend image build). Smoke-tested
  here outside Docker: gunicorn 27.0.1 with the backend's exact pins and the
  Dockerfile's `--workers 2 app:app` serves `/api/health` (200), refuses a
  bad login (401) and an unauthenticated lap read (401), and answers a
  request whose `Transfer-Encoding` does not end in `chunked` with 400 —
  the 27.0.0 parser hardening, in place. nginx in front only forwards
  `chunked` or `Content-Length` framing, so the listed breaking change
  (`Transfer-Encoding: identity` → 400) is not expected to reach a real
  client. Still not verified: a real `docker compose up` (no daemon here).
- `pip-audit --strict` on both `requirements.txt` files: **no known
  vulnerabilities**. `python -m compileall`, `ruff check` (0.8.4, CI flags),
  the thumbnail cross-check (15 referenced, all present) and the workflow
  YAML parse: clean.
- PyPI per pin: `flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn` 27.0.1,
  `bcrypt` 5.0.0, `requests` 2.34.2 and `keyring` 25.7.0 are each the newest
  release; `Werkzeug` resolves to 3.1.9, the newest. Unchanged since
  2026-11-16 and still without security content: `PyJWT` 2.15.1 (#33) and
  `PyQt6` 6.12.1 (#47). Nothing new was published for any pin this week.
  The other open Dependabot PRs (#43 `docker/login-action`, #45 Python 3.15
  base image) carry no advisory.
- Re-derived in code: 45 `@app.route` declarations, all with an auth
  decorator except the four intentionally public ones (register, login and
  `GET /api/invites/<token>` rate-limited; `/api/health`). No CORS layer in
  `app.py` or `nginx.conf`; CSP unchanged; `debug=` only in the `__main__`
  block, production runs gunicorn; backend drops to `app` via `gosu`,
  frontend `USER node`; only the two shell scripts carry the executable bit.
  Every `uses:` in the three workflows is still a full SHA.
- `git log -p --all` for PEM headers, AWS keys, `ghp_`/`github_pat_`/
  `sk-ant`/`xox`/`AIza` tokens: no hits. No `.env`/`.pem`/`.key` file was
  ever added on any branch.
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Not run: Docker build and browser checks; there
  is still no pytest/unittest suite in this repo.

No new findings, no regressions, nothing open that needs a human decision.

### Re-audit (2026-12-07, branch `claude/youthful-newton-u34efz`)

Scheduled fleet-wide re-run, stacked on the still-open #50 (the 2026-11-30
entry) so the two entries do not conflict; merging this PR lands both.
`main` (`5ae987d`, the merge of #48, 103 commits reachable from all refs)
has not moved since 2026-11-30, so this re-verifies unchanged application
code. Documentation-only: no code or dependency change was made.

- **`gunicorn` 27.0.1 confirmed on `main`.** `requirements.txt` at
  `5ae987d` pins `gunicorn==27.0.1`; the stale "still open" lines in the
  2026-11-16 and 2026-11-23 entries are now marked resolved. Re-smoke-tested
  outside Docker with the exact pins and the Dockerfile's `--workers 2
  app:app`: `/api/health` 200, an unauthenticated `/api/laptimes` 401,
  register 201, login 200, and both `Transfer-Encoding: identity` and
  `Transfer-Encoding: gzip` answered with 400.
- `pip-audit --strict` on both `requirements.txt` files (CI invocation):
  **no known vulnerabilities**. `python -m compileall`, `ruff check` (0.8.4,
  CI flags), the thumbnail cross-check (15 referenced, all present) and the
  workflow YAML parse: clean.
- PyPI per pin: one new release since 2026-11-30, **`bcrypt` 5.1.0**
  (2026-12-01, Dependabot #51). Its `CHANGELOG.rst` (read from the sdist)
  lists only platform changes (MSRV 1.85, Python 3.8 and Intel-macOS
  wheels dropped, free-threaded 3.15 added) and no security fix, so it was
  not bumped here; #51 is a normal review. Unchanged and still without
  security content: `PyJWT` 2.15.1 (#33), `PyQt6` 6.12.1 (#47). `flask`,
  `flask-limiter`, `gunicorn`, `requests`, `keyring` and `Werkzeug` 3.1.9
  are each the newest release.
- Re-derived in code: 45 `@app.route` declarations, all with an auth
  decorator except the four intentionally public ones (register, login and
  `GET /api/invites/<token>` rate-limited; `/api/health`). No CORS layer in
  `app.py` or `nginx.conf`; CSP unchanged; production runs gunicorn; backend
  drops to `app` via `gosu`, frontend `USER node`; only the two shell
  scripts carry the executable bit.
- `git log -p --all` for PEM headers, AWS keys, `ghp_`/`github_pat_`/
  `sk-ant`/`xox`/`AIza` tokens: no hits. No `.env`/`.pem`/`.key` file was
  ever added on any branch.
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Not run: Docker build and browser checks; there
  is still no pytest/unittest suite in this repo.

No new findings, no regressions, nothing open that needs a human decision.

### Re-audit (2026-12-21, branch `claude/youthful-newton-us7cw9`)

Scheduled fleet-wide re-run. `main` (`32fb448`, 109 commits reachable from all
refs) had moved only by the merges of the 2026-11-30 and 2026-12-07 doc
entries (#50, #52); no application code changed since `5ae987d`, so this
re-verifies unchanged code. Documentation-only: no code or dependency change.

- `pip-audit --strict` (2.10.1, CI invocation) on both `requirements.txt`
  files: **no known vulnerabilities**. `python -m compileall`, `ruff check`
  (0.8.4, CI flags), the thumbnail cross-check (15 referenced, all present)
  and the workflow YAML parse: clean.
- PyPI per pin: nothing new published since 2026-12-07. Still newer than the
  pins and still without security content (changelogs read on earlier
  passes): `bcrypt` 5.1.0 (#51), `PyJWT` 2.15.1 (#33), `PyQt6` 6.12.1 (#47).
  `flask` 3.1.3, `flask-limiter` 4.1.1, `gunicorn` 27.0.1, `requests` 2.34.2,
  `keyring` 25.7.0 and `Werkzeug` 3.1.9 are each the newest release.
- Re-derived in code: 45 `@app.route` declarations, all with an auth
  decorator except the four intentionally public ones (register, login and
  `GET /api/invites/<token>` rate-limited; `/api/health`). No CORS layer in
  `app.py` or `nginx.conf`; CSP unchanged; `debug=` only in the `__main__`
  block, production runs gunicorn; backend drops to `app` via `gosu`,
  frontend `USER node`; only the two shell scripts carry the executable bit;
  every `uses:` is still a full SHA.
- `git log -p --all` for PEM headers, AWS keys, `ghp_`/`github_pat_`/
  `sk-ant`/`xox`/`AIza` tokens: no hits. No `.env`/`.pem`/`.key` file was
  ever added on any branch.
- No `AGENTS.md` or similar file; the keyword scan found nothing outside this
  file's own audit history. Not run: Docker build and browser checks; there
  is still no pytest/unittest suite in this repo.

No new findings, no regressions, nothing open that needs a human decision.

### Re-audit (2026-12-28, branch `claude/youthful-newton-pk07rr`)

Scheduled fleet-wide re-run, stacked on the still-open #54 (the 2026-12-21
entry); merging this PR lands both. `main` (`32fb448`) has not moved, so this
re-verifies unchanged code. Documentation-only: no code or dependency change.

- `pip-audit --strict` on both `requirements.txt` files: **no known
  vulnerabilities**. `python -m compileall` and `ruff check` (0.8.4, CI
  flags): clean.
- PyPI per pin: one new release, `PyQt6` 6.12.2 (2026-12-21, Dependabot #55);
  no advisory, changelog not read, so not bumped here. `bcrypt` 5.1.0 (#51)
  and `PyJWT` 2.15.1 (#33) are unchanged and carry no security content. The
  other pins are each the newest release.
- `git log -p --all` (110 commits) for PEM headers, AWS keys, `ghp_`/
  `github_pat_`/`sk-ant`/`xox`/`AIza` tokens: no hits. No `.env`/`.pem`/`.key`
  file was ever added on any branch. No CORS layer; backend drops to `app` via
  `gosu`, frontend `USER node`; only the two shell scripts are executable.
- No `AGENTS.md` or similar file and no agent-directed text. Not run: Docker
  build and browser checks; there is still no pytest/unittest suite.

No new findings, no regressions, nothing open that needs a human decision.
