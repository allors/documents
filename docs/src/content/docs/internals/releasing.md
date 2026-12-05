---
title: "Releasing"
description: "Build, test and pack with Task, how the version is stamped, and how a tag publishes the packages."
audience: "Maintainers"
kind: "How-to guide"
status: "Current"
sidebar:
  order: 2
---

> **Status: Current.** How-to guide for maintainers.

This guide covers building, testing and packing the solution, and how a release reaches
nuget.org.

## Build

Install the [.NET 10 SDK](https://dotnet.microsoft.com/download). If you use
[Task](https://taskfile.dev), run these commands from the repository root.

- `task` or `task ci` — build, test and pack
- `task test` — build and run tests
- `task pack` — create the NuGet packages in `artifacts/nuget`
- `task clean` — clean build outputs

To build, test and pack a Release configuration directly with the .NET SDK, run the following
commands from the repository root. The last command writes all four packages and their symbol
packages to `artifacts/nuget`.

```sh
dotnet build src/Documents.slnx -c Release
dotnet test src/Allors.Documents.Tests -c Release --no-build
dotnet pack src/Documents.slnx -c Release --no-build --output artifacts/nuget
```

Versioning is handled by [Nerdbank.GitVersioning](https://github.com/dotnet/Nerdbank.GitVersioning) (`version.json`).

## Release

Pushing a tag `vX.Y.Z` or `vX.Y.Z-rc.N` runs `release.yml`: it builds, tests and packs, publishes the four packages to nuget.org through [trusted publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing) from the `nuget-release` environment, and creates a GitHub release. The package version comes from `version.json`, so set it to the tag's version before tagging.
