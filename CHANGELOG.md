# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.3.2] - 2026-12-19

### Security

- CI and publish workflows now grant the `GITHUB_TOKEN` least-privilege permissions: read-only by default; `id-token: write` only on the PyPI publish job and `contents: write` only on the job that uploads release downloads (fixes three CodeQL `actions/missing-workflow-permissions` alerts)
- Repository security settings: CodeQL code scanning (Python and GitHub Actions), Dependabot alerts and private vulnerability reporting are enabled; `v*` release tags are protected from being moved or deleted; the `pypi` publishing environment only deploys from `v*` tags; merged branches are deleted automatically
- `SECURITY.md` explains how to report vulnerabilities privately
- CONTRIBUTING.md documents the CI checks, workflow permissions and release safeguards, and lists every file that carries the version number

## [1.3.1] - 2026-12-19

### Removed

- The `[agent]` optional extra (`litellm`, `python-dotenv`) and the `pocketdock-agent.pyz` release download. No pocketdock code used them, so they only added about 60 unpinned third-party packages. `pip install pocketdock[agent]` now installs plain pocketdock (pip warns about the unknown extra). An LLM agent mode is still tracked in [#16](https://github.com/deftio/pocketdock/issues/16)

## [1.3.0] - 2026-12-18

Fixes, tests and docs in this release were developed with Claude (Anthropic) and reviewed by Manu Chatterjee.

### Changed

- **Profiles now apply their `network_default`.** Containers created with `profile="minimal-python"`, `"minimal-node"`, `"minimal-bun"` or `"agent"` have **no network access** by default (`NetworkMode="none"`, loopback only). Opt in with `network=True` (SDK) or `--network` (CLI). `dev` and `embedded` keep networking. Containers created without a profile are unchanged (network enabled) ([#21](https://github.com/deftio/pocketdock/issues/21))
- The profile's `network_default` applies even when `image=` overrides the profile's image, and an unknown `profile` now raises `ValueError` in that case too (previously it was silently ignored)

### Added

- `network: bool | None = None` parameter on `create_new_container()` (sync and async). `None` uses the profile's `network_default`, or enabled when no profile is given
- `pocketdock create --network / --no-network`
- `ports=` turns the network on when `network` is not set; combining `ports` with `network=False` raises `ValueError` (CLI: usage error for `--no-network` with `--port`)
- Instance metadata (`instance.toml`) records `network`
- CI runs the full test matrix against both Podman and Docker Engine, with job timeouts; the test job is pinned to `ubuntu-24.04` and ruff to `<0.16`

### Fixed

- `session()` never returned output on Docker Engine: exec start now requests a connection upgrade (`Connection: Upgrade`, `Upgrade: tcp`), so Docker hijacks the connection and forwards stdin to the shell. `run(stream=True)` and `run(detach=True)` use the same upgraded request ([#20](https://github.com/deftio/pocketdock/issues/20))
- `reboot(fresh=True)` dropped `devices` and `volumes`; it now recreates the container with its full config, including the network setting
- `resume_container()` now restores `devices`, `volumes` and the network setting from the engine, so a later `reboot(fresh=True)` keeps them
- `run()` could crash with `TypeError` on Docker when output was truncated by `max_output`: Docker reports `ExitCode: null` while the exec is still running. The exit code is now polled briefly until the exec finishes (`-1` if it is still running after 2 s)
- `resume_container()` and `prune()` now decide running/stopped from container inspect instead of the container list, which on Docker can briefly report a just-stopped container as `running` (resume skipped the start; prune skipped the container)
- `info().network` and `info().ip_address` were always `False` / `""` on Docker 29+, which no longer reports the top-level `NetworkSettings.IPAddress`; the per-network address is now used as a fallback

## [1.2.6] - 2026-02-18

### Fixed

- Docs site now forces a one-time reload on version change to bypass stale GitHub Pages CDN caches
- Added cache-control meta tags and version footer to docs site

## [1.2.5] - 2026-02-18

### Added

- Bundled `demo/` directory in `minimal-python` image with sample web page and server
- Web server demo section in `pocketdock quickstart` CLI output
- Web server demo section in quickstart docs showing port mapping with `-p 8080:8000`

## [1.2.4] - 2026-02-18

### Fixed

- `pocketdock build` now works when installed via pip/pipx — Dockerfiles are bundled inside the package
- Moved `images/` Dockerfiles into `pocketdock/_images/` so they are included in the wheel
- `get_dockerfile_path()` resolves relative to the installed package, not the repo root

## [1.2.3] - 2026-02-18

### Changed

- `click` and `rich` are now core dependencies — `pip install pocketdock` includes the CLI out of the box
- Removed `[cli]` optional extra (no longer needed)
- `[agent]` extra now only adds `litellm` and `python-dotenv`

## [1.2.2] - 2026-02-18

### Fixed

- CLI entry point now shows a clear error when `click` is not installed instead of a raw `ModuleNotFoundError`
- Removed non-functional `[cli]` extras marker from console script entry point (not supported by hatchling)
- Fixed shiv build: `mkdir -p dist` before writing artifacts
- Fixed hardcoded version strings in tests and docs
- Updated command count from 21 to 22 across all documentation

### Added

- `[agent]` install option documented in README, index, and quickstart
- Shiv single-file downloads mentioned in install sections
- Platform-aware error hints documented in error reference

## [1.2.1] - 2026-02-17

### Added

- `pocketdock quickstart` CLI command — prints getting-started instructions
- `minimal-node` profile — Node.js 22 sandbox (~60 MB)
- `minimal-bun` profile — Bun runtime sandbox (~100 MB)
- macOS socket detection — checks `~/.local/share/containers/podman/machine/.../podman.sock` and `~/.docker/run/docker.sock`
- Platform-aware error hints — macOS users see `podman machine start` instead of `systemctl`
- `[agent]` optional dependency extra (`litellm`, `python-dotenv`)
- Shiv single-file builds (`.pyz`) attached to GitHub releases

### Changed

- Renamed `minimal` profile to `minimal-python` (image tag: `pocketdock/minimal-python`)
- Renamed `images/minimal/` directory to `images/minimal-python/`
- Default profile is now `minimal-python`

## [1.2.0] - 2026-02-13

### Fixed

- `detect_socket()` now handles `PermissionError` when checking system-level sockets (e.g. `/run/podman/podman.sock`) without read permission

### Added

- Port mapping support: `ports` parameter on `create_new_container()` — maps host ports to container ports (e.g. `ports={8080: 80}`)
- `build_exposed_ports()`, `build_port_bindings()`, `parse_port_bindings()` helper functions
- `ports` field on `ContainerInfo` dataclass
- CLI `--port / -p HOST:CONTAINER` option on `create` command
- Ports display in CLI `info` output
- Port mappings persisted in instance metadata and restored on `resume_container()`
- Quickstart example: `examples/quickstart_sandbox.py` — run a program in a sandbox
- Quickstart example: `examples/quickstart_webserver.py` — hello world web server with port mapping

## [1.1.1] - 2026-02-11

### Fixed

- Renamed `POCKET_DOCK_SOCKET` env var to `POCKETDOCK_SOCKET`
- Fixed docs badge URL to use new repo name
- Added PyPI version badge to README

## [1.1.0] - 2026-02-11

### Changed

- Renamed project from `pocket-dock` to `pocketdock` — package, imports, CLI command, labels, image tags, project directories, and all references
- PyPI package name: `pocketdock` (was `pocket-dock`)
- CLI command: `pocketdock` (was `pocket-dock`)
- Python import: `import pocketdock` (was `import pocket_dock`)
- Image tags: `pocketdock/minimal` etc. (was `pocket-dock/minimal`)
- Project directory: `.pocketdock/` (was `.pocket-dock/`)
- Config file: `pocketdock.yaml` (was `pocket-dock.yaml`)
- Container labels: `pocketdock.*` (was `pocket-dock.*`)

## [1.0.1] - 2026-02-11

### Changed

- Rewrote README as a focused landing page with features list, quick example, and docs links
- Comprehensive docs site with 17 pages: user guide, CLI reference, API reference, concepts
- GitHub Pages deployment via `mkdocs gh-deploy` workflow
- Added `navigation.tabs`, `navigation.top`, and `content.tabs.link` theme features to mkdocs

## [1.0.0] - 2026-02-10

### Added

- Four image profiles: `minimal`, `dev`, `agent`, `embedded` — pre-baked Dockerfiles for common use cases
- `profiles.py` module — `ProfileInfo` dataclass, `resolve_profile()`, `list_profiles()`, `get_dockerfile_path()`
- `profile` parameter on `create_new_container()` — resolves profile name to image tag automatically
- `devices` parameter on `create_new_container()` — USB/device passthrough to containers
- `build_image()`, `save_image()`, `load_image()` socket client methods for image management via engine API
- CLI `build` command — build profile images from Dockerfiles via socket API
- CLI `export` command — save images to tar/tar.gz files for air-gap transfer
- CLI `import` command — load images from tar/tar.gz files
- CLI `profiles` command — list available profiles (table or `--json`)
- `--profile` and `--device` options on CLI `create` command
- Exported `ProfileInfo`, `resolve_profile`, `list_profiles` from `pocketdock` and `pocketdock.async_`

### Changed

- Version bump to 1.0.0 — stable API

## [0.9.0] - 2026-02-10

### Added

- Full CLI with 17 commands: `init`, `list`, `info`, `doctor`, `status`, `logs`, `create`, `run`, `push`, `pull`, `reboot`, `stop`, `resume`, `shutdown`, `snapshot`, `prune`, `shell`
- `stop_container()` — stop a running container by name without removing it (sync and async)
- `--json` flag on read commands (`list`, `info`, `doctor`, `status`, `logs`) for machine-readable output
- `--stream` and `--detach` flags on `run` for streaming and background execution
- `--yes/-y` flag on destructive commands (`shutdown`, `prune`) to skip confirmation prompts
- `--socket` global option and `POCKETDOCK_SOCKET` env var for engine socket override
- Rich-formatted output: tables for container lists, panels for info/doctor, colored success/error messages
- `shell` command — interactive shell via engine CLI passthrough (`podman`/`docker exec -it`)
- Entry point: `pocketdock` (via `pyproject.toml` console script)
- `click` and `rich` CLI dependencies (optional `[cli]` extra)

## [0.8.0] - 2026-02-10

### Added

- `.pocketdock/` project management — `init_project()`, `find_project_root()`, `get_project_name()`
- Instance directory lifecycle — `ensure_instance_dir()`, `write_instance_metadata()`, `read_instance_metadata()`, `remove_instance_dir()`, `list_instance_dirs()`
- `PocketDockConfig` dataclass and `load_config()` with install-level → project-level precedence
- `pocketdock.yaml` project configuration file with logging and persistence defaults
- `instance.toml` metadata files per persistent container (container info, resources, provenance)
- `project` parameter on `create_new_container()` — associates containers with a project
- `pocketdock.project` and `pocketdock.data-path` labels on persistent containers
- `list_containers(project=...)` and `prune(project=...)` — filter by project name
- `destroy_container()` now cleans up the instance directory when `pocketdock.data-path` label is present
- `InstanceLogger` — auto-logging of `run()` results, session I/O, and detached process output to disk
- `history.jsonl` command history per instance
- `doctor()` — cross-references local instance dirs with engine containers to find orphaned containers and stale dirs
- `DoctorReport` dataclass with `orphaned_containers`, `stale_instance_dirs`, `healthy`
- `ProjectNotInitialized` exception
- `PyYAML` and `tomli` (Python < 3.11) added as core dependencies for config/metadata parsing
- All new functions available as sync (from `pocketdock`) and async (from `pocketdock.async_`)

## [0.7.0] - 2026-02-10

### Added

- `persist=True` parameter for `create_new_container()` — container survives `shutdown()` (stop without remove)
- `volumes` parameter for `create_new_container()` — mount host directories into the container
- `container.snapshot(image_name)` — commit container filesystem as a new reusable image
- `container.persist` property — check if container is persistent
- `resume_container(name)` — resume a stopped persistent container by name
- `list_containers()` — list all pocketdock managed containers (running and stopped)
- `destroy_container(name)` — permanently remove a container regardless of persist setting
- `prune()` — remove all stopped pocketdock managed containers
- `ContainerListItem` dataclass with `id`, `name`, `status`, `image`, `created_at`, `persist`
- `pocketdock.persist` and `pocketdock.created-at` labels on all containers
- `list_containers()` and `commit_container()` socket client methods
- All new functions available as sync (from `pocketdock`) and async (from `pocketdock.async_`)

## [0.6.0] - 2026-02-09

### Added

- `AsyncSession` / `Session` — persistent shell sessions with state persistence (cwd, env vars, shell history)
- `session()` method on `AsyncContainer` and `Container` to open a persistent shell
- `send()` — fire-and-forget command to the shell
- `send_and_wait()` — send a command and wait for completion with exit code, stdout, stderr, and duration
- `read()` — drain accumulated output from the session (thread-safe)
- `on_output()` — register callbacks for session output
- `close()` — close the session without stopping the container
- Sentinel protocol (`__PD_{uuid}_${?}__`) for reliable command boundary and exit code detection
- `SessionClosed` error for operations on closed sessions
- `attach_stdin` support in socket client `_exec_create()` for bidirectional exec connections
- Automatic session cleanup during `shutdown()`
- Exported `AsyncSession` from `pocketdock.async_` and `Session` (alias for `SyncSession`) from `pocketdock`

## [0.5.0] - 2026-02-08

### Added

- `run(stream=True)` — streaming mode returns `AsyncExecStream` / `ExecStream` async iterator yielding `StreamChunk` objects in real-time
- `run(detach=True)` — detached mode returns `AsyncProcess` / `Process` handle for background execution
- `StreamChunk` dataclass with `stream` ("stdout"/"stderr") and `data` fields
- `AsyncExecStream` / `ExecStream` — async iterator with `.result` property after iteration
- `AsyncProcess` / `Process` — detached process handle with `id`, `is_running()`, `kill()`, `wait()`, `read()`, `peek()`, `buffer_size`, `buffer_overflow`
- `RingBuffer` — thread-safe bounded ring buffer (1 MB default) for detached process output
- `BufferSnapshot` dataclass with `stdout` and `stderr` strings
- `CallbackRegistry` — register callbacks for stdout, stderr, and exit events
- `on_stdout()`, `on_stderr()`, `on_exit()` callback methods on `AsyncContainer` and `Container`
- `demux_stream_iter()` — incremental async generator for stream frame parsing
- `_exec_start_stream()` — streaming exec with Docker chunked TE and Podman raw stream support
- `_demux_chunked_stream()` — handles misalignment between HTTP chunk and demux frame boundaries
- Automatic cleanup of active streams and processes in `shutdown()`
- `@overload` type signatures on `run()` for all three output modes
- Exported `ExecStream`, `Process`, `BufferSnapshot`, `StreamChunk` from `pocketdock`
- Exported `AsyncExecStream`, `AsyncProcess` from `pocketdock.async_`

## [0.4.0] - 2026-02-08

### Added

- `info()` — live container snapshot: status, uptime, memory, CPU, PIDs, processes, network
- `reboot()` — restart in place; `reboot(fresh=True)` recreates with same config
- `mem_limit` parameter for `create_new_container()` (e.g. `"256m"`, `"1g"`)
- `cpu_percent` parameter for `create_new_container()` (e.g. `50` for 50% CPU cap)
- `ContainerInfo` dataclass with 15 fields for container introspection
- `get_container_stats()`, `get_container_top()`, `restart_container()` socket client endpoints
- `_helpers.py` module with `format_bytes`, `parse_mem_limit`, `parse_iso_timestamp`, `compute_cpu_percent`
- Resource limits via `HostConfig` (`Memory`, `NanoCpus`) in container creation
- All new methods available on both `AsyncContainer` (async) and `Container` (sync)

## [0.3.0] - 2026-02-07

### Added

- `write_file()` — write text or binary content into the container via tar archive API
- `read_file()` — read file contents from the container via tar archive API
- `list_files()` — list directory contents inside the container
- `push()` — copy a file or directory from the host into the container
- `pull()` — copy a file or directory from the container to the host
- `push_archive()` and `pull_archive()` in socket client for raw tar transfer
- All methods available on both `AsyncContainer` (async) and `Container` (sync)

## [0.2.0] - 2026-02-07

### Added

- `AsyncContainer` class with async `run()`, `shutdown()`, and context manager
- `Container` class (sync facade) with background event loop thread
- `create_new_container()` factory function (sync in `pocketdock`, async in `pocketdock.async_`)
- Blocking `run()` with configurable timeout and output capping
- `lang` parameter for `run()` (e.g. `lang="python"` wraps command with `python3 -c`)
- Timeout support in `exec_command` via `asyncio.wait_for`
- Container labels (`pocketdock.managed`, `pocketdock.instance`) for discovery
- Auto-generated container names (`pd-{8 hex}`)
- Multiple independent containers from a single process
- Thread-safe sync facade via `asyncio.run_coroutine_threadsafe`

## [0.1.0] - 2026-02-07

### Added

- Project scaffold: README, CONTRIBUTING, LICENSE (BSD-2-Clause), docs site, CI pipeline
- Async socket client over Unix socket (`_socket_client.py`)
- HTTP/1.1 request/response over Unix domain sockets
- Stream demultiplexing for Docker/Podman exec stream protocol (`_stream.py`)
- Podman and Docker socket auto-detection
- Container lifecycle operations: create, start, stop, remove, inspect
- Exec command with stdout/stderr demux and exit code retrieval
- Error hierarchy: `PocketDockError`, `SocketError`, `ContainerError`, `ImageNotFound`
- `ExecResult` dataclass with `ok` property, timing, and truncation tracking
- Minimal container image Dockerfile (Alpine 3.21 + Python + bash, ~25MB)
- GitHub Actions CI: lint + test matrix (Python 3.10-3.13) + docs + audit
- Pre-commit hooks: ruff, mypy, bandit, check-manifest
- mkdocs-material documentation site
- PEP 561 `py.typed` marker for type checking support
