# Orion custom biome integration

Experimental Paper/Spigot build of Geyser. This is not an official Geyser release.

## Source and credits

- Geyser upstream: https://github.com/GeyserMC/Geyser
- Custom biome implementation: https://github.com/GeyserMC/Geyser/pull/6829 (original commits retained in the merge)
- Registry adapter: https://github.com/GeyserMC/geyser-adapters/pull/12, pinned to `1088ce2e5e1c4347050a87ef9a5c52e4b9559835`.

## Build

The integration branch is `orion/custom-biomes`. The dedicated GitHub Actions workflow merges the current upstream master into a disposable checkout (without changing either branch), compiles the pinned unpublished adapters, runs core and Spigot tests, verifies required JAR entries, and uploads the resulting JAR with commit provenance and SHA-256. Conflicts or failed tests stop artifact creation. The last successful artifact remains available until its retention period ends.

Enable Actions on the fork if needed. The push trigger works on the integration branch; manual and scheduled runs require the workflow on the default branch. Do not merge into the default branch until the build and live checks are satisfactory. Upstream release workflows are not required.

For a local build, use JDK 21 and 25. Clone the adapter repository and check out the pinned SHA, run its Gradle wrapper with `publishToMavenLocal` under JDK 21, then run in Geyser with JDK 25:

```sh
./gradlew -PorionLocalAdapters=true :core:test :spigot:build :spigot:shadowJar
```

The opt-in Gradle property restricts local dependency resolution to the adapter group. No public Maven publication or upstream credentials are needed.

## Install and verify

Back up your current Geyser JAR, config and data folder. Replace only the Geyser-Spigot plugin JAR (do not load both), keep Floodgate, extensions, packs and mappings, and fully restart. Keep custom content enabled in the existing gameplay configuration. With a matching Java protocol and supported native Paper adapter, custom biomes should be discovered at startup, and a generated custom biome resource pack should be offered to Bedrock clients. Manual biome mappings are also supported by the upstream PR.

Check startup for custom biome registration, reconnect with Bedrock, compare Stellarity biome colors and fog against Java, test dimension changes, normal chunks, reconnects, existing custom items and packs, Floodgate, SMC-Elytra, SMC-Spear and GeyserDisplayEntity. Test classic rendering first; Vibrant Visuals has documented limitations. If there is a regression, stop the server and restore the official Geyser JAR.

This branch is experimental until compilation, adapter linkage and live client/server tests have been confirmed. The original plugin identity and data paths are intentionally retained.
