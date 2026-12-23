# rust-uasset

Reads Unreal Engine editor packages (`.uasset` / `.umap`, UE 4.21 – 5.8) and prints them as compact,
LLM friendly text (or JSON).

## Usage

```
cargo build --release
target/release/uasset [OPTIONS] <PATH>...
```

`PATH` is a file or a directory (searched recursively for `.uasset` / `.umap`).

| Option | Meaning |
|---|---|
| `-o, --output <FILE>` | write to a file instead of stdout |
| `--json` | JSON output (JSON lines when several files are given) |
| `-v, --verbose` | everything: pin types, node positions, registry tags, undecoded data, metadata |
| `--summary` | header, asset registry tags and dependencies only |
| `--imports` / `--exports` | print the import / export tables |
| `--nodes` | print graphs as numbered node listings instead of pseudocode |
| `--animations` | print the keys of widget animations instead of one summary line each (implied by `-v`) |
| `--no-other` | hide objects that are not part of the main view |
| `--max-string <N>` | shorten long strings (default 2000, 0 = unlimited) |

## What is shown

- **Blueprints** (actor, widget, anim, editor utility, ...): parent class, interfaces, variables with
  types, defaults and flags, component tree (SCS) and inherited component overrides, widget tree with
  slot settings, MVVM view models and view bindings (one line each, e.g.
  `Label.Text <- PlayerVM.Health [OneWayToDestination]`, conversion functions shown as calls), class
  defaults, and every graph as pseudocode:

  ```
  event ReceiveBeginPlay() [override] {
      super.ReceiveBeginPlay()
      goto L1_MacroForEachLoop
  }

  event OnPlayerInitialized() [override] {
      super.OnPlayerInitialized()
      if (HasAuthority()) {
          goto L1_MacroForEachLoop
      }
  }

  L1_MacroForEachLoop: {
      for (Element, Index in CapsuleComponent.GetOverlappingActors(ClassFilter: /Game/.../BP_Volume.BP_Volume_C)) {
          if (let AsBPVolume = cast<BP_Volume_C>(Element)) {
              AsBPVolume.HandleOverlapBegin(Character: self)
          }
      }
  }
  ```
  Exec wires become statements (`if`, `switch`, loops for the standard macros, `await` for latent
  calls, `goto` to labelled shared blocks where wires merge), pure nodes become inline expressions,
  math library calls become operators. Overrides that only call `super` are omitted (listed in a
  comment). Anim graphs print the pose pipeline as `let` statements; state machines list states,
  aliases and transitions with their rule expressions. `--nodes` prints the raw node listing instead.
- **Widget animations**: one line per animation by default (duration, number of bindings, tracks and
  channels). `--animations` prints every animated widget, track and channel with its keys in seconds
  and display-rate frames, and adds a `widgetAnimations` key to the JSON output:

  ```
  #### Intro: 0.5s, frames 0..15 @ 30 fps (tick 60000/s)
  Icon (Image):
    RenderOpacity (FloatTrack):
      FloatCurve: 0s[f0]=0.0 linear, 0.5s[f15]=1.0 cubic
  ```
  Tangents (value per tick) are shown for user and broken tangents or weighted keys; `-v` shows them
  for every key, plus raw ticks. Curves are reported as stored, not sampled. A section without a stored
  range uses its class default (`[0s, 0s]` for most sections, open for the event trigger, bool,
  visibility, fade and other sections whose constructor sets an infinite range); keys
  outside a section's range are never reached and are flagged with `!!`. When the compiled copy of the animations
  in the generated class differs from the saved blueprint (the blueprint was changed but not recompiled),
  a `!!` warning lists the affected tracks; JSON reports it as `compiledAnimationDifferences`.
- **Materials / material functions**: settings, comments, parameters and HLSL-like code for every
  connected output (`BaseColor = lerp(...)`); shared expressions become `let`s and expressions not
  connected to any output are listed. The HLSL of Custom nodes is printed as functions above the
  material (identical nodes share one) and called from it. Additional outputs are `inout` parameters,
  read as members of the result (`Mix.Mask`):

  ```
  hlsl Custom_Mix(A, B, Mask: inout float) -> float3 {
      Mask = saturate(A.x);
      return lerp(A, B, Mask);
  }

  material M_Foo() {
      let Mix = Custom_Mix(A: Tint, B: float3(1.0, 0.0, 0.0))
      EmissiveColor = Mix
      Opacity = Mix.Mask
  }
  ```
- **Material instances**: parent, scalar / vector / texture / static switch parameters, overrides.
- **DataTables**: row struct and one line (or block) per row.
- **String tables**: namespace and one `Key = "Source"` line per entry, with dev notes (uncooked UE 5.8+
  packages) as a comment and entry meta data below it; JSON reports them as `stringTable`.
- **DataAssets and any other asset**: all tagged properties of the main object.
- **Interchange import data**: the attribute storage of Interchange nodes (source file, factory settings,
  ...) under `Attributes`.
- **User defined enums / structs**: values with display names, fields with types and defaults.

## Library

```rust
let asset = rust_uasset::Asset::open(std::path::Path::new("BP_Foo.uasset"))?;
println!("{}", asset.to_text(&rust_uasset::render::Options::default()));
```

`asset.package` holds the summary, names, imports and exports; `asset.objects` the decoded
properties and native data (DataTable rows, graph pins, struct fields, ...) of every export.
`asset.widget_animations()` returns the animations of a widget blueprint as bindings, tracks, sections,
channels and keys.

## Limitations

- Cooked packages with unversioned properties cannot be decoded (no type information in the file).
- Bulk data (texture/mesh/audio payloads) and Kismet bytecode are skipped.
- Package-level compression and big-endian packages are not supported.

## Tests

`cargo test` runs on the assets in `tests/data`. To also check a local folder of assets that must not
be committed, set `UASSET_TEST_DIR=/path/to/assets`.
