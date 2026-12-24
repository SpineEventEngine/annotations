[![Ubuntu build][ubuntu-build-badge]][gh-actions]
[![codecov][codecov-badge]][codecov] &nbsp;
[![license][license-badge]][license]

# Spine Annotations

This repository contains the annotation types used across the Spine SDK. They tell how
an API is meant to be used, and mark the code that is generated or modified by tools.

| Annotation           | Meaning                                                                        |
|----------------------|--------------------------------------------------------------------------------|
| `@Internal`          | Not a part of the public API, even if accessible.                              |
| `@SPI`               | A Service Provider Interface, meant for extending the framework.               |
| `@Beta`              | A public API that may change incompatibly, or be removed, in a future release. |
| `@Experimental`      | A public API that may change at any time, with no stability guarantees.        |
| `@TestOnly`          | Intended for use only in test code.                                            |
| `@VisibleForTesting` | More visible than necessary, only for the sake of tests.                       |
| `@Generated`         | Created by a code generator.                                                   |
| `@Modified`          | Created by one code generator, and then modified by another.                   |
| `@GeneratedMixin`    | An interface that adds behavior to the generated code implementing it.         |

All the types belong to the `io.spine.annotation` package.

## Gradle dependency

To use Spine Annotations in your Gradle project:

```kotlin
dependencies {
    implementation("io.spine:spine-annotations:$version")
}
```

## History

The annotations used to be a module of the [`base-libraries`][base-libraries] repository.
The commits made there are preserved in the history of this repository. In the messages of
these commits, the numbers of pull requests and issues refer to `base-libraries`.

[base-libraries]: https://github.com/SpineEventEngine/base-libraries
[codecov]: https://codecov.io/gh/SpineEventEngine/annotations
[codecov-badge]: https://codecov.io/gh/SpineEventEngine/annotations/branch/master/graph/badge.svg
[license-badge]: https://img.shields.io/badge/license-Apache%20License%202.0-blue.svg?style=flat
[license]: https://www.apache.org/licenses/LICENSE-2.0
[gh-actions]: https://github.com/SpineEventEngine/annotations/actions
[ubuntu-build-badge]: https://github.com/SpineEventEngine/annotations/actions/workflows/build-on-ubuntu.yml/badge.svg
