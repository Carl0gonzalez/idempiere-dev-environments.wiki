# System Requirements

[Versión en español](02-Requisitos-del-Sistema-es)

## Supported host assumptions

The environment supports Linux and macOS with Bash-compatible scripting. Linux Java discovery targets common Debian/Ubuntu OpenJDK paths; macOS discovery uses `/usr/libexec/java_home`. The scripts are used from Bash or Zsh through `direnv`.

## Required before activation

| Requirement | Purpose | Validation |
|---|---|---|
| `direnv` | Loads and unloads the directory environment | `direnv version` |
| Bash-compatible shell | Runs generated wrappers | `bash --version` |
| Git | Clones and manages iDempiere sources | `git --version` |
| JDK 17 | Compiles and runs master tooling | `java -version` |
| Network access | Clone, fetch, push, wrapper and dependency downloads | operation-specific |

On Linux, `.envrc` searches these Java locations in order:

```text
/usr/lib/jvm/java-17-openjdk-amd64
/usr/lib/jvm/java-1.17.0-openjdk-amd64
/usr/lib/jvm/openjdk-17
```

Activation requires executable `bin/java` and `bin/javac`, with `javac` major 17. You may set `IDEMPIERE_JAVA_HOME_OVERRIDE` (or `IDEMPIERE_JAVA_HOME`) before loading the environment.

On macOS, it resolves JDK 17 with `/usr/libexec/java_home -v 17`. Use `/usr/libexec/java_home -V` to inspect registered JDKs.

## Required for specific workflows

| Requirement | When needed |
|---|---|
| OpenSSH client | SSH-based fork URLs and GitHub authentication checks |
| GitHub account and fork | Contributing through Pull Requests |
| Eclipse | IDE-based development and debugging |
| Disk space | Sources, Eclipse, Maven distributions, dependencies, P2 data, and workspace metadata |
| Git credentials | Private fork access or any push operation |

No fixed storage figure is promised because cache and workspace sizes depend on the build and installed Eclipse features.

## External runtime requirements

A database and application runtime configuration are required to run a complete iDempiere server, but they are outside the scope of `.envrc`. See [Next Steps: Running iDempiere](16-Next-Steps-Running-iDempiere).

## Compatibility notes

- JDK 11 is not accepted by this environment.
- A global Maven installation is neither required nor used by `mvn14`.
- The environment expects `eclipse/eclipse` on Linux or `eclipse/Eclipse.app/Contents/MacOS/eclipse` on macOS, but does not pin or download an Eclipse release.
- Paths containing spaces are supported by the current wrappers.

Continue with [Directory and Isolation Model](03-Directory-and-Isolation-Model).
