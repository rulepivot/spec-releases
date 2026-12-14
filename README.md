# RulePivot spec releases

The files every RulePivot SDK is tested against, built from the RulePivot spec. Today a release
holds the test cases.

## A release

Each release `v<version>` has two files:

- `rulepivot-spec-<version>.zip`: the files, each at its path in the spec.
- `rulepivot-spec-<version>.zip.sha256`: the zip's SHA-256, in the form `sha256sum -c` reads.

The tag `v<version>` points at a commit that holds the same files unzipped, so you can browse a
version or compare two. A published release never changes.

## What it holds

`test-cases/v1/cases/<topic>/<status>/<name>.json`: one test case per file, with an artifact, an
input, and the outcome every implementation must produce when `artifactSchemaVersion` is 1.
`<status>` is that outcome, `passed` or `failed`, and `<topic>` names the part of the evaluation
rules it tests.

## Download

```sh
version=1.0.4
base="https://github.com/rulepivot/spec-releases/releases/download/v$version"
curl -fsSLO "$base/rulepivot-spec-$version.zip"
echo "<sha256>  rulepivot-spec-$version.zip" | sha256sum -c -
unzip -q "rulepivot-spec-$version.zip"
```

Pin the version and its SHA-256 in your own repository, as above. The `.sha256` file comes from the
same place as the zip, so it shows that a download is complete, not that the zip is the one you
expect.

## Changes

Only the release workflow writes here. Each release replaces every file except this README, so a
change belongs in the spec.
