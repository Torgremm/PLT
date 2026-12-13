# Repository instructions

PLT is an offline educational .NET 8 interpreter for a partial set of Siemens-style STL text. Keep work aligned with the source and tests; do not imply complete vendor compatibility or production readiness.

## Change guidance

- Keep changes small and within the requested issue.
- For interpreter behavior changes, inspect the relevant parser, interpreter operation, memory model, and existing tests before editing.
- Add or adjust a focused test for behavior changes; preserve unrelated behavior.
- Treat current tests and implementation as evidence of this project's behavior, not as proof of complete Siemens STL or exact S7-300 CPU semantics.
- Do not add connections to physical PLCs/equipment, networking, deployment paths, or production-control behavior under this project guidance.
- Update documentation when a change affects documented scope or commands.

## Verification

From the repository root, run:

```sh
dotnet test PLT.sln
```

Report the exact command and outcome. If it cannot run, state the environment/toolchain blocker rather than implying it passed.
