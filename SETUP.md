# Nintendo DS Menu

Extract the Windows release and open `nds-recomp.exe`. Select your original
Nintendo DS firmware dump and press **Play**. Both 128 and 256 KiB firmware
images are supported. The menu opens with an empty cartridge slot.

The original ARM7 and ARM9 BIOS files are also required to boot the original
firmware. The launcher finds `biosnds7.rom` and `biosnds9.rom` beside the
firmware, or asks you to select the missing file. Each choice is remembered.
The original firmware and BIOS files stay read-only. Keep
`firmware-state.bin` when updating to retain your console settings. Existing
`menu-inputs.cfg` choices are imported automatically.

The shared launcher includes the engine's Mods page, input bindings, touch
controls, screen layouts and visible Diagnostics recording choice. The
original menu uses its original screen aspect; no widescreen mod is offered.

## Building from source

Initialize recursive submodules. All generation, compilation and packaging
are owned by the pinned engine; this repository contains title data and art.

```powershell
git submodule update --init --recursive
python ndsrecomp/tools/nds.py --title game.toml --build-dir G:/Build/nds-menu --rom path/to/firmware.bin --toolchain-bin C:/msys64/mingw64/bin --jobs 8 build
```

An optimized release uses `--profile release --bios-dir path/to/original-bios`.
The BIOS directory is used for isolated compiler-training Play only; no
retail BIOS or firmware bytes are compiled or shipped in the release.
The engine's `stage` and `package` commands produce the application and ZIP.
`package` also requires default-history source pins and an `--archive` path.
The BIOS identities and the 256 KiB firmware reference used for qualification
are recorded in `inputs.toml`. Each console's original firmware may have a
different hash; its original contents are validated when booted.
