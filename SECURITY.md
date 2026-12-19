# Security Policy

## Supported Versions

Security fixes are released for the latest minor version of the current major version line:

| Version | Supported |
|---------|-----------|
| `1.x`   | yes       |

Pre-release versions (milestones and release candidates) are not supported. When a new major version is released, the
previous one is supported for 6 months, announced in the release notes.

## Reporting a Vulnerability

If you believe you have found a security issue in **`jsenml-json-jackson2`** or **`jsenml-cbor-jackson2`**, please
**do not open a public GitHub Issue**. Report it privately via [GitHub Security Advisories][advisories] ("Report a
vulnerability" on the Security tab).

Please include:

- version of the library and Java runtime, and the Jackson 2 version in use,
- sample code or a minimal reproduction, including the input (SenML JSON or CBOR) that triggers the problem,
- details explaining the vulnerability and its impact.

You can expect an acknowledgement within 7 days. Fixes are prepared privately and released together with a published
advisory that credits the reporter, unless they prefer to stay anonymous.

## Scope

In scope are flaws of the modules in this repository, for example:

- errors in the mapping of SenML to JSON or CBOR that lead to a pack being read or written differently from its
  meaning (labels, units, number formats),
- crafted input that makes a codec or a Jackson module consume unbounded resources beyond what the Jackson stream
  constraints allow.

## Not considered a security issue

- **Parsing of JSON or CBOR.** Issues in the Jackson 2 parsers and generators belong to Jackson itself.
- Misconfiguration or misuse in applications, e.g. skipping `resolve` for packs received from the network.
- Vulnerabilities in upstream libraries or the Java runtime that are not caused by this project.

[advisories]: https://github.com/jsenml/jsenml-jackson2/security/advisories/new
