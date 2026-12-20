<h1 align="center">JSenML Jackson 2</h1>

<p align="center">
  <a href="https://github.com/jsenml/jsenml-jackson2/actions/workflows/ci.yml"><img src="https://github.com/jsenml/jsenml-jackson2/actions/workflows/ci.yml/badge.svg" alt="Build Status"></a>
  <a href="https://central.sonatype.com/artifact/io.github.jsenml/jsenml-json-jackson2"><img src="https://img.shields.io/maven-central/v/io.github.jsenml/jsenml-json-jackson2" alt="Sonatype"></a>
  <a href="https://github.com/jsenml/jsenml-jackson2/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-green" alt="License"></a>
</p>

Legacy Jackson 2 (`com.fasterxml.jackson`) backends of [JSenML](https://github.com/jsenml) for applications that have
not migrated to Jackson (`tools.jackson`), registered as provider `jackson2`. They produce the same output as the
Jackson backends and share class names with them, in `io.github.jsenml.<format>.jackson2` packages.

When both Jackson versions are on the classpath, Jackson is the default; select Jackson 2 with
`SenmlJson.jsonCodec("jackson2")`. Codecs created with your own mapper work on a copy of it. See
[Codecs and Backends](https://github.com/jsenml/jsenml-facade/wiki/Codecs-and-Backends).

Full documentation - codecs, modules and development - lives in [`docs/`](docs) and is published to the
[wiki](https://github.com/jsenml/jsenml-jackson2/wiki).

## Encode and decode

The backend is found by the entry points of `jsenml-facade`. When no other backend is present, `jsonCodec()` and
`cborCodec()` return its codecs; otherwise select it by name:

```java
SenmlJsonCodec json = SenmlJson.jsonCodec("jackson2");
String text = json.encode(pack);
SenmlPack fromJson = json.decode(text);

SenmlCborCodec cbor = SenmlCbor.cborCodec("jackson2");
byte[] bytes = cbor.encode(pack);
SenmlPack fromCbor = cbor.decode(bytes);
```

## Your own mappers

The classes mirror the Jackson backends and take Jackson 2 mappers:

```java
SenmlJsonCodec json = new JacksonSenmlJsonCodec(myObjectMapper);
SenmlCborCodec cbor = new JacksonSenmlCborCodec(myCborObjectMapper);
```

Only `SenmlJsonJacksonModule` is discovered by `findAndAddModules()`; register `SenmlCborJacksonModule` on CBOR mappers
only.

## `jsenml-json-jackson2`

`JacksonSenmlJsonCodec` and `SenmlJsonJacksonModule`, also discovered by `findAndAddModules()`.

## `jsenml-cbor-jackson2`

`JacksonSenmlCborCodec` and `SenmlCborJacksonModule`, to register on CBOR mappers only.

## Installation

Gradle:

```kotlin
dependencies {
    implementation("io.github.jsenml:jsenml-json-jackson2:<version>")
}
```

Maven:

```xml
<dependency>
  <groupId>io.github.jsenml</groupId>
  <artifactId>jsenml-json-jackson2</artifactId>
  <version>${jsenml-jackson2.version}</version>
</dependency>
```

`io.github.jsenml:jsenml-cbor-jackson2` is added the same way.

## Building

```shell
./gradlew  # spotlessApply build
```

Licensed under the [Apache License 2.0](LICENSE).
