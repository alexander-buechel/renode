# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Renode (by Antmicro) is a virtual development/simulation tool for embedded/IoT systems. It emulates full SoCs — CPUs (ARMv7/v8, x86/x86_64, RISC-V, SPARC, POWER, Xtensa, MSP430X), peripherals, and the wired/wireless links between multiple nodes — so unmodified target firmware/binaries can run against a simulated board instead of physical hardware. It's a C#/.NET application (dotnet >= 6.0, targets `net8.0`) with performance-critical CPU cores implemented in native C (`tlib`, derived from QEMU).

## Setup

Several directories are git submodules and are **not checked out** by default in a fresh clone (verify with `git submodule status` — an unfetched submodule is prefixed with `-`). Building or testing will fail until they're populated:

```
git submodule update --init --recursive
```

(or pass `-s` to `build.sh`, see below). This includes `src/Infrastructure` (the actual emulator engine — see Architecture below), `src/UI`, everything under `lib/`, and a few `tools/*` entries (`dts2repl`, `models_analyzer`, `NativeInterface/third-party/DNNE`).

## Build & run

Build via the top-level script:

```
./build.sh              # Release build
./build.sh -d           # Debug configuration
./build.sh -s           # also update submodules first
./build.sh -c           # clean instead of building
./build.sh --no-gui     # build with GUI disabled (headless)
./build.sh -v           # verbose dotnet build output
./build.sh -p / -t / -m # create a package / portable package / multi-platform package
```

Run `./build.sh --help` for the full flag list (bundling RID, target framework, profiling builds, native `librenode` shared lib, etc.).

Run the built emulator:

```
./renode [flags] [script.resc]
```

Useful flags: `-e COMMAND` (run a Monitor command on startup, repeatable), `--console` (Monitor in-terminal instead of a window), `--disable-gui` / `--hide-monitor` / `--hide-log`, `-P PORT` (listen for Monitor commands on a port instead of opening a window).

`.resc` scripts (see `scripts/{single-node,complex,multi-node}/`) are Monitor command scripts that set up a machine; `.repl` files (see `platforms/{boards,cpus}/`) declaratively describe the simulated hardware (CPU, memories, peripherals, bus registrations) that a `.resc` script loads.

## Testing

Tests are driven through `./renode-test`, a wrapper around `tests/run_tests.py`. It needs the Python test dependencies installed once: `python3 -m pip install -r tests/requirements.txt`.

```
./renode-test                                   # run the default suite (tests/tests.yaml)
./renode-test tests/unit-tests/sysbus.robot     # run a single robot test file
./renode-test tests/unit-tests/RenodeTests/RenodeTests.csproj   # run a single NUnit test project
./renode-test -t tests/tests.yaml --include some_tag --exclude skip_linux
./renode-test -j 4                              # parallel jobs
./renode-test -d                                # debug mode
```

Both `.robot` files and NUnit `.csproj` files can be passed directly as the positional test target, in addition to a `tests.yaml` suite list. Other relevant NUnit projects: `src/Infrastructure/src/Emulator/Main/Tests/UnitTests/UnitTests.csproj`, `src/Infrastructure/src/Emulator/Peripherals/Test/PeripheralsTests/PeripheralsTests.csproj`, `lib/options-parser/OptionsParserTests.csproj`.

Robot test suites commonly pair a `.robot` file with a `.repl` platform description and/or a C# mock peripheral (e.g. `tests/unit-tests/TrivialPeripheral.cs`, `TestPeripheral.cs`) compiled ad hoc for the test.

## Architecture

- **`src/Renode`** — the application shell: `Program.cs` entry point, UI wiring, packaging resources. This is the thin layer that hosts the emulator engine.
- **`src/Infrastructure`** (submodule, `renode-infrastructure`) — the actual emulator core, and where most day-to-day model/feature work happens: `Emulator` (Machine, SystemBus, CPU integration, peripheral base classes), `PlatformDescription` (the `.repl` parser/builder), `RobotFrameworkEngine` (exposes Monitor functionality as Robot Framework keywords, backing `tests/*.robot`), plus serialization (Migrant-based snapshotting), networking, and backends for the native CPU cores.
- **Native CPU cores (`tlib`)** — QEMU-derived per-architecture translation/execution cores, built as native libraries and invoked from the C# side via the native interface layer (see `tools/NativeInterface`).
- **`src/Plugins`** — optional integrations: `CoSimulationPlugin`, `SystemCPlugin`, `WiresharkPlugin`.
- **`src/UI`** (submodule) — the web-based UI.
- **`lib/*`** — vendored C# libraries, each its own submodule (`AntShell` — interactive shell, `ELFSharp`, `Migrant` — serialization, `Packet.Net`, `termsharp`, `FdtSharp` — device trees, `options-parser`, `CxxDemangler`, `InpliTftpServer`, `BigGustave`, `bc-csharp`).
- **`platforms/`** — `.repl` platform description files, split into `boards/` (full board definitions) and `cpus/` (reusable CPU-only fragments).
- **`scripts/`** — `.resc` Monitor scripts that assemble machines from `platforms/*.repl`, organized by topology: `single-node/`, `complex/` (feature demos), `multi-node/`.
- **`tests/`** — `unit-tests/`, `platforms/`, `peripherals/` robot suites plus the Python test engine (`run_tests.py`, `tests_engine.py`, `robot_tests_provider.py`, `nunit_tests_provider.py`) and the `tests.yaml` suite manifest.
- **`tools/`** — standalone utilities, several as their own submodule repos: `dts2repl` (device-tree → `.repl` converter), `models_analyzer`, `NativeInterface` (native/managed interop for the CPU cores), `execution_tracer`, `csv2resd`, `packaging`, `analyzers`.
- **`Renode.sln`** ties together the csproj files across `src/`, `lib/`, and `tests/`.

## Code style & contribution conventions

- Commit messages: `[#1234] optional-tag: Short description in imperative mood`, where `#1234` is the GitHub (or internal) issue number. Prefer small, self-contained commits — separate formatting changes from logic changes, and split unrelated renames/behavior changes into different commits. Code must compile after every commit.
- Formatting follows `dotnet format` + `.editorconfig`. Most analyzers are off by default; the ones explicitly enabled include: required `readonly` where possible (IDE0044), no unused usings (IDE0005), no unused parameters (IDE0060), prefer `var`, and sorted/grouped `using` directives. Line endings are LF.
- Do not use `#region` blocks.
- Member ordering within a class: public before protected before private; static before instance; constructor before method before property before field before constant; all inner types at the end.
- A CLA must be signed before a PR can be merged (handled via the GitHub PR flow).
