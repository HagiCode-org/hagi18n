# Hagi18n - Agent Configuration

## Root Configuration

Inherits all behavior from `/AGENTS.md` at the monorepo root. Local rules extend or override the root file for this repository.

## Project Context

`@hagicode/hagi18n` is a reusable YAML locale maintenance toolkit for HagiCode projects. It supports auditing, syncing, pruning, and validating locale trees across HagiCode repositories. Published on npm.

## Working Directory

Run commands from `repos/hagi18n/`.

## Key Commands

```bash
pnpm install
pnpm run build
pnpm test
pnpm run lint
pnpm run format:check
pnpm run dev <command>   # run the CLI from source via vpx (src/cli.ts)
pnpm run pack:check    # verify npm tarball contents (also run in CI and publish)
pnpm run check:registry  # fail on non-npmjs tarballs or mirror hosts (also run in CI and publish)
```

Requires Node.js 24 or newer. CI runs `pnpm run check:registry`, `pnpm test`, `pnpm run build`, and `pnpm run pack:check` on Linux and Windows (the macOS entry in `.github/workflows/ci.yml` is paused).

## Key Paths

- `src/`: CLI (`cli.ts`) and library source (`index.ts` public exports, `config.ts`, `locale-toolkit.ts`, `locale-name.ts`, `version.ts`); tests in `src/__tests__/`
- `scripts/`: npm publish helpers (`verify-package.mjs`, `prepare-dev-version.mjs`, `verify-release-version.mjs`, `verify-npm-publish-prereqs.mjs`) and the registry mirror guard `check-registry-neutrality.mjs` (`check:registry`)
- `skills/hagi18n/SKILL.md`: AI-oriented skill documentation
- `dist/`: published build output

## Agent Guidelines

- Treat this as a published npm package; avoid breaking changes without version bumps.
- Keep the `hagi18n audit | sync | prune | doctor | report` command surface stable (plus the `info` runtime-info command).
- Publishing is workflow-driven (`npm-publish.yml`): every push to `main` publishes a `dev` dist-tag prerelease, a published non-prerelease GitHub release publishes `latest` after the tag matches the package version; do not publish by hand. Release drafts come from `release-draft-action.yml`; `release-publish-scheduled.yml` publishes the newest draft every day at 00:00 Pacific time and dispatches `npm-publish.yml` for its tag.
- Keep `main` as the only source: `.gitea/workflows/sync-main.yml` on the NAS keeps GitHub's `main` following the NAS `main` (fast-forward only). Commit and push to `origin` (the NAS); do not push to GitHub yourself.
- `hagi18n.yaml` options (`auditBaseLocales`, `auditIdenticalAllowlist`, `doctor.*`) are documented in `README.md` and `README_cn.md`; keep both option references in sync when changing config behavior.
- For AI-oriented i18n guidance, consult `skills/hagi18n/SKILL.md`.
- If changing locale file conventions, update all consuming HagiCode repos.

## References

- `README.md`
- `README_cn.md`
- `skills/hagi18n/SKILL.md`

## Package management

- The repository uses pnpm, pinned in `package.json` `packageManager`. Run `corepack enable` once, then `pnpm install`. `pnpm-lock.yaml` is the only lockfile; do not commit `package-lock.json`.
- Settings live in `pnpm-workspace.yaml`. `allowBuilds` lists the dependencies whose install scripts may run (reviewed individually, `false` means reviewed and denied); review any new dependency that has an install script and add it there.
- A local registry mirror belongs in `~/.npmrc` only. Never commit a `registry=` line or a mirror URL; `pnpm run check:registry` (also run in CI) fails on any non-`registry.npmjs.org` `tarball` in the lockfile and on mirror hosts in tracked files.
- Undeclared imports fail under pnpm's strict layout: declare the package instead of hoisting it.
