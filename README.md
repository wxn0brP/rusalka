# Rusalka

A GitHub Action for deploying TypeScript projects.
Rusalka handles building your project, managing `package.json` scripts,
and deploying to a specified branch.
It also supports publishing to npm and creating versioned branches.

## Configuration

Rusalka supports **dynamic configuration** via workflow-specific files.
Instead of using action inputs, create a configuration file in the `rusalka`
directory that matches your workflow name.

The configuration file should be **TypeScript (`.ts`)**,
and should be named after your workflow. For example,
if your workflow is named `"Build"`, create either:

```
rusalka/build.ts
```

### Load Priority

When multiple file types exist for the same workflow, Rusalka loads them in the following order:

1. `.ts` (TypeScript)
2. `.js` (JavaScript)
3. `.json` (JSON)

This allows you to use TypeScript for dynamic logic or JSON for static configuration.

### Configuration Options

| Name | Type | Description | Default |
|------|------|-------------|---------|
| `files` | string[] | List of files/directories to copy | `["dist", "package.json", "LICENSE"]` |
| `branch` | string | Target branch | `"dist"` |
| `preBuildCommands` | string | Run custom commands before build | `""` |
| `postBuildCommands` | string | Run custom commands after build | `""` |
| `preBuildFn` | Function | Run custom commands before build (Only available in .ts config) | `undefined` |
| `postBuildFn` | Function | Run custom commands after build (Only available in .ts config) | `undefined` |
| `scriptsHandling` | string | Control how scripts in package.json are handled:<br>- `"retain-all"`: Retain all scripts<br>- `"remove-all"`: Remove all scripts<br>- `"keep-start"`: Keep only the "start" script<br>- `"keep-build"`: Keep only the "build" script<br>- `"custom-list"`: Provide a custom list of scripts to retain | `"remove-all"` |
| `customScripts` | string | Comma-separated list of scripts to retain (used with `scriptsHandling: custom-list`) | `""` |
| `publishToNpm` | boolean | Publish the package to npm (optional) | `false` |
| `createVersionedBranch` | boolean | If true and run on tag, also create a dist-{version} branch | `true` |
| `typeDocs` | number | Generate type docs (0 off, 1 if publishToNpm, 2 always) | `1` |
| `publishBranch` | string | Target branch for publishing type docs (if typeDocs enabled) | `"gh-pages"` |
| `destDir` | string | Destination directory for publishing type docs (if typeDocs enabled) | `""` |
| `notDeleteTests` | boolean | Do not delete ./src/test if exists | `false` |
| `syncVersion` | boolean | Synchronize version between package.json and src/version.ts | `true` |
| `dryRun` | boolean | Skip deploy to `branch`, versioned branch, npm publish and gh-pages. Auto-enabled for `pull_request` / `pull_request_target` events | `false` |

### Configuration File Example

Create a file in your repository at `rusalka/{workflow-name}.{ts,js,json}`
where `{workflow-name}` matches your workflow name in lowercase with spaces replaced by underscores.

## Example (rusalka/build.ts):

```ts
export const files = ["dist", "package.json", "LICENSE"];
export const branch = "dist";
export const preBuildCommands = "";
export const postBuildCommands = "";
export const scriptsHandling = "remove-all";
export const customScripts = [];
export const publishToNpm = true;
export const createVersionedBranch = true;
export const typeDocs = 1; // 0 off, 1 if publishToNpm, 2 always
export const publishBranch = "gh-pages";
export const destDir = "";
export const notDeleteTests = false;
export const syncVersion = true;
export const dryRun = false;
```

### Outputs

| Name | Description |
|------|-------------|
| `message` | Majestic exit message: "Rusalka is majestic" |
| `npm_tag` | NPM tag (if published): `latest`/`alpha`/`beta`/`next` |
| `typedocs`| Set to `true` if type docs were published |

## Usage

```yaml
name: Build

on:
  push:
    branches:
      - master
    tags:
      - "*"

  workflow_dispatch:

concurrency:
  group: build
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      id-token: write
    steps:
      - uses: wxn0brP/rusalka@master
        with:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }} # required to npm publish

```

### Pull request check

Add a `pull_request` trigger to validate every PR before merge:

```yaml
name: PR Check

on:
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: wxn0brP/rusalka@master
```

On `pull_request` and `pull_request_target`, Rusalka automatically switches to
dry run mode: it still builds the project to validate it, but does not push to
the deploy branch, publish to npm or publish to gh-pages.

## License

MIT
