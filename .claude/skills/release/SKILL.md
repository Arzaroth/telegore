---
name: release
description: Cut a telegore release, from the changelog to the tag.
---

A release is a tag. Blood programs depend on the library through it, so there is
nothing to build or upload.

1. Land the work through PRs. Run `mise run audit` and `mise x -- .repo/test`. On a
   quiet machine run `mise run timing`, and release nothing while it finds a leak.
2. On a topic branch, move Unreleased in CHANGELOG.md under the version and date.
   Bump `version` in package.blood and in `Options` in src/client/client.blood.
3. End the commit with `Decision: DEC-20261230-d10f38` and one
   `Brain-unchanged: <page> | Version bump` line for each of
   brain/architecture/shape.md and brain/features/calls.md.
4. Merge the PR once it is green.
5. Tag the merged commit `vX.Y.Z`, push the tag to GitHub and create the GitHub
   release with that part of the changelog.
6. Check that a small program elsewhere can depend on the tag and builds.
