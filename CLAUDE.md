# CLAUDE.md

## Project
Java 17 Maven project of standalone algorithm implementations.
Package root: `com.dbekoder.algorithm`. No external dependencies, no test framework, no CI yet.

## Build & Run
| Command | Purpose |
|---|---|
| `mvn compile` | Compile all sources |
| `mvn clean compile` | Clean then compile |
| `java -cp target/classes com.dbekoder.algorithm.<pkg>.<ClassName>` | Run a specific algorithm |

## Package Conventions
- Source root: `src/main/java/com/dbekoder/algorithm/`
- Sub-packages follow `<structure>.<dimensionality>` (e.g. `array.dimension.one`)
- One public class per algorithm; class name = file name
- Each class has a `main()` that exercises it with hardcoded input and prints to stdout
- Future packages: `array.dimension.two`, `linkedlist`, `tree`, `graph`, `string`, etc.

## Notes for Agents
- No `.gitignore` yet — add one covering `target/`, `*.class` before committing build output
- No test directory — if adding tests, use JUnit 5 and mirror package layout under `src/test/java/`
- Dev container (`mcr.microsoft.com/devcontainers/java:0-17`) has Maven pre-installed; `mvn` works out of the box
