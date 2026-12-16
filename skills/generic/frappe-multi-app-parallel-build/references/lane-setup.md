# Lane setup

Placeholders: `<bench>` bench root, `<app>` app name, `<lane>` lane name.

## Worktree

```bash
git -C <bench>/apps/<app> fetch origin
git -C <bench>/apps/<app> worktree add <scratch>/worktrees/<lane> -b <branch> origin/main
```

Never switch branches in, stash in or edit the main checkout while its owner lane is live.
Stale uncommitted edits you did not make: `git stash push -u -m "stale-before-<lane>"`, once;
never `reset --hard` or `clean`.

## Make bench use the worktree

Prefix every bench command with `PYTHONPATH=<worktree>` and validate first:

```bash
PYTHONPATH=<worktree> <bench>/env/bin/python -c "import <app>,frappe;print(<app>.__file__)"
```

The printed path must be inside the worktree. If not, stop.

## Site, lock, port

- One test site per lane: `<site-prefix>-<lane>.localhost`, created from a backup of the base
  site (same encryption key), with `allow_tests` and `developer_mode` set, then migrated.
- One lock file per site. macOS has no `flock`; use `lockf -k <lock> <command>`.
- Hold the lock only for the writing step: migrate, tests, scripts that write records,
  browser sessions that create data. Never hold it with a timer. Read-only sessions need none.
- Check which process owns a port before using it. Stop only processes you started.
  Serve with `bench --site <site> serve --port <port> --noreload` when a screenshot is needed.

## Install order for a fresh site

Upstream apps first (framework, ERP, domain apps), then the platform app, then the apps that
consume it, in the order each README declares. Each README lists dependencies and the exact
branch or ref to install.

## Shared checkout safety

Every site imports the same working tree, so an uncommitted edit is live for all sites.
- Create a module before any hook points at it.
- A new DocType's `.json` is live the moment it is saved: write `__init__.py` and the controller
  first, then the JSON.
- Run `python -c "import <app>.hooks"` before saving hook or loader files.
- If a migrate fails inside another app, rerun it once: another lane may have been mid-write.

## Test runs

```bash
lockf -k <lock> <bench>/env/bin/bench --site <site> run-tests --app <app>
lockf -k <lock> <bench>/env/bin/bench --site <site> purge-jobs --site <site>
```

Report counts exactly as printed. Do not extrapolate from a module run to the whole app.
