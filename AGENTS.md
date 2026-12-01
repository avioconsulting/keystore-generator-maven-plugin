# AGENTS.md

This Maven plugin generates a self-signed keystore and a Mule secure property for HTTPS listeners.

## Build and tests

- Use the checked-in Maven wrapper. The POM targets Java 8 and CI uses Temurin 8; use that baseline for fixes.
- Mirror the `Build` job in `.github/workflows/build.yml`: `./mvnw --batch-mode verify`.
- Run the goal's test class with `./mvnw -Dtest=KeyStoreGeneratorMojoTest test`.
- `src/test/java/com/avioconsulting/util/KeyStoreGeneratorMojoTest.groovy` checks generated keystores and encrypted properties using temporary paths and `keytool`. Keep regression fixtures disposable.
- The mojo imports JDK-internal `sun.security` APIs. Include the failing Java version when investigating certificate or `keytool` failures; a run on a newer JDK does not substitute for the Java 8 CI check.

## Consumer contract

- `src/main/java/com/avioconsulting/util/KeyStoreGeneratorMojo.groovy` defines the `generateKeystore` goal and its Maven parameters.
- The goal writes a JKS under the alias `selfsigned` and stores the encrypted password in a Mule `![...]` property. The default property name is `listener.keystore.password`.
- Ask before changing goal or parameter names, password defaulting, the keystore type or alias, or the encrypted property format: downstream Maven executions and Mule TLS configurations depend on these.
- Update the usage example in `README.md` when consumer configuration changes.

## AI issue triage and fixes

- Classify reproducible incorrect behavior as `bug`, a new capability as `enhancement`, and usage help as `question`.
- Use `need information` for an incomplete reproduction and `ai-triaged` once classified, where those labels are available.
- Ask for the plugin, Maven, and Java versions; the sanitized plugin execution and output paths; whether the password was generated or supplied; and the failing step and redacted error. Ask for a minimal POM and temporary paths with dummy values.
- Keep crypto keys, passwords, keystores, private keys, and unredacted Maven settings out of issues, logs, and fixtures.
- For a fix, cover the failing behavior in `KeyStoreGeneratorMojoTest` and check `Build` on the PR.
