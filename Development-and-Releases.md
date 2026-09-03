# Development and Releases

This guide describes the repository layout, local build, verification workflow, and release mechanics for BugDNA contributors and maintainers.

## Repository Layout

| Path | Responsibility | Runtime |
| --- | --- | --- |
| `bugdna-core/` | Fingerprints, comparisons, assertions, tracking, regression and drift analysis | Java 8 |
| `bugdna-build-scanner/` | Framework-neutral Java source scanner and findings model | Java 8 |
| `bugdna-maven-plugin/` | Maven `bugdna:scan` goal | Java 8 |
| `bugdna-gradle-plugin/` | Gradle `bugdnaScan` task and extension | Java 8 |
| `bugdna-spring-boot-starter/` | Spring MVC/WebFlux capture, MDC, OTel, Actuator, and metrics | Java 17 |
| `bugdna-cli/` | Dependency-free log analysis and comparison CLI | Java 8 |
| `bin/` | Unix and Windows CLI launchers | Shell / batch |
| `docs/` | Source documentation mirrored into this wiki | Markdown |
| `.github/workflows/` | CI, security scanning, and publication automation | GitHub Actions |

The root Maven project builds every module except the separately built Gradle plugin.

## Prerequisites

- Git
- JDK 17 or newer to build the complete reactor (the Java 8 modules compile with `--release 8`)
- Maven 3.6 or newer
- Gradle when changing or verifying the Gradle plugin

## Clone and Build

```bash
git clone https://github.com/arnabnandy7/bugdna.git
cd bugdna
mvn clean test
```

Build one Maven module and its dependencies with `-am`:

```bash
mvn -pl bugdna-core -am test
mvn -pl bugdna-spring-boot-starter -am test
mvn -pl bugdna-cli -am package
```

Install the scanner locally before building the standalone Gradle plugin against an unpublished change:

```bash
mvn -pl bugdna-build-scanner -am install
cd bugdna-gradle-plugin
./gradlew test
```

On Windows, use `gradlew.bat` if a wrapper is present or your installed `gradle` command otherwise.

## Design Constraints

Changes should preserve these project contracts:

- Core behavior remains compatible with Java 8 and has no Spring or logging dependency.
- Fingerprints remain deterministic for the same normalized exception shape.
- Exception messages and line numbers do not become part of fingerprint identity.
- Core value objects exposed as snapshots remain immutable.
- Spring integrations remain optional and conditional on the relevant classes and settings.
- Capture integrations must allow the application's normal exception handling to continue.
- New mutable aggregation paths must remain safe under concurrent use.

## Test Strategy

The repository uses JUnit 5 and Maven Surefire. JaCoCo is configured per Maven module. When changing behavior, test at the narrowest meaningful layer and then run the full reactor:

1. Add unit coverage in the affected module.
2. Run that module with its reactor dependencies using `-pl ... -am`.
3. Run `mvn clean test` from the repository root.
4. For Gradle plugin changes, build and test `bugdna-gradle-plugin` separately.
5. For CLI changes, package the CLI and exercise the `bin/bugdna` or `bin/bugdna.cmd` launcher against sample logs.

Do not use `mvn deploy` during normal development. Publication activates signing and remote release infrastructure.

## Documentation Changes

Public behavior should be reflected in the appropriate guide and in [API Reference](API-Reference). User-visible release changes belong in [Changelog](Changelog). Keep examples executable against the documented version and preserve the Java compatibility of the module being demonstrated.

## Release Model

The parent version controls Maven module versions. The Gradle plugin declares its version independently in `bugdna-gradle-plugin/build.gradle`, so maintainers should keep it aligned deliberately.

The `central-publish` Maven profile attaches source and Javadoc JARs, validates Javadocs, signs artifacts with GPG, and uses the Sonatype Central Publishing plugin with automatic publication enabled. Release credentials and signing material belong in the CI secret store or the maintainer's secure Maven/GPG configuration, never in the repository.

Before a release:

1. Confirm module and plugin versions are aligned.
2. Update the changelog and documentation examples.
3. Run the complete Maven suite and the Gradle plugin build.
4. Review dependency and security scan results.
5. Verify source and Javadoc artifacts under the publication profile.
6. Tag and publish through the repository's release workflow.
7. Confirm coordinates resolve from Maven Central and smoke-test the documented install snippets.

## Pull Request Checklist

- The change has one clear purpose.
- Tests cover changed behavior and failure cases.
- Java 8 compatibility is preserved outside the Spring Boot starter.
- No generated `target/`, build output, credentials, or local configuration is committed.
- Public APIs include useful Javadocs.
- Documentation and changelog entries are updated when users are affected.
- The pull request explains compatibility and operational impact.

See [Contributing](Contributing) for the concise contributor policy and [Security](Security) for private vulnerability reporting.

---

<!-- wiki-nav -->
← [Migration Guide](Migration-Guide) · [Wiki home](Home) · [Contributing](Contributing) →
