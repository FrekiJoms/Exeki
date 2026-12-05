# Exeki

Exeki is a Windows desktop workspace for writing and running Luau locally. Scripts run in a separate, fresh Luau worker with a small host API. The application does not connect to or modify Roblox or any game client.

## Requirements

- Windows 11 x64 with WebView2 Runtime.
- Node.js 22.12 or newer and npm.
- Rust 1.94+ stable with the MSVC target and Visual Studio C++ Build Tools.
- CMake 3.21 or newer and Git (CMake fetches the pinned official Luau source).

## Build and run

From PowerShell at the repository root:

```powershell
./scripts/build-windows.ps1
```

For frontend-only development and layout review:

```powershell
npm ci
npm run dev
```

The browser preview intentionally cannot execute Luau or access local files. Run `npm run tauri -- dev` after building the worker to use the Windows desktop host. The script builds the worker and packages the NSIS installer under `src-tauri/target/release/bundle/nsis`.

## Runtime behavior

- Each run starts a new Luau VM in a worker process.
- Scripts receive `print`, `warn`, and a bounded standard library (`table`, `string`, `math`, `utf8`, and `bit32`).
- Scripts have no host file, process, network, native, or game-client APIs.
- Source is limited to 1 MiB, execution to 5 seconds, worker memory to 256 MiB, and output to 1 MiB / 2,000 events.
- Preferences and recently opened workspaces are stored in a local SQLite database. Script contents remain in the files selected by the user.

See [the technical specification](docs/Exeki-Project-Specification.md) for the full architecture, security model, and acceptance criteria.
