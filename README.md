# VESC F4 ESC Hardware

This repository keeps the verified VESC F4 ESC hardware and its future board
revisions in one Git history. Each physical PCB revision is a separate KiCad
project so schematic-to-PCB synchronization and annotation cannot cross
between boards.

## Version layout

- `main`: frozen stable hardware baseline.
- `hardware/v0.2`: next ESC revision, derived directly from the V0.1 layout.
- `hw-v0.1.0`: annotated tag for the verified V0.1 baseline.
- `../VESC_F4_PCB_V0.1`: detached worktree for opening or exporting V0.1
  while V0.2 is being edited in this directory.

The two boards share one Git repository, not one mutable KiCad project. This is
intentional: one `.kicad_pro` should have one primary schematic/PCB pair.
Separate projects avoid accidental annotation, netlist, and footprint updates
being written to the wrong revision.

## Working on V0.2

```bash
git status
git diff --stat main...HEAD
```

Edit the V0.2 project in this directory. Treat the V0.1 worktree as a
read-only reference. Do not merge V0.2 into `main` until the new board has
passed schematic checks, DRC, and hardware validation.

Before fabrication, commit all source changes and create a release tag:

```bash
git add VESC_F4_PCB.kicad_pro VESC_F4_PCB.kicad_sch \
  power.kicad_sch VESC_F4_PCB.kicad_pcb fp-lib-table sym-lib-table
git commit -m "feat(hw): release V0.2 PCB"
git tag -a hw-v0.2.0 -m "VESC F4 ESC hardware V0.2"
```

## Versioning rules

- Put different board outlines, placement, routing, footprints, or connection
  changes in a separate PCB revision.
- Use KiCad assembly variants only when the PCB geometry and connectivity stay
  identical and only fitted parts or values change.
- Commit the KiCad project, project-local libraries, documentation, BOM, and
  production outputs. Do not commit lock files, local UI state, editor history,
  or regenerable analysis runs.
- Keep custom library identifiers (`SeEx`, `SeExMerged`, and footprint names)
  unchanged when vendoring libraries; changing only the library path preserves
  schematic and PCB links.

## Portability note

V0.1 was frozen exactly as verified. In V0.2, the required custom symbol and
footprint libraries are vendored under `libraries/`. Third-party 3D model paths
may still depend on the local `${SeExMerged}` environment variable; the board
source and fabrication data do not depend on those models.
