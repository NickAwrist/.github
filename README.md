# Shared GitHub Actions workflows

Reusable workflows and composite actions shared across `NickAwrist` repositories.

## Actions

- `NickAwrist/.github/.github/actions/setup-bun@main`: Resolves Bun version from `packageManager` in `package.json` (or explicit input), caches `~/.bun/install/cache`, and installs with `bun install --frozen-lockfile`.
- `NickAwrist/.github/.github/actions/setup-browser@main`: Runs `setup-bun`, resolves the Playwright version from `node_modules`, caches `~/.cache/ms-playwright`, and installs Chromium.

## Reusable workflows

- `NickAwrist/.github/.github/workflows/ts-ci.yml@main`: Portable `check` job (`fetch-depth: 0` by default so contract checks can compare against `origin/main`), optional `browser` job, and optional `linux` sandbox job.
- `NickAwrist/.github/.github/workflows/ts-nightly.yml@main`: Scheduled or manual soak tests (`--rerun-each=5`) and optional browser `performance` check. Scheduled runs skip automatically when `HEAD` matches the last completed nightly run on the branch (callers must grant `permissions: { contents: read, actions: read }`).
- `NickAwrist/.github/.github/workflows/ios-ci.yml@main`: Generates the Xcode project with XcodeGen when `ios/project.yml` is present (using CI placeholder `IOS_TEAM_ID` and `IOS_BUNDLE_PREFIX`), then runs `xcodebuild test` with shared `-derivedDataPath`, optional `test-args`, and an optional secondary build scheme.
