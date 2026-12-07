# workflows

Reusable GitHub Actions workflows for delphinus's repositories.

## release-please

Runs [release-please](https://github.com/googleapis/release-please) as the release GitHub App. It keeps a release PR open that bumps the version and `CHANGELOG.md` from Conventional Commits. Merging the PR creates the tag and the GitHub release.

The App is used instead of `GITHUB_TOKEN` because PRs and tags created with `GITHUB_TOKEN` do not trigger workflows. With the App, the release PR runs CI, and workflows triggered by the new tag (LuaRocks uploads, formula updates, builds) start as usual.

### Setup in a repository

1. Install the release App on the repository (App settings → Install App → select the repository).
2. Add the variable `RELEASE_APP_CLIENT_ID` and the secret `RELEASE_APP_PRIVATE_KEY`.
3. Add `release-please-config.json` and `.release-please-manifest.json`. For a plugin or tool without a package manifest:

   ```json
   {
     "packages": {
       ".": { "release-type": "simple" }
     }
   }
   ```

   ```json
   { ".": "1.2.0" }
   ```

   Put the current version in the manifest. The `simple` type also keeps a `version.txt`.
4. Add `.github/workflows/release.yml`:

   ```yaml
   name: Release

   on:
     push:
       branches: [ main ]

   permissions: {}

   jobs:
     release-please:
       uses: delphinus/workflows/.github/workflows/release-please.yml@main
       with:
         client-id: ${{ vars.RELEASE_APP_CLIENT_ID }}
       secrets:
         private-key: ${{ secrets.RELEASE_APP_PRIVATE_KEY }}
   ```

Before running release-please, the workflow creates the tag for any merged release PR itself, through the refs API. If release-please created the release and its tag in one REST call, GitHub would require the `workflows:write` permission whenever the commits since the previous release change a workflow file, and the App does not have that permission on purpose. release-please then attaches the release to the existing tag.

The workflow outputs `release_created`, `tag_name`, and `version`, so a later job in the same workflow can run only when a release was made. Workflows triggered by `push: tags` also run, because the tag is created by the App.

## conventional-commits

Checks that commit messages, and the PR title for pull requests, follow Conventional Commits:

```text
type(scope)!: summary
```

`scope` and `!` are optional. Types: `feat` `fix` `docs` `chore` `ci` `refactor` `test` `perf` `build` `style` `revert`. Messages starting with `Merge ` or `Revert "` (made by git and GitHub) pass.

```yaml
name: Commit messages

on:
  push:
    branches: [ main ]
  pull_request:
    types: [ opened, edited, synchronize, reopened ]

permissions: {}

jobs:
  conventional-commits:
    permissions:
      contents: read
    uses: delphinus/workflows/.github/workflows/conventional-commits.yml@main
```

Include the `edited` type so that a corrected PR title is checked again; squash merges use the title as the commit message.

This check reports problems after a push. To stop them before they are committed, use a local `commit-msg` hook with the same rule.
