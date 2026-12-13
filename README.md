# PLT

PLT is a small, offline C#/.NET 8 project for interpreting a subset of Siemens-style STL text. Its intended direction is a lightweight educational “fake runner” centered on accumulator-based instruction flow and an in-memory model.

The implementation is partial. The source and tests show what is currently supported; this project does **not** claim complete Siemens STL coverage, exact S7-300 CPU behavior, vendor validation, or production suitability. It does not connect to, control, or deploy to a physical PLC or other equipment.

## Current scope

The existing test suite exercises parsing and labels, memory/address handling, accumulators, arithmetic and comparison operations, conversions, counters, data flow, and shifts/rotates. These are test categories, not a claim of full instruction coverage or conformance. Unsupported instructions are reported by the executor rather than silently treated as implemented.

Use the focused tests as the source of truth for current behavior. When documentation and tests disagree, verify the implementation and update the relevant test/documentation together.

## Repository layout

- `PLT.sln` — solution containing the library and test project.
- `PLT/Interpreter/Parsing` — STL parsing, interpreter operations, and status flags.
- `PLT/Interpreter/Memory` — in-memory model and address handling.
- `PLT/Interpreter/Data` — value types and operation visitors.
- `PLT.Tests` — xUnit tests, including operation-focused tests and the `TestRunner` helper.

There is currently no command-line executable in the solution; `TestRunner` is a test helper.

## Build and test

From the repository root, with the .NET 8 SDK installed:

```sh
dotnet test PLT.sln
```

The projects target `net8.0`. This command restores and runs the solution's tests.

## Agent guidance

`AGENTS.md` contains repository-wide contribution instructions. `PLT.sln.agent.yml` is an explicit, proposed solution-adjacent convention that points to those instructions and a small-change skill. It is descriptive metadata only: this repository does not currently include an agent runtime that automatically discovers or consumes that manifest.
