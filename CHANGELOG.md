# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased](../../tree/main)

_Incoming fragments: see [.changelog/unreleased/](.changelog/unreleased/)_

## [1.2.2](../../releases/tag/v1.2.2) - 2026-11-30

- build: develop with pnpm 12.23.0
- build: write the changelog fragment for this repository's own Dependabot pull requests, with the checked-out CLI
- build: check npm packages and GitHub Actions for updates with Dependabot every Monday at 09:00 UTC

## [1.2.1](../../releases/tag/v1.2.1) - 2026-11-02

- feat: title a list of dependency updates by its ecosystem and count, instead of by the Dependabot group name

## [1.2.0](../../releases/tag/v1.2.0) - 2026-10-26

- fix: run the reusable workflows on the Node the calling repository declares, instead of LTS Node, which failed a `devEngines` pin
- feat: let the caller name the reusable workflows' job, and choose their Node, with the `name`, `node-version` and `node-version-file` inputs
- build: give the moving major tag a message when releasing, so a signed-tag git config no longer stops it at the editor

## [1.1.0](../../releases/tag/v1.1.0) - 2026-10-26

- build: release the package with release-it, tagged `v<version>` with the major tag `v1` moved along
- feat: link a release section to a prefixed tag with `changelogTools.tagPrefix` in `package.json`
- fix: end `CHANGELOG.md` with a single newline after a first release, instead of a trailing blank line

## [1.0.0](../../releases/tag/v1.0.0) - 2026-10-26

- feat: move the changelog and release scripts shared by `branchtrack` and `branchtrack-frontend` into one CLI, with reusable workflows and agent skills
