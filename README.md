# java-build-tooling

Six small builds for Java 21 that show how Gradle, Maven, Bazel and plain scripts handle shared configuration, caching, reproducibility and repository layout, using one tiny Orders domain.

## What is inside

| Folder | What it shows | Run |
| --- | --- | --- |
| [`gradle-convention-plugins`](./gradle-convention-plugins) | One convention plugin in an included build shared by two modules | `./gradlew build :orders-app:run` |
| [`maven-bom-multimodule`](./maven-bom-multimodule) | A Maven BOM that pins versions for a multi-module reactor | `./mvnw -B verify` |
| [`gradle-build-cache`](./gradle-build-cache) | A local Gradle build cache restoring `compileJava` after `build/` is deleted | `./verify.sh` |
| [`bazel-minimal`](./bazel-minimal) | The smallest Bazel `java_binary` with a pinned `rules_java` | `bazelisk run //:app` |
| [`reproducible-builds`](./reproducible-builds) | A Maven jar with an identical SHA-256 across two builds | `./verify.sh` |
| [`monorepo-vs-polyrepo`](./monorepo-vs-polyrepo) | An affected-modules calculator over a four-module layout | `python3 affected.py` |

## Repository layout

```
java-build-tooling/
├── gradle-convention-plugins/   # Gradle, included build with a convention plugin
├── maven-bom-multimodule/       # Maven, BOM + parent + two modules
├── gradle-build-cache/          # Gradle, local cache + verify.sh
├── bazel-minimal/               # Bazel, MODULE.bazel + one java_binary
├── reproducible-builds/         # Maven, identical jar hash + verify.sh
├── monorepo-vs-polyrepo/        # Python, affected-modules calculator
└── LICENSE
```

Every folder is self-contained: run commands from inside the folder, not from the repository root. Each folder README follows the same sections: Goal, Structure, Requirements, Run it, What it proves, Trade-offs, When not to use it.

## Quickest check

The only folder that needs nothing but Python 3 is `monorepo-vs-polyrepo`:

```bash
cd monorepo-vs-polyrepo && python3 affected.py
```

## Prerequisites

- Java 21
- Maven 3.9+ (or the included wrapper in `maven-bom-multimodule`)
- Gradle 8.10.2 to generate the wrapper in the two Gradle folders
- Bazelisk (optional, only for `bazel-minimal`)
- Python 3 for `monorepo-vs-polyrepo`

## How to read it

Start with `maven-bom-multimodule`, then `gradle-convention-plugins` to compare how each tool shares configuration. The other folders are independent. Each folder README says what was run and what was not.

## Verification status

| Folder | Status according to its README |
| --- | --- |
| `monorepo-vs-polyrepo` | Run, output matches |
| `maven-bom-multimodule` | Run with system Maven 3.8.6; the wrapper itself not executed |
| `reproducible-builds` | Builds run by hand with equal hashes; `verify.sh` not executed |
| `gradle-convention-plugins` | Not run (no Gradle on the authoring machine) |
| `gradle-build-cache` | Not run (no Gradle on the authoring machine) |
| `bazel-minimal` | Not run (no Bazel on the authoring machine) |

## License

See [LICENSE](./LICENSE).
