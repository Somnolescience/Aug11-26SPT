# Dumper (archived copy)

Copied unchanged from [sp-tarkov/assembly-tool](https://github.com/sp-tarkov/assembly-tool)
at commit `7d91dde`, the last commit before upstream removed it in `9eb0de4`
(2025-11-17, "Remove old dump tool, cannot be used anymore"). Upstream license: `LICENSE.txt` (MIT).

Contents:
- `DumpLib/` – the in-client loop (`DumpyTool.cs`), helpers and `DUMPDATA/` configs
- `AssemblyLib/Dumper/` – the assembly patcher that builds the dumper package
- `AssemblyTool/Commands/Dumper.cs` – the CLI entry point

Kept for reference only. It is not wired into this solution and depends on
the rest of assembly-tool (AssemblyLib) to build. It does not work against current EFT.
