# Project: Spine Annotations

## Overview

Spine Annotations is a library of annotation types used across the Spine SDK. They mark
the stability and the intended audience of an API, and the code that is generated or
modified by tools. It is published as `io.spine:spine-annotations`.

## Architecture

Role in the org: a foundational **library** at the bottom of the dependency graph.

- A single Gradle module with sources in Kotlin, all in the `io.spine.annotation` package.
- The project must not have production dependencies on other Spine artifacts.
  `base-libraries` and `logging` both depend on it, so such a dependency could
  make a cycle between the repositories. `testlib` is a test-only dependency.
- The build uses the `module` script plugin rather than `jvm-module`, because the latter
  adds Guava and Protobuf to the `api` dependencies of the published artifact.
- `module.gradle.kts` resolves the published `spine-annotations`, which `testlib` brings
  transitively, to this project, so that tests run against the classes built here.
- Most Spine artifacts depend on these types, so removing or renaming them, or narrowing
  their targets or retention, is a breaking change.
- The simple name of `Generated` must not change: JaCoCo relies on it when excluding
  the generated code from the coverage.

Read [`.agents/guidelines/jvm-project.md`](../.agents/guidelines/jvm-project.md) for the
build stack, coding style, tests, and versioning.
