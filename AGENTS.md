# BanManager — Agent Notes

Multi-platform Minecraft ban-management plugin: Bukkit, BungeeCord, Sponge,
Velocity, plus multi-version Fabric via Stonecutter. Gradle 9.3.1 (Kotlin DSL).

## Gradle project names ≠ directory names

| Project | Directory |
|---|---|
| `:BanManagerCommon` | `common/` |
| `:BanManagerBukkit` | `bukkit/` |
| `:BanManagerBungee` | `bungee/` |
| `:BanManagerSponge` | `sponge/` |
| `:BanManagerVelocity` | `velocity/` |
| `:BanManagerLibs` | `libs/` |
| `:BanManagerE2E` | `e2e/` |
| `:fabric` | `fabric/` (versions 1.20.1, 1.21.1, 1.21.4, 1.21.11) |

`:common:test` does not exist — it's `:BanManagerCommon:test`. Same for the
other modules.

## Commands

```bash
./gradlew assemble                          # all platforms
./gradlew :BanManagerCommon:test            # unit suite
./gradlew test -x :BanManagerE2E:test      # all tests except Docker-based E2E
./gradlew clean assemble -x :BanManagerE2E:clean
```

- Unit-test results: `common/build/test-results/test/*.xml` (JUnit XML); HTML
  report at `common/build/reports/tests/test/index.html`.
- The unit suite forks a fresh JVM per test class (`forkEvery = 1`), so a full
  run takes several minutes by design — don't kill it as "hung".
- `:BanManagerE2E:*` tasks shell out to Docker. When Docker isn't available,
  use the `-x` exclusions above; E2E runs in GitHub Actions on PRs.

## Fabric versions, memory, new MC versions

- Fabric targets are per-version: `:fabric:1.21.4:remapJar` etc. `remapJar` is
  the most memory-hungry task, and the root `gradle.properties` enables
  parallel execution — on low-RAM machines parallel remaps can OOM a small
  heap. Fix the environment (disable `org.gradle.parallel` or adjust heap)
  before suspecting a code failure.
- Supporting a new Minecraft version means adding a module under
  `fabric/versions/` (with its Fabric Loader requirement), not bumping a
  dependency. Minecraft 26.x additionally requires Java 25 — see JDK notes.

## JDK

- CI builds on Java 17 and 21 (`.github/workflows/`).
- The pinned test stack predates JDK 25: Mockito 5.14.2 bundles a ByteBuddy
  that cannot instrument Java 25 classes, and JaCoCo 0.8.12 cannot transform
  them. On JDK 25 every mock-based test fails with `MockitoException` and the
  JaCoCo agent throws — an environment mismatch, not a code regression. Run
  tests on Java 21 or lower, or bump mockito/jacoco before running on 25.

## Commits and PR titles

Conventional-commit style, lowercase after the colon — e.g. `feat: added
/bminfo command`. PR titles use the same style (not sentence case); a
single-commit PR keeps its commit's title. Commit messages reference the
PR or issue number in parentheses when one exists (`(#1070)`).
