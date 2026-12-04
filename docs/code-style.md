Last reviewed: 2026-12-04

# Code style and patterns

How this repo is put together, so that new code looks like the code around it. Each point links to a real example. If you change a pattern, update this file in the same pull request.

## Layout and layering

- `core/` is the whole application in portable C11: no ESP-IDF, no Emscripten, no POSIX beyond the C library. Behaviour is decided here and nowhere else ([core/app.c](../core/app.c)).
- The core reaches the outside world only through the function table `np_hal_t` in [core/hal.h](../core/hal.h). Four implementations fill it: [targets/esp32/main/main.c](../targets/esp32/main/main.c), [targets/linux/src/main.c](../targets/linux/src/main.c), [targets/wasm/main.c](../targets/wasm/main.c) and [tests/fake_hal.c](../tests/fake_hal.c). A new capability is a new member in `np_hal_t`, filled in by all four.
- The panel driver in [drivers/el133uf1](../drivers/el133uf1/el133uf1.h) is portable too. It reaches the panel through its own small table, `el133uf1_bus_t`. Targets give it a bus (SPI and GPIO on the ESP32 and the Pi, the panel simulator in the browser). The core never calls the driver; the targets map the HAL's `display_*` calls onto it.
- A target's `main.c` only assembles the HAL and runs the loop. Its other files hold one concern each, declared together in that target's `platform.h` ([targets/esp32/main/platform.h](../targets/esp32/main/platform.h), [targets/linux/src/platform.h](../targets/linux/src/platform.h)).
- Code that is portable inside a target (config parsing, the token file, PNG) stays apart from the hardware code, so it can have host tests ([targets/linux/src/platform.h](../targets/linux/src/platform.h) says which files are which).
- `third_party/` is vendored and unmodified. Do not edit it; keep it out of searches and reviews.

## Interfaces and types

- Each interface is defined once, in one header, and included in full. `np_hal_t` lives in `core/hal.h`, the app's config and state in [core/app.h](../core/app.h), the frame format in [core/frame.h](../core/frame.h), screen views in [core/screen.h](../core/screen.h). Do not re-declare a subset of one of them elsewhere.
- Domain and result types are named typedefs: `np_http_request_t`, `np_http_response_t`, `np_prov_info_t`, `np_pair_view_t`, `np_message_view_t`. Pass these, not loose argument lists or ad hoc structs.
- Interfaces are tables of function pointers with a `void *ctx` that is passed back as the first argument (`np_hal_t`, `el133uf1_bus_t`). Callbacks are named typedefs with a `void *user` argument (`np_http_body_cb`, `np_frame_sink_t`).
- Functions return `0` on success and a negative number on failure, or `bool` for "found / worked". The rule for each function is written in the header comment above it.

## Memory

- No heap in the core. Buffers are fixed arrays inside `np_app_t`, with sizes from named constants (`NP_TOKEN_MAX`, `NP_BODY_MAX`).
- No full frame buffer anywhere. A 960,000 byte frame is streamed from HTTP to the panel piece by piece ([core/app.c](../core/app.c) `frame_cb`), and the device's own screens are rendered row by row into a sink ([core/screen.c](../core/screen.c)).
- Large state is static, not on the stack (`static np_app_t app;` in each target and in the tests).
- JSON is read in place with the allocation-free reader in [core/json.h](../core/json.h), by dot path (`"issue.version"`).

## Naming

- Public core names carry the `np_` prefix and the `NP_` prefix for macros; types end in `_t` (`np_app_t`, `np_state_t`). The driver uses `el133uf1_` / `EL133UF1_`.
- Inside a `.c` file, helpers are `static` and unprefixed (`api_call`, `fetch_frame`, `pair_poll_step`).
- One step function per state in the state machine: `<state>_step(app, now)` returning the wait in milliseconds ([core/app.c](../core/app.c)).
- Storage keys are short (15 characters at most). Keys that start with `rt_` are runtime state that survives sleep but not power loss ([core/hal.h](../core/hal.h)). Keys owned by a target, not the core, are named in that target's `platform.h` (`KEY_WIFI_SSID`).
- Header guards are `NP_<FILE>_H`. `core/hal.h`, `core/app.h` and the driver header carry `extern "C"` guards.

## Comments and docs

- Every header opens with a block comment saying what the file is for and who implements it. Every struct member and function in a header has a one-line comment on units, ranges and ownership ("in milliseconds", "NULL erases", "the strings must stay valid").
- Comments are plain English sentences. Say why, and what a caller must know; do not restate the code.
- [docs/PROTOCOL.md](PROTOCOL.md) is the contract with the platform and must stay identical to the platform's own copy. The core follows it as written; a protocol change is made in the contract first.
- A change to what a user runs or reads (build steps, flags, config keys, screens) updates the README or `docs/` in the same pull request.

## Formatting

- Four spaces, no tabs in C. Braces on their own line for functions, on the same line for blocks; use braces for `if` bodies, even one-liners (one tight escape decoder in `core/json.c` is the only exception).
- Lines up to about 110 characters (a few run slightly longer).
- Includes: the file's own header first, then the C library, then project headers, each group sorted.
- Compiler warnings: `-Wall -Wextra -Wno-unused-parameter` with no warnings left ([CMakeLists.txt](../CMakeLists.txt)). HAL functions often ignore `ctx`, which is why unused parameters are allowed.

## Tests

- No test framework. Each test is a `static void test_<name>(void)` in [tests/test_core.c](../tests/test_core.c), checked with `CHECK` and `CHECK_INT`, and registered by name in [tests/CMakeLists.txt](../tests/CMakeLists.txt) so `ctest` lists one case per behaviour.
- The core is tested against [tests/fake_hal.c](../tests/fake_hal.c): a fake clock, an in-memory store, a panel that records bytes and counts rule violations, and a small model of the platform. Add new platform behaviour to that model rather than mocking per test.
- The driver is tested on a fake bus ([tests/test_driver.c](../tests/test_driver.c)); the portable Linux pieces in [tests/test_linux.c](../tests/test_linux.c).
- End to end checks run the real program against the mock platform in [tools/mock-server](../tools/mock-server/server.js): the emulator in headless Chrome ([tools/e2e/emulator-e2e.js](../tools/e2e/emulator-e2e.js)) and the Linux program in no-hardware mode ([tools/e2e/linux-e2e.js](../tools/e2e/linux-e2e.js)).
- CI builds the tests with address and undefined behaviour sanitizers ([.github/workflows/ci.yml](../.github/workflows/ci.yml)).

## How to build and test

```sh
cmake -S . -B build && cmake --build build
ctest --test-dir build --output-on-failure
```

The README's "Build from source" section has the emulator, ESP32 and Linux builds.

## Where new things go

| New thing | Place |
| --- | --- |
| Display behaviour (states, timers, buttons, screens) | `core/app.c`, with a test in `tests/test_core.c` |
| A screen the device draws itself | a view type and function in `core/screen.h` and `core/screen.c` |
| Something the core needs from the hardware | a member of `np_hal_t`, then all four implementations |
| A new panel | a new folder in `drivers/` with its own bus table, and a model in `docs/PROTOCOL.md` section 4 |
| Target-specific code | `targets/<target>/`, declared in its `platform.h` |
| A protocol change | `docs/PROTOCOL.md` first, then the fake platform in `tests/fake_hal.c` and `tools/mock-server` |

## Intentional exceptions

- `render_message` in [core/app.c](../core/app.c) takes its message id from a file-static variable, because all render functions share the `render_fn` signature. This is safe only because the core is single-threaded (the HAL promises that).
- [tests/fake_hal.h](../tests/fake_hal.h) and [targets/linux/src/platform.h](../targets/linux/src/platform.h) use small nested anonymous structs for internal bookkeeping (key/value slots, config groups). They are not domain types and never cross an interface. New domain or result types get a named typedef.
- The panel driver, the wiring and the Raspberry Pi image are untested on real hardware. Treat the init sequence in `drivers/el133uf1/el133uf1.c` as the first suspect when a real panel misbehaves.
