# ECU Tuning Software

Desktop ECU tuning application: load, edit and save ECU binary (BIN) files with TunerPro XDF definitions, a calibration map editor (AG-Grid) with risk highlighting. Electron + React + TypeScript (Vite for the renderer, `tsc` for the main process).

Features and usage are in [README.md](README.md). Read it when the task touches a feature; do not copy it here.

## Commands

- `npm run check` before any push: typecheck, lint, tests and build.
- `npm run dev` runs main and renderer; `npm run package:win` builds the Windows installer.
- Two lockfiles exist (`package-lock.json`, `pnpm-lock.yaml`, both from June) and `package-lock.json` is out of sync with `package.json` (`npm ci` fails). Pick one manager and delete the other lockfile before relying on CI installs; do not mix managers. `.npmrc` (npm) and `pnpm-workspace.yaml` both set a seven-day release cooldown; for a vetted urgent patch exclude the package there, do not lower the cooldown.
- Lint uses the flat config `eslint.config.cjs` (ESLint 10).

## Invariants

- ECU binaries and definition files are gitignored and must never be committed or used as fixtures; tests use synthetic data.
- This tool changes files that drive real engines. Keep risk highlighting and validation intact; never loosen them to make a test pass.

Global rules apply from `~/.claude/CLAUDE.md` and `~/.claude/rules/`.
