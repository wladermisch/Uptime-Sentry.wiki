# Development

## Project layout

| Path | What |
|---|---|
| `src/main/java/com/uptimesentry` | Java 21 monitoring service: checks, alerts, history, REST API (Javalin) |
| `src/test/java` | JUnit 5 tests |
| `desktop/src` | Desktop UI: React 19, TypeScript, Vite, MUI |
| `desktop/src-tauri` | Tauri v2 shell (Rust); starts and stops the Java service |
| `docs` | The project website |
| `UptimeSentry_Installer.iss` | Inno Setup installer script |
| `dev.bat` / `dev.ps1` | Run from source |
| `release.py` / `release.bat` | Build and publish a release |

Inside the Java service:

| Package | Contents |
|---|---|
| `api` | HTTP controllers (`ApiServer` registers every route) |
| `monitor` | One class per check type (`HttpMonitor`, `PingMonitor`, `TcpMonitor`, `DnsMonitor`, `SslMonitor`) |
| `service` | Scheduler (`AutoCheckService`), email, webhooks, reports, status page |
| `persistence` | JSON files and the credential store |
| `discovery` | mDNS, SSDP and port probing |
| `model` | Targets, results, maintenance windows, schedules |

## Requirements

- **JDK 21** and **Maven**
- **Node.js** (LTS) and npm
- **Rust** toolchain, for the desktop window (not needed with `-Browser`)
- **Inno Setup** 6 or 7, for building the installer only

## Run from source

```bat
dev.bat
```

This:

1. Rebuilds `target/uptimesentry.jar` with Maven when `src/` or `pom.xml` changed.
2. Installs the UI's npm packages if needed.
3. Starts the service on port 8765 with its data in `.dev-data/`, so an installed copy's data is never touched.
4. Opens the desktop window with live reload. The first run compiles the Rust shell, which takes a few minutes.

Options (`dev.ps1` takes the same):

| Option | Effect |
|---|---|
| `-Browser` | Show the UI in your browser at `http://localhost:3000` instead (no Rust needed) |
| `-NoBrowser` | With `-Browser`, don't open the browser automatically |
| `-SkipBackendBuild` | Use the existing jar even if the Java sources changed |

Press Ctrl+C in the terminal to stop; the service this script started is stopped too.

## Checks before a pull request

```bash
mvn test
```

```bash
cd desktop && npx tsc -b --noEmit && npm run lint
```

## Make a release

```bat
release.bat
```

`release.py`:

1. Requires a clean git working tree.
2. Suggests the next version from the latest GitHub release and writes it into `pom.xml`, `desktop/package.json`, `tauri.conf.json`, `Cargo.toml` and the UI.
3. Builds the Java service (Maven) and the desktop app (Tauri).
4. Bundles a small Java runtime with `jlink` (needs a JDK with `jlink.exe`).
5. Compiles the installer with Inno Setup (`ISCC.exe` from `PATH` or any installed Inno Setup version).
6. Commits, tags `v<version>`, pushes, and creates the GitHub release with the installer (needs the `gh` CLI).

## Contributing

Bug reports, ideas and pull requests are welcome. Please open an issue first for larger changes, so we can agree on the approach. See [[Reporting Issues]].
