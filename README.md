# faster-ci

Agent skill for making CI and local check scripts faster without checking less.

Measures where the time goes first, changes one thing at a time, and proves both that the result is faster (on a real warm run) and that it still catches everything it caught before.

## Install

```bash
npx skills add ferdousbhai/faster-ci
```

Or clone directly into your agent skills directory:

```bash
git clone https://github.com/ferdousbhai/faster-ci ~/.agents/skills/faster-ci
```

## What's inside

- `SKILL.md` - the core method: measure local + CI, find the real cause, parallelize safely, prove the fix, and report honest before/after numbers.
- `scripts/ci-times` - prints per-job queue wait, run time, and per-step median/slowest times from recent GitHub Actions runs (requires `gh`, read-only).
- `scripts/repeat` - runs a command `N` times pinned to fewer cores and under CPU load to catch timing flakes (`-n`, `-c`, `-l`, `-x`).
- `references/causes.md` - common CI bottlenecks with confirming evidence, fixes, and how each fix backfires (linking with `lld`, LTO on unshipped test binaries, `--tmpfs /tmp` caveats, stale `setup-go` caches, Arch ARM `pacman -Rdd` vs `IgnorePkg`, etc).
- `references/r2-sccache.md` - Cloudflare R2 + `sccache` via [`ferdousbhai/setup-r2-sccache`](https://github.com/ferdousbhai/setup-r2-sccache), hybrid vs pure-R2 job layout, and Arch sysroot isolation.
- `references/changed-only.md` - path/package selection rules and the safety nets needed so skipped checks never silently read green.
- `references/flaky.md` - reproducing, diagnosing, and proving fixes for intermittent failures exposed by speedups.
- `references/many-repos.md` - running the method across several repositories in parallel worktrees.
