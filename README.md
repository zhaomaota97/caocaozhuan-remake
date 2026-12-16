# Desktop native source reconstruction

## Ready-to-run build

Download the complete self-contained Windows build from the
[latest release](https://github.com/zhaomaota97/caocaozhuan-remake/releases/latest).
Extract `caocaozhuan-remake-v1.0.0.zip` and run `caocaozhuan-remake/Ekd5.exe`
from inside the extracted directory. No original game installation is
required, and the directory can be copied to another compatible Windows
machine as a whole.

The files are not encrypted. The game's `.e5`, `.e5s`, `.eex`, `.wav`, `.avi`,
`.dll` and `.exe` files are binary formats, so GitHub may display their API
payload as base64 or unreadable bytes. The `recovered/*/text.asm` files are
per-instruction MASM source and intentionally contain hexadecimal byte
directives alongside disassembly comments. Use the release ZIP for normal
installation rather than opening individual binary files in GitHub's source
viewer.

The same complete build is also retained at `release/caocaozhuan-remake/`
inside the repository for source-level inspection.

The release contains the rebuilt game modules, all game resources, fonts,
portraits, battlefield data, sound effects and music. It has no symbolic links
or junctions and does not read assets from an external game directory.

## Reconstructed source

Recovered instruction source, code-free module templates, build tools,
manifests and acceptance evidence are included in this repository.

This tree is the Windows-only source reconstruction of `Ekd5.exe` and its
runtime DLLs. It is not a remake and it does not share game logic with the Web
implementation.

## Acceptance target

The canonical reference is the untouched game directory. A completed rebuild
must run without loading executable code from `Ekd5.exe`, `AutoDLL.dll` or
`Koeicda.dll`, while remaining indistinguishable from the reference under the
same Windows version, locale, DPI, display mode, audio devices and input trace.

Variable names and source file organisation need not match the lost original
source. Machine-level behaviour, memory layout, call order, Win32/GDI state,
rendering surface, audio commands, timing and observable window behaviour do.

## Reconstruction policy

- The shipped binary is the only authority for behaviour.
- Each recovered function is tracked by its original image base address.
- A function may remain an assembly implementation while its semantics are
  being recovered. It may not be replaced by an invented higher-level model.
- A function advances from `untranslated` to `assembly-source` and then to
  `cxx-source` only when its differential checks pass.
- External resources remain byte-identical to the shipped game unless a
  documented source reconstruction artifact replaces them exactly.
- The original executables are test oracles only, never shipped runtime
  dependencies of the rebuilt executable.

## First baseline

Generate or verify the immutable reference inventory from the repository root:

```powershell
python desktop-native/tools/build_reference_baseline.py
python desktop-native/tools/build_reference_baseline.py --check
```

The command writes:

```text
desktop-native/manifests/reference-modules.json
desktop-native/manifests/function-ledger.json
desktop-native/manifests/baseline-summary.json
```

## Recovered module source

The exact assembly-source baseline is documented in
`docs/desktop-port/mechanical-source-baseline.md`. Its reproducible pipeline is:

```powershell
python desktop-native/tools/recover_module_sources.py
python desktop-native/tools/assemble_recovered_text.py
python desktop-native/tools/snapshot_module_templates.py
python desktop-native/tools/verify_no_executable_template_code.py
python desktop-native/tools/build_recovered_modules.py
python desktop-native/tools/stage_recovered_runtime.py
```

The last command stages a runnable copy at
`desktop-native/build/recovered-runtime/` using only rebuilt modules and the
game's non-code resources.

Run every source, template, module and resource gate with:

```powershell
python desktop-native/tools/run_desktop_acceptance.py
```

