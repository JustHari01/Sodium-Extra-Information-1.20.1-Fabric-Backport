# Sodium Extra Information (UNOFFICIAL)

An unofficial Fabric 1.20.1 backport of [Sodium Extra Information](https://github.com/anviaan/SodiumExtraInformation) by anvian. It adds configurable HUD information to Sodium Extra, including local and world time, session time, memory usage, entity counts and biome names.

## Requirements

- Minecraft 1.20.1 and Fabric Loader
- Fabric API
- Sodium 0.5.13 and Sodium Extra 0.5.9

## Compatibility

This backport adapts text styling and the Sodium Extra integration to the 1.20.1 APIs. It omits the upstream telemetry integration. The build and isolated Fabric class-loading and mixin checks passed. The HUD and settings screens have not been visually verified in a playable world.

## Source and license

The upstream project is licensed under GPL-3.0-or-later. This backport retains that license and upstream attribution. The original project remains maintained by its authors.

Build with Java 17 or newer using `gradlew build`.

AI assistance was used for compatibility changes, testing and documentation.
