---
name: stl-small-change
description: Make and verify a small, focused change to the PLT STL text interpreter or its tests.
---

# Small PLT interpreter change

1. Read the relevant code and tests before editing; identify the existing behavior that must stay unchanged.
2. Keep the patch limited to the requested behavior. Do not broaden partial STL support into a claim of Siemens conformance.
3. For a behavior change, add or update a focused test that demonstrates the expected result and protects nearby behavior.
4. Run `dotnet test PLT.sln` from the repository root when the .NET 8 SDK is available.
5. In the summary, list the changed behavior, test command and result, and anything that was not verified.
