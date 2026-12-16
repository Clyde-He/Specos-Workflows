# Specos Workflows

Shared automation and project scaffolding for Specos repositories.

This repository currently provides:

- A reusable GitHub Actions workflow for Developer ID signing, Apple notarization, and GitHub Releases.
- A reusable GitHub Actions workflow that builds and tests a macOS app on each pull request.
- A macOS app template with `AGENTS.md`, `.gitignore`, CI, release configuration, documentation, and setup scripts.

The repository contains no certificates, App Store Connect private keys, or caller application source.

## Reusable macOS release

An app repository keeps a thin caller workflow:

```yaml
name: Release

on:
  push:
    tags:
      - "v*-build.*"
  workflow_dispatch:
    inputs:
      tag:
        description: "Existing release tag, such as v1.0-build.1"
        required: true
        type: string

permissions:
  contents: write

jobs:
  release:
    uses: Clyde-He/Specos-Workflows/.github/workflows/macos-notarized-release.yml@v1.8.0
    with:
      app_name: Example App
      project_path: Example App.xcodeproj
      scheme: Example App
      expected_bundle_id: design.specos.example
      release_tag: ${{ github.event_name == 'workflow_dispatch' && inputs.tag || github.ref_name }}
      apple_team_id: ${{ vars.APPLE_TEAM_ID }}
    secrets:
      developer_id_certificate_base64: ${{ secrets.DEVELOPER_ID_CERTIFICATE_BASE64 }}
      developer_id_certificate_password: ${{ secrets.DEVELOPER_ID_CERTIFICATE_PASSWORD }}
      apple_development_certificate_base64: ${{ secrets.APPLE_DEVELOPMENT_CERTIFICATE_BASE64 }}
      apple_development_certificate_password: ${{ secrets.APPLE_DEVELOPMENT_CERTIFICATE_PASSWORD }}
      developer_id_provisioning_profiles_base64: ${{ secrets.DEVELOPER_ID_PROVISIONING_PROFILES_BASE64 }}
      app_store_connect_key_id: ${{ secrets.APP_STORE_CONNECT_KEY_ID }}
      app_store_connect_issuer_id: ${{ secrets.APP_STORE_CONNECT_ISSUER_ID }}
      app_store_connect_private_key: ${{ secrets.APP_STORE_CONNECT_PRIVATE_KEY }}
```

The reusable workflow checks out and releases the caller repository. It does not copy or read anything under `templates/`.

Before archiving, it runs the tag's tests with the Xcode that builds the release: the scheme's tests when the scheme has test targets, and `swift test` when the repository root has a `Package.swift`. Pull requests already run CI, but `main` is not branch-protected, so this also catches code that reached `main` without one. A failing test publishes nothing. Set `test: false` or `swift_test: false` to skip either.

The caller must grant `contents: write`; a reusable workflow cannot elevate the caller's token permissions.

The workflow builds on GitHub's `xcode-27` runner and requires Xcode 27, so a release is built with the macOS 27 SDK. That runner image is still a GitHub preview; to build on your own Mac instead, see [Self-hosted runners](#self-hosted-runners). A caller that must stay on Xcode 26 can set:

```yaml
      runner: macos-26
      minimum_xcode_major: 26
```

Apps with capabilities that require Developer ID provisioning profiles, such
as App Groups, should also set:

```yaml
      allow_provisioning_updates: true
```

The workflow then uses an Apple Development identity to create the
development-signed archive and the App Store Connect authentication key to let
Xcode create or download the required profiles. Xcode exports that archive with
the Developer ID identity. Callers without those capabilities keep the default
manual-signing path.

Apps that need build inputs that are not in git, such as a framework downloaded from one of the repository's own releases, can set:

```yaml
      setup_script: scripts/ci-setup.sh
```

The workflow runs that executable script from the repository root after selecting Xcode and before testing and archiving, with `GH_TOKEN` set to the job's token so `gh release download` can read the caller repository's private releases. The token carries the caller's `contents: write` permission. A failing script publishes nothing, so a script that has a fallback, such as a public build without some feature, should fail in CI instead of shipping it.

Apps that compile Metal source on runner images where the optional toolchain is
not preinstalled should also set:

```yaml
      download_metal_toolchain: true
```

### Caller configuration

Create this repository variable:

- `APPLE_TEAM_ID`

Create these repository secrets:

- `DEVELOPER_ID_CERTIFICATE_BASE64`
- `DEVELOPER_ID_CERTIFICATE_PASSWORD`
- `APP_STORE_CONNECT_KEY_ID`
- `APP_STORE_CONNECT_ISSUER_ID`
- `APP_STORE_CONNECT_PRIVATE_KEY`

Configure them interactively from a trusted local checkout:

```bash
./scripts/configure-release-secrets.sh Clyde-He/Example-App
```

For apps that enable `allow_provisioning_updates`, also configure:

- `APPLE_DEVELOPMENT_CERTIFICATE_BASE64`
- `APPLE_DEVELOPMENT_CERTIFICATE_PASSWORD`
- `DEVELOPER_ID_PROVISIONING_PROFILES_BASE64`

Pass the corresponding `.p12` to the setup helper:

```bash
./scripts/configure-release-secrets.sh Clyde-He/Example-App \
  --with-apple-development-certificate \
  --with-developer-id-profiles
```

Enter every Developer ID provisioning profile required by the exported app and
its embedded extensions. The helper packs them into one compressed repository
secret; the workflow validates and installs them, then performs a manual export
with the caller's Developer ID certificate.

If the caller resolves private Swift packages over HTTPS, also pass the
optional workflow secret:

```yaml
      swift_package_token: ${{ secrets.SWIFT_PACKAGE_TOKEN }}
```

Configure it together with the release credentials:

```bash
./scripts/configure-release-secrets.sh Clyde-He/Example-App \
  --with-swift-package-token
```

Use a fine-grained token limited to the package repositories with read-only
Contents access.

### Sparkle updates

Apps that ship [Sparkle 2](https://sparkle-project.org) updates can publish
each release to a Cloudflare R2 bucket by also setting:

```yaml
      sparkle_r2_bucket: specos-update
    secrets:
      sparkle_private_key: ${{ secrets.SPARKLE_PRIVATE_KEY }}
      r2_account_id: ${{ secrets.R2_ACCOUNT_ID }}
      r2_access_key_id: ${{ secrets.R2_ACCESS_KEY_ID }}
      r2_secret_access_key: ${{ secrets.R2_SECRET_ACCESS_KEY }}
```

The workflow reads `SUFeedURL` and `SUPublicEDKey` from the exported app,
signs the notarized ZIP with `generate_appcast` from the app's resolved Sparkle
package, adds it to the existing feed, and uploads the ZIP and then the feed.
The bucket must be served at the root of the `SUFeedURL` host, so
`https://updates.specos.design/needle/appcast.xml` is stored as
`needle/appcast.xml`. The release notes file becomes the update's Markdown
description, without its `## Installation` section: users updating from inside
the app do not need download instructions, which stay in the GitHub Release.

A missing credential, a private key that does not match `SUPublicEDKey`, or an
unsigned feed item stops the job before the GitHub Release is published.

Configure the Sparkle key and R2 secrets for a caller with:

```bash
./scripts/configure-sparkle-secrets.sh Clyde-He/Example-App \
  --bundle-id design.specos.example
```

The R2 token is entered once and reused from the login Keychain for later
apps. See [docs/setup.md](docs/setup.md#sparkle-updates).

### Release contract

- The archive scheme is shared and committed.
- The Release configuration enables Hardened Runtime.
- Apps that require Developer ID provisioning profiles enable
  `allow_provisioning_updates`, provide an Apple Development identity, and
  provide Developer ID profiles for the app and embedded extensions.
- Tags use `vMARKETING_VERSION-build.CURRENT_PROJECT_VERSION`.
- The tag exists and points to the commit being built.
- Missing credentials, invalid metadata, an invalid signature, or rejected notarization stops publication.
- The tag's tests pass before it is archived.
- `.github/release-notes.md` is used when present; otherwise GitHub-generated notes are used. Its `## Installation` section appears only in the GitHub Release, not in the Sparkle update.

## Reusable macOS CI

An app repository keeps a thin caller workflow:

```yaml
name: CI

on:
  pull_request:
    paths-ignore:
      - "**/*.md"
      - "docs/**"

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    uses: Clyde-He/Specos-Workflows/.github/workflows/macos-ci.yml@v1.8.0
    with:
      project_path: Example App.xcodeproj
      scheme: Example App
```

It runs on pull requests that change more than Markdown files and `docs/`. The release workflow builds and tests the tag again before publishing, so a run on every push to `main` would repeat that work on macOS runners.

On each runner in `runners`, the workflow builds the Debug configuration and runs its tests if the scheme has test targets, then builds the Release configuration, with code signing off. If the repository root has a `Package.swift`, it also runs `swift test` with the same Xcode; that run is not checked for warnings. It then fails on any warning in the caller's own source files; warnings inside Swift package dependencies are ignored. By default it runs on `xcode-27` only, the Xcode that builds releases. Add `macos-26` to `runners` only if the app must still build with Xcode 26; assets that need Xcode 27, such as an Icon Composer 27 `.icon`, fail there with an `actool` exception. Swift package resolution runs in its own step with a 5-minute timeout, so a hung resolution fails early. Failed tests upload their result bundle as an artifact.

| Input | Default | Purpose |
|---|---|---|
| `runners` | `["xcode-27"]` | JSON array of runner labels, one build per Xcode |
| `test` | `true` | Run the scheme's tests in Debug when it has test targets |
| `swift_test` | `true` | Run `swift test` when the repository root has a `Package.swift` |
| `build_release` | `true` | Also build the Release configuration |
| `warnings_as_errors` | `true` | Fail on warnings in the caller's own source files |
| `setup_script` | none | Executable script, relative to the repository root, that prepares untracked build inputs; runs before package resolution with `GH_TOKEN` set |

Pass `swift_package_token` under `secrets` when the app depends on private Swift packages. A repository that needs more than this adds its own jobs beside `build` in the same caller workflow.

## Self-hosted runners

Both workflows can run on your own Mac. Register a runner in each caller repository with a label of your choice, such as `specos-xcode-27`, then pass it to CI as `runners: '["specos-xcode-27"]'` and to the release as `runner: specos-xcode-27`. Use self-hosted runners only for private repositories: in a public repository, a pull request from a fork would run its code on your machine.

The machine has to provide what GitHub's images preinstall:

- An Xcode selected with `xcode-select`, with its license accepted. The release can use another installed Xcode through `xcode_path`.
- The Metal toolchain, installed with `xcodebuild -downloadComponent MetalToolchain`, when the app or one of its Swift packages compiles Metal source. CI has no step that downloads it.
- GitHub CLI (`gh`) on the runner's `PATH`, which the release uses to publish. CI does not use it, so a passing CI run does not show that it is there; the release checks for it before building.
- The tools that the caller's `setup_script` uses.
- The runner running as a LaunchAgent in a logged-in user session, not as a LaunchDaemon, so tests and code signing can reach the user's session and keychains.

On a machine that persists between jobs, the release keeps its changes to the job:

- `xcode_path` selects Xcode through `DEVELOPER_DIR` for the job only, so the machine's selected Xcode stays unchanged and the job needs no `sudo`.
- The temporary signing keychain goes first in the user's keychain search list, and cleanup deletes it, which also removes it from the list; the login keychain stays searchable throughout. The release fails unless that keychain holds a valid `Developer ID Application` identity for the team.
- Developer ID provisioning profiles that are already installed are used and left in place; cleanup removes only the profiles that the job installed.
- Profiles that Xcode downloads with `allow_provisioning_updates`, the Metal toolchain and Swift package caches stay on the machine. A runner that is killed before cleanup leaves its keychain entry until that runner's next release.

Run one release at a time on a machine. Every runner on it shares the user's keychain search list, so two releases that overlap can drop or use each other's signing keychain. Keep other identities for the same team, such as another `Developer ID Application` certificate or, with `allow_provisioning_updates`, an `Apple Development` certificate, out of the user's own keychains, or signing can pick one of them or stop at a keychain prompt.

While a release runs, any process of that user can use its unlocked signing keychain, so run only trusted workflows and tools under the runner's account.

## Create a macOS app repository

Generate a new repository working tree from `templates/macos-app`:

```bash
./scripts/new-macos-app.sh \
  --name "Example App" \
  --bundle-id "design.specos.example" \
  --destination "/path/to/Example-App"
```

Optional `--project` and `--scheme` arguments override the default `Example App.xcodeproj` and `Example App` names.

The generator copies only the macOS app template, resolves its placeholders, and initializes a local Git repository. It does not copy the reusable workflow implementation.

## Repository layout

```text
.github/workflows/
  macos-ci.yml
  macos-notarized-release.yml
templates/
  macos-app/
scripts/
  new-macos-app.sh
  configure-release-secrets.sh
  configure-sparkle-secrets.sh
docs/
  setup.md
```

See [docs/setup.md](docs/setup.md) for signing credentials and rollout guidance.
