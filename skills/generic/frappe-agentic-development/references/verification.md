# Prove the code under test

## Allocate the environment first

1. Default to **one disposable development/test site per app under development** with
   only its required apps. For each concurrent writer reserve a distinct branch and Git
   worktree **outside any bench's `apps/`**, site/database, ports and exclusive lease.
   Use the project lock service or atomic lock directory in a shared coordination area;
   record owner, run ID, resources and expiry. Never steal a stale-looking lock. Use
   `git rev-parse --show-toplevel` and `git worktree list`, not `.git/` assumptions.
2. Prefer an isolated bench/container per writer. Separate web, socket, frontend, queue,
   Redis and asset outputs; a worktree alone doesn't isolate workers or compiled JS.
   Use approved mounts or an isolated editable install to point this runner to the
   worktree. Never repoint a shared bench. If paths, ports, migrations, caches or sites
   collide, serialize. Stop only processes you own and release only your lease.
3. Derive the dependency graph from this branch's `hooks.py` (`required_apps`),
   `pyproject.toml`, setup hooks, imports, fixtures, migration order and working CI.
   Record versions and actual topological install order: Frappe site first, then each
   hard prerequisite before its consumer. For example, if a billing extension requires
   ERPNext and the target requires the extension: Frappe → ERPNext → extension → target.
   Don't assume every app requires ERPNext. Verify with `bench --site "$SITE" list-apps`;
   bench availability is not site installation. On approved clean sites test install
   and, for schema changes, upgrade from the supported prior state. Block cycles.
4. A genuinely optional integration must load, migrate and operate without that app:
   guard imports, metadata and hooks, test absent and present configurations, and state
   unavailable behavior. If the core path cannot run without it, declare it required.

## Confirm import and browser identity

From the isolated bench root, set `SITE` to the approved disposable site, `APP` to
its Python package and `WORKTREE` to the absolute app checkout containing the package.
Use the same interpreter and working environment as the runner. For a standard Bench
layout this is a local import check; if using a source overlay, prepend its **package
parent** to `PYTHONPATH` only for the isolated processes. Don't mutate a global shell.

```bash
(
  set -eu
  : "${SITE:?}" "${APP:?}" "${WORKTREE:?}"
  export PYTHONPATH="$WORKTREE${PYTHONPATH:+:$PYTHONPATH}"
  bench --site "$SITE" list-apps
  ./env/bin/python - "$APP" "$WORKTREE" <<'PY'
import importlib, pathlib, sys
module = importlib.import_module(sys.argv[1])
source = pathlib.Path(module.__file__).resolve()
if pathlib.Path(sys.argv[2]).resolve() not in source.parents:
    raise SystemExit(f"Wrong checkout: {source}")
print(source)
PY
)
```

The subshell does not configure later commands. Use that same overlay for each actual
runner, and verify `module.__file__` inside the real test process (debugger or a local
diagnostic), web process and relevant workers. Check a changed submodule too. A standalone
import is not proof of what Bench served. Verify browser origin, site routing, built
asset revision and API target; a wrong path or stale bundle invalidates results.

## Derive a working test recipe

Start with a passing neighboring test and its CI job, pinned app and framework revisions,
lockfiles, setup action, runner source and local `--help`. Record prerequisites, cwd,
fixtures, selection syntax, test names and artifact path. Don't assume a package script,
base class, framework version or browser. If the project lacks a runner, propose a
separate setup slice based on a compatible working repo; don't claim unrun coverage.

Concrete upstream reference, **not** a universal version requirement: Frappe revision
[2df0425](https://github.com/frappe/frappe/tree/2df0425571ebbaed878eabc3edc5b7e7c3327ae0).

- [Setup action](https://github.com/frappe/frappe/blob/2df0425571ebbaed878eabc3edc5b7e7c3327ae0/.github/actions/setup/action.yml)
  provisions service dependencies, dev requirements, a test-enabled site, mail sink and
  assets for UI. Use isolated equivalents, never its sample credentials or global settings.
- [Unit base](https://github.com/frappe/frappe/blob/2df0425571ebbaed878eabc3edc5b7e7c3327ae0/frappe/tests/classes/unit_test_case.py)
  and [permission tests](https://github.com/frappe/frappe/blob/2df0425571ebbaed878eabc3edc5b7e7c3327ae0/frappe/tests/test_permissions.py)
  illustrate `UnitTestCase` and `IntegrationTestCase` from `frappe.tests`. Older apps
  may use `FrappeTestCase`. Match the target branch. Even a unit category may need a site.
- [UI job](https://github.com/frappe/frappe/blob/2df0425571ebbaed878eabc3edc5b7e7c3327ae0/.github/workflows/_base-ui-tests.yml)
  completes setup and provisions a test user per site before running against a live local
  server. Follow the app's [fixture pattern](https://github.com/frappe/frappe/blob/2df0425571ebbaed878eabc3edc5b7e7c3327ae0/playwright/support/index.js)
  and [config](https://github.com/frappe/frappe/blob/2df0425571ebbaed878eabc3edc5b7e7c3327ae0/playwright.config.js):
  authenticated storage, isolated sessions, explicit readiness and one site per worker.
- The [Bench test commands](https://github.com/frappe/frappe/blob/2df0425571ebbaed878eabc3edc5b7e7c3327ae0/frappe/commands/testing.py)
  at that revision select Playwright before Cypress by config and **can install packages
  or browsers and change framework files**. Use only in an authorized sandbox with
  approved dependencies and network policy. Otherwise use the project's provisioned
  runner or block. Disable external recording and real notifications.

At that revision these are scoped examples, **not** a batch to run blindly. Supply
existing dotted test modules and an app-relative spec path in the verified environment.
Use repo-native Cypress if that's the proven path; don't add a second framework.

```bash
bench --site "${SITE:?}" run-tests --module "${UNIT_MODULE:?}" --test-category unit
bench --site "${SITE:?}" run-tests --module "${INTEGRATION_MODULE:?}" --test-category integration
bench --site "${SITE:?}" run-ui-tests "${APP:?}" --headless --spec "${UI_SPEC:?}"
```

## Evidence checklist

- **Regression:** accept the reported failure. To prove a new test detects it, apply
  only the test and required fixtures to a disposable checkout at the pre-fix SHA, or
  reverse only the fix patch in a disposable copy. Verify import identity and the
  expected assertion fails for the right reason, then run the same test against the
  fix with equivalent fixtures. Don't revert, stash or reset shared work. If no safe
  baseline exists, disclose the missing red evidence; don't manufacture a failure.
- **Unit:** test observable boundaries such as expiry, rounding, precision, zero and
  negative amounts. **Integration:** use real persistence, reload, assert permitted
  and denied roles, Guest and owner, cross-Company isolation on list and direct ID,
  stale input, forged prices, currency mismatch, retry/rollback and cancellation.
  Exercise actual HTTP for auth/serialization. Use independent transactions synchronized
  at contention for the last slot; assert one winner and persisted effects. Restore
  user, clock and settings. Fake external responses test contracts, not live certification.
- **UI:** exercise real actions, not DOM injection. Verify confirmation after reload,
  loading, empty, error and denied states, keyboard focus and retry. Inspect desktop
  and mobile in light and dark themes; record viewport, theme, role and result. Attach
  sanitized screenshots for the matrix, including success (failure-only settings won't
  capture it). Report unsupported variants explicitly; don't waive required proof.
- **After the last edit** run the narrow changed-code tests and affected callers first,
  plus relevant lint/build and migration checks. Broaden only for an identified coverage
  gap or required CI policy. Capture actual case names, counts, failures, skips, retries,
  revision and exit. Disabled tests can return zero; lint is not test evidence. Tests
  reduce risk, not formal proof. Missing required evidence blocks acceptance.
