# `jsenml-jackson2` - Agent Instructions

Jackson 2 backends of JSenML: `jsenml-json-jackson2`, `jsenml-cbor-jackson2`.

## Design Rules

- Main sources are Java 8 (`--release 8`) and `module-info.java` is in `src/main9/java`, compiled with Java 9 into a
  multi-release JAR. Never use Java 9+ API or syntax in main sources (`List.of`, `var`, records, switch expressions,
  pattern matching for `instanceof`, `@Serial`, ...). Tests are Java 17.
- Backends must produce identical output to other backends. Shared behavior is tested by extending
  `AbstractSenml<Format>CodecTest`, copied with `RfcExamples` from the tests of `jsenml-facade` - put new shared
  behavior there and update the copies here, not in backend tests.
- Jackson 2 (`com.fasterxml.jackson`) only. Class names follow the `Jackson*` convention, in
  `io.github.jsenml.<format>.jackson2` packages.
- No Java records in public API.

## Documentation

- `README.md` stays short: overview, installation and a few minimal use cases.
- Full documentation is in `docs/`, published to the GitHub wiki (`.github/workflows/wiki.yml`). Update the affected
  pages in the same change as the behavior they describe; link pages as `./Page.md`, pages of other repositories as
  `https://github.com/jsenml/<repository>/wiki/<Page>` and files outside `docs/` with absolute GitHub URLs.

## Build

```shell
./gradlew  # default: spotlessApply build (preferred)
```

`jsenml-facade` is resolved from Maven Central, its version is in `gradle/libs.versions.toml`. To build against its
local changes, publish it with `./gradlew publishToMavenLocal` and add `mavenLocal()` to the repositories in
`settings.gradle.kts`.

Let `spotlessApply` handle all formatting - never format manually.

## Coding Rules

- Always use braces for `if`/`for`/`while`, even for single statements.
- No self-explaining comments - only add comments for non-obvious context.

## Test Conventions

- No `// given`, `// when`, `// then` section comments.
- Cover both positive and negative cases.
