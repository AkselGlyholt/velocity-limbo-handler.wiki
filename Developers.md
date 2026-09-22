# Developer information

VelocityLimboHandler is a Java 21 project for the Velocity proxy. Version 2.0.0 introduced a stable public API and split the Maven build into API and plugin modules.

If you are integrating another Velocity plugin with VLH, start with the [Developer API v1](Developer-API-v1) guide. This page covers the repository and contribution workflow.

## Requirements

- Java 21 or newer
- Git

The included Maven wrapper downloads the supported Maven version. CI runs the complete reactor on
Java 21 and Java 25.

## Project structure

```text
velocity-limbo-handler/
|-- api/                  Public API contracts only
|-- plugin/
|   |-- src/main/java/    VLH runtime implementation
|   |-- src/main/resources/ Plugin configuration and resources
|   `-- src/test/java/    Runtime and integration-style unit tests
|-- .github/              CI and external consumer smoke test
`-- pom.xml               Parent Maven reactor
```

The `velocity-limbo-handler-api` artifact contains public contracts under `com.akselglyholt.velocitylimbohandler.api`. It must not contain VLH implementation classes. The normal plugin JAR embeds the API so consumer plugins share the classes loaded by VLH.

## Build from source

```bash
git clone https://github.com/AkselGlyholt/velocity-limbo-handler.git
cd velocity-limbo-handler
./mvnw clean verify
```

The main outputs are:

```text
api/target/velocity-limbo-handler-api-<version>.jar
api/target/velocity-limbo-handler-api-<version>-sources.jar
api/target/velocity-limbo-handler-api-<version>-javadoc.jar
plugin/target/velocity-limbo-handler-<version>.jar
```

Install the plugin JAR from `plugin/target` on the Velocity proxy. The standalone API JAR is for consumer compilation and documentation, not proxy installation.

## Run tests

```bash
./mvnw test
```

To reproduce the packaged-artifact checks, use:

```bash
./mvnw clean install
```

This builds both modules, installs the API artifact locally, creates its sources and Javadocs, and packages the plugin with the API embedded.

Public API changes must also update Javadocs, the [Developer API v1](Developer-API-v1) guide, the
external consumer smoke test, and `.github/api-v1.signature`. Regenerate the signature only after
reviewing compatibility:

```bash
./mvnw -pl api -am package
UPDATE_API_SIGNATURE=true .github/scripts/check-api-signature.sh
```

## Manual test setup

- Run Velocity with a limbo server and at least one backend destination.
- Stop a backend or place it into maintenance to exercise fallback and queueing.
- Use players with normal, priority, and bypass permissions to verify queue tiers.
- Test authentication integrations before allowing players to reconnect.
- Use `/vlh status` and debug logging to inspect queues, player holds, and server holds.

## Contributing

1. Fork the repository.
2. Create a focused feature branch.
3. Add or update tests with the implementation.
4. Run `./mvnw clean verify` on Java 21.
5. Open a pull request with the behavior change and verification details.

See [CONTRIBUTING.md](https://github.com/AkselGlyholt/velocity-limbo-handler/blob/main/CONTRIBUTING.md) for the repository guidelines.
