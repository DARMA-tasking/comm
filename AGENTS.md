# comm

`comm` provides a shared communicator interface for MPI and an optional VT
backend. Other DARMA projects consume its public headers and CMake package.

## How to work

- **Clarify consequential ambiguity.** Ask when different readings would change
  behavior, compatibility, or scope. For a small, reversible choice, take the
  narrowest reasonable reading and report the assumption.
- **Read before editing.** Check `git status --short`, then trace the affected
  path through its callers, backend, and tests. Look for an existing helper.
- **Fix the root cause.** Trace incorrect behavior to where it starts. If the fix
  requires broader work, explain the blocker and ask before expanding the task.
- **Keep changes focused.** Preserve existing edits and mention unrelated issues
  separately. Ask before adding an unrequested API or dependency change, or
  editing a sibling repository. Treat proposals and reviews as read-only unless
  edits are requested.
- **Keep code direct.** Match nearby style, prefer clear names and shallow
  control flow, and avoid speculative abstractions and broad catches that hide
  failures. Remove code your change makes unreachable or unused.
- **Keep comments brief.** Keep each comment to one line (`//` in C++). Explain
  why a constraint or non-obvious choice exists. Omit comments that restate the
  code.

## Contracts

- **Communicator API.** Preserve public behavior and `<comm/...>` include paths.
  Keep shared operations consistent across MPI and VT. CMake defaults to C++20
  and supports C++17. Preserve both paths in `comm_traits.h`, including the
  detection fallback and the `COMM_COMMUNICATOR` template constraint.
- **MPI lifecycle.** Preserve the distinction between caller-managed MPI and MPI
  initialized by `comm`, and between borrowed and duplicated communicators.
  Check collective ordering across ranks, request and buffer lifetimes, and
  cleanup before finalization. Use the caller's communicator for operations
  scoped to it.
- **CMake package.** Preserve standalone builds and downstream use through
  `find_package(comm CONFIG)` and `comm::comm`. The MPI-only build must work
  without VT. Keep one compiled `fmt` provider across the CMake hierarchy and
  reuse a parent `fmt::fmt` only when its version matches.
- **Logging.** Registering the same name returns handles to shared state. The
  first registration sets the initial state. Lookups and toggles by name
  operate on registered components.

## Layout

- `src/comm/comm/` holds `comm_traits.h`, the `MPI/` backend and termination
  detector, and the optional `vt/` backend. Logging lives in `src/comm/util/`.
- `tests/comm/` holds GoogleTest coverage. Reuse
  `tests/test_parallel_harness.h` for tests that exercise the shared interface.
  Small usage examples live in `examples/`.
- `cmake/setup_fmt.cmake` configures the shared `fmt` provider.
  `cmake/commConfig.cmake.in` resolves dependencies for package consumers.
- Keep routine source edits out of `lib/fmt`, the local `lib/magistrate`
  checkout, and generated build and install files. See
  [lib/UPDATE.md](lib/UPDATE.md) for requested vendor updates.

## Commands and verification

Run from the repo root and reuse a configured build when it matches the check.
Local builds need CMake 3.23 or newer, MPI, and a Magistrate checkout in
`lib/magistrate`. CMake fetches GoogleTest if a local package is unavailable.
See [README.md](README.md) for setup.

```sh
cmake -S . -B build/agent-mpi -Dvt_backend_enabled=OFF
cmake --build build/agent-mpi --parallel
ctest --test-dir build/agent-mpi --output-on-failure
# For communication, collective, or termination changes
mpirun -np 2 ./build/agent-mpi/tests/comm_tests
```

- **Test contracts.** Add a focused regression when existing coverage misses
  behavior a caller relies on. For other changes, run the relevant existing
  tests or examples. Investigate failures before updating expectations.
- **Check the affected configurations.** For public headers or language
  features, repeat the build and tests in a separate directory with
  `-DCMAKE_CXX_STANDARD=17`. For VT or shared communicator changes, also check
  `-Dvt_backend_enabled=ON` when a VT CMake package is available. For export or
  `fmt` changes, build a downstream consumer and exercise both standalone and
  parent-provider setups when changing provider selection.
- **Use local CI entry points when relevant.** See `ci/build_cpp.sh` and
  `ci/test_cpp.sh`. Keep `COMM_DOXYGEN_ENABLED=0` for local CI verification. The
  docs path can publish to GitHub when run with the master CI environment.
- **Show the evidence.** Review the diff, run `git diff --check`, and report the
  commands, their outcomes, and any configurations you could not verify.

## Git and PRs

- Stage, commit, push, or open a PR only when requested. Preserve unrelated
  staged and unstaged work.
- For issue work, use the existing `<issue>-<slug>` branch convention and keep
  the issue number consistent in the branch, PR title, and `Fixes #<issue>`
  line in the PR body. Sign commits and use `#<issue>: <summary>` for non-merge
  commits. See the [PR checks](.github/workflows/README.md).
