# Contributing

## Rules

- **Every pull request has a GitHub issue.** Search the existing issues first. When no
  issue exists, open one, and then link it in the pull request with `Fixes #123`. The issue
  is where we agree on the problem before somebody reviews a solution.
- **Create your branch from `main`.**
- **Keep your pull request small and about one subject.** That makes it easier to review.
- **The title of the pull request is a [conventional commit]**, such as
  `feat: add the Trunkrs carrier`. We squash a pull request into one commit.
  The release tooling reads the title to make the release and the changelog.
- **Run the tests before you open the pull request.** A pull request with a failed test is
  not reviewed.
- **Report a security vulnerability in private.** Send an email to security@myparcel.nl, and do
  not open a public issue.
- **Please write in English**, so that everyone can understand it. An issue in Dutch is fine
  too.

## Add a carrier, a package type or a delivery type

Each of these has an `Id` enum and a `Name` enum in `src/types/`, and two maps: one from
names to IDs, and one from IDs to names. Add the new value to both enums and to both maps.
Mark a renamed value that you keep with a `@deprecated` comment, as
`src/types/carrier.ts` does.

`src/exports.spec.ts` compares the exports of the package to a snapshot. Update the
snapshot when you add an export or a value. Add a test for each helper that you add:
`vitest.config.ts` holds the coverage thresholds.

## Set up the project

You need pnpm. `devEngines` in `package.json` names the versions of Node.js and pnpm, and
pnpm downloads them.

Do not install Volta. Its `yarn` does not go through corepack, so the `packageManager`
field in `package.json` does not stop it.

```shell
pnpm install
pnpm build
```

## Run the tests

```shell
pnpm test:coverage
pnpm exec publint
```

## Using Claude

`.claude/settings.json` turns on the Claude Code plugin `external-integrations-basekit` for
MyParcel developers. Only they can read the repository that holds it. For everyone else,
Claude Code cannot load the plugin and works without it.

[conventional commit]: https://www.conventionalcommits.org/en/v1.0.0/#summary
