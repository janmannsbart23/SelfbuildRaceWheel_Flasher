# CLAUDE.md – Coding guidelines Jan Lenz

These rules apply to all repositories. Project specifics (structure, build, hardware) go into the README or a separate
section of the project's CLAUDE.md. If the project says something different, the project wins.

## General

- Small, focused changes. Only touch what belongs to the task.
- Existing files that do not follow these rules are converted completely when they are changed: format, comment
  language, file header. Conversion goes into its own commit before the functional change, without changing behavior.
  Do not convert generated or third-party code.
- Comments explain the why, units, limits and protocol details, not the syntax.
- Every source file starts with the license header of the repository (`SPDX-License-Identifier`), followed by a header
  comment: purpose, flow, units, special cases. If the repository has no license yet, ask instead of choosing one.
- No commented-out code and no `.bak` files. That is what Git is for.
- No build output (`Debug/`, `Release/`, `.pio/`, `dist/`, `build/`) and no `node_modules/` in the repository.
  Exception: images published on purpose (`Prebuilt/`, `firmware/`).
- Never edit generated code (CubeMX, DBCGen, `WebPage.hpp`) by hand. Change the source and regenerate. In CubeMX files
  only edit inside the `USER CODE` blocks.
- Shared code belongs in `STM32_Library` or `ESP32_Library`, not copied into the project.
- `STM32_Library` is cloned once next to the projects and only linked (CubeIDE: linked folder `STM32_Lib` with a relative
  `PARENT-n-PROJECT_LOC` path). It is not a submodule. Scripts look for it next to the repository, `STM32_LIBRARY_DIR`
  overrides that. `ESP32_Library` is included with `symlink://`.
- Keep the README up to date: purpose, folder table, build, test. DIDs and protocols go into `docs/`.

## Secrets

- Never commit passwords, keys, tokens or private certificates, not even to private repositories.
- Values come from an ignored file (`*.local.h`, `DSecrets.hpp`, `.env`) or a build flag. Only a template with
  placeholders is checked in.
- Exception: a key that is documented as public on purpose. It must not be used in any other product.
- Keys that are already in use stay as they are unless the task is about them. Do not add new ones and do not copy them
  into other repositories.
- When you find a real secret in the code: report it and do not repeat the value in output or commits.

## Language

- Everything is English: identifiers, comments, user interfaces, log messages, README, changelog, `docs/`, commits.
- Existing German text is translated when the file is converted (see General). Do not mix languages within a file.
- Translating interface text can break tests, stored settings or parsers that match on it. Check that first.

## Versions and commits

- Version `MAJOR.MINOR.BUGFIX` in exactly one place in the code.
  MAJOR = incompatible (interface, memory layout, protocol), MINOR = new feature, BUGFIX = bug fix.
- Every library change: increase the version in `Lib/LibraryVersion.hpp` and add an entry to `CHANGELOG.md`.
- The subject states the result, prefixed with the version for releases and with the component otherwise:
  `1.5.1: SLCAN always delivers frames from the PC locally, even if the CAN bus rejects them`
  `Device search: count N only polls device numbers 0..N-1`
- Body: cause and effect, if they are not obvious.
- Tags `v1.5.1`, commit subjects without the `v`.

## C++ (STM32, ESP32)

C++17 on the ESP32 (`-std=gnu++17`). The format is defined by `.clang-format`: tabs, opening brace on the same line,
always braces, 120 columns.

| What | Notation | Example |
|---|---|---|
| Class | `C` + PascalCase, file has the same name | `CFailsafe` in `CFailsafe.hpp` |
| Interface | `I` | `ICanBus`, `IPiggy` |
| Struct (plain data) | `S` | `SChannelConfig` |
| Enum | `e`, inside a namespace of the same name | `eLinkState::FAILSAFE` |
| Method, free function | PascalCase | `ToPulse()`, `RegisterLiveDids()` |
| Private member | `_camelCase` | `_lastFrameMs` |
| Struct field, parameter, local | camelCase | `timeoutMs` |
| Constant, macro, enum value | UPPER_CASE | `PULSE_MAX_US` |
| Static file variable | `s_` | `s_diagOk` |
| Global object | `g_` (ideally only one) | `g_app` |

- Unit in the name: `timeoutMs`, `minUs`, `KEEPALIVE_S`.
- Enum pattern:
  ```cpp
  namespace eLinkState {
  enum eLinkState : uint8_t {
  	NO_LINK = 0,
  	ACTIVE = 1,
  };
  }
  ```
- `constexpr` for constants. `#define` only for `#if`, build switches, registers and C headers.
- Header guard: `#pragma once`.
- Fixed-width types (`uint8_t`, `int32_t`), `nullptr` instead of `NULL`, `override` on overridden methods.
- Initialize members in the header. Short getters inline and `const`.
- Document public methods with `/** ... */` if unit, limit, calling task or error case are not clear from the name.

### Structure

- `main.cpp` only starts and wires things up. Keep CubeMX code apart from the application (`Core/Src/App/`).
- Keep logic free of Arduino and HAL. Pass time as a parameter (`Update(cfg, nowMs)`) so it can be tested on the PC.
- Hardware behind interfaces (`ICanBus`, `INetworkDevice`).
- Pins and project settings in `PinMap.hpp` and `Config.hpp`, no pin numbers in the logic.
- CAN schema in one place (`RaceWheelCan.h`, DBC). Document IDs, byte order and units there.

### Tasks, memory, errors

- New STM32 tasks derive from `CPeriodicTask` or `CTask`. Periodic tasks register a watchdog time.
- Use a queue, event flags or a lock between tasks. `volatile` alone does not replace synchronization.
- CAN handlers only pass frames on. They do not evaluate or wait.
- Allocate memory at startup, preferably static. No `new`/`malloc` during operation.
- Every hardware access has a short timeout. No endless loop without a way out.
- No exceptions in firmware: return `bool`, a status code or `nullptr` and have the caller check it.
- Count dropped frames, overflows and errors and expose them via DID or error memory.
- Overflow-safe time comparison: `(uint32_t) (nowMs - _lastMs) >= timeoutMs`.
- Check length and range of all input from CAN, radio, web and flash.
- Store persistent data with version and size. Migrate old states, otherwise use defaults.
- Outputs go to the safe state first at startup. Failsafe on link loss, release only after neutral.

## Python

- PEP 8, 4 spaces, double quotes, lines up to 120 characters.
- `from __future__ import annotations`, type hints on public functions, `@dataclass` for data.
- Module docstring with purpose and protocol. Constants at the top in UPPER_CASE.
- `log = logging.getLogger("name")` instead of `print` (except in command line scripts).
- Catch specific exceptions. `except Exception` only at thread, driver and plugin boundaries, then log or justify it.
  Never a bare `except:`.
- Keep logic apart from the user interface (`uds/`, `bus/`, `ecu/` do not import from `desktop/` or `web/`).
- Dependencies in `requirements.txt` with minimum version and short purpose.

## JavaScript

- Tabs and single quotes, in every project.
- ES modules, `const`/`let`, `async`/`await`, no framework if it works without one. No `var`.
- Protocol core without DOM (`core.js`) so it can also be tested in Node. User interface separate (`app.js`).

## Tests

- New calculation or protocol logic gets a host test, bug fixes get a regression test where possible.
- Firmware: `tests/host/build.sh` builds on the PC with `g++ -Wall -Wextra`. Python: `unittest` without hardware,
  against a simulator or virtual CAN bus.
- Test limits, invalid input, timeout and overflow as well.
- Before finishing, run the tests of the affected part and say honestly what was not tested, above all on real
  hardware.
