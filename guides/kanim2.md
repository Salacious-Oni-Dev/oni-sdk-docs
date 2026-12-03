# kanim2: animations as text files

kanim2 is a text form of an Oxygen Not Included animation (a kanim). A kanim2 file is YAML or
JSON, one schema for both, with plain PNG images beside it. The framework turns each file into
an ordinary mod kanim while the game loads, so a building, an item or a critter uses it exactly
as it would use a kanim from a classic `anim/` folder. You need no exporter and no binary
editor, and the files diff cleanly in version control.

kanim2 has two halves:

- **The format**, in the library (`OniFramework.Library`, namespace `OniFramework.Kanim2`):
  reading and writing the text, checking it, packing frames into pages, and converting to and
  from the game's two `.bytes` files. It runs without the game, so your own tools can use it.
- **The loader and runtime**, in the framework (`OniFramework`, same namespace): loading files
  into the game, named parameters bound to the art, anims timed by the simulation, and frame
  events.

[Kanim Studio](kanim-studio.md) edits kanim2 files with a canvas, a timeline and a dope sheet.
This guide covers the files themselves and the code a mod writes to use them.

## A first file

A pump with a body and a fan that spins while it runs. Put the file and its three PNGs in
`kanim2/MyPump/` inside your mod's folder:

```yaml
kanim2: 1
name: MyPump                 # registers MyPump_kanim
atlas: pack
symbols:
  - name: base
    frames:
      - image: base.png
        pivot: [0.5, 0.0]    # bottom centre: the building's foot sits on the cell edge
  - name: fan
    flags: [onlight]
    frames:
      - image: fan_0.png
      - image: fan_1.png     # the pivot defaults to the centre
anims:
  - name: off
    rate: 30
    frames:
      - elements:            # first listed is drawn in front
          - {symbol: fan, frame: 0, transform: [1, 0, 0, 1, 0, -120]}
          - {symbol: base}
  - name: on
    rate: 30
    frames:
      - repeat: 4
        elements:
          - {symbol: fan, frame: 0, transform: [1, 0, 0, 1, 0, -120]}
          - {symbol: base}
      - repeat: 4
        elements:
          - {symbol: fan, frame: 1, transform: [1, 0, 0, 1, 0, -120], alpha: 0.9}
          - {symbol: base}
```

Then turn the loader on in your mod:

```csharp
using HarmonyLib;
using KMod;
using OniFramework;
using OniFramework.Kanim2;

public class MyMod : UserMod2
{
    public override void OnLoad(Harmony harmony)
    {
        base.OnLoad(harmony);
        if (!FrameworkVersion.Require(0, 3, "MyMod"))
            return;
        Kanim2Loader.Enabled = true;
    }
}
```

A building config that names `MyPump_kanim` now gets this art. The game log has one
`KANIM2-LOAD` line for the file.

## Loading files from a mod

- **Turn it on.** The loader is off until a mod sets `Kanim2Loader.Enabled = true` in its
  `OnLoad`. Once one mod has done so, every enabled mod's `kanim2/` folder is scanned, in the
  game's mod order. Nothing is patched until a mod turns it on.
- **Where files go.** `*.kanim2.yaml`, `*.kanim2.yml` or `*.kanim2.json` files and their PNGs go
  anywhere under the mod's `kanim2/` folder, in any subfolders.
  `Kanim2Loader.AddFolder(mod, "art/kanim2")`, called from `OnLoad`, adds another folder of the
  calling mod.
- **Names.** A file with `name: MyPump` becomes the kanim `MyPump_kanim`, as a classic
  `anim/assets/MyPump/` folder does.
- **An art-only mod needs a DLL or an empty `anim/` folder.** The game disables a mod that has
  neither, as a mod with no content, so a mod whose only content is `kanim2/` never loads
  without one. Some mod must still set `Enabled`.
- **Name clashes.** A kanim2 whose name is already taken (by a stock kanim, a classic mod kanim
  or another mod's kanim2) is skipped and the existing kanim is kept, unless the file says
  `override: true`. With `override: true` the mod later in the load order wins. A stock name
  always needs `override: true`. One mod must not ship the same name twice, as a kanim2 and a
  classic `anim/` folder or as two kanim2 files; the kanim2 copy is skipped.
- **DLC.** `requires_dlc:` and `forbid_dlc:` take a list of DLC ids and skip the file when the
  active content does not match.

### What the log says

| Line | Meaning |
|---|---|
| `KANIM2-LOAD` | one file loaded |
| `KANIM2-SKIP` | one file skipped, with the reason |
| `KANIM2-WARN` | the file loads, but a key in it will not act (for example events on an anim that is not `drive: sim`) |
| `KANIM2-PLACEHOLDER` | a skipped file left a placeholder under its name |
| `KANIM2 loaded N, skipped M` | the totals, also in `Kanim2Loader.LoadedCount` and `SkippedCount` |
| `KANIM2-BOOT` | the time the pass took, in milliseconds, by stage |

### A broken file leaves a placeholder

A file skipped for an error leaves a magenta placeholder kanim under its name when nothing else
holds that name. A building that names it still spawns, and shows the problem instead of
failing on a missing anim. `Kanim2Loader.IsPlaceholder("MyPump_kanim")` and `PlaceholderCount`
report it.

## The file format

### Top level

| Key | Value |
|---|---|
| `kanim2` | the format version, `1` |
| `name` | the kanim's name, without `_kanim` |
| `atlas` | `pack` (default): one PNG per frame, packed into pages while the game loads. `keep`: finished pages, listed in `pages:` |
| `pages` | `atlas: keep` only: the page PNGs, in order |
| `max_page` | the largest page edge the packer may use, in pixels (default 2048) |
| `padding` | pixels between packed frames (default 2) |
| `override` | `true` to replace a kanim that already has this name |
| `requires_dlc`, `forbid_dlc` | lists of DLC ids |
| `symbols` | the parts, each with its frames of art |
| `anims` | the animations |
| `params`, `bind` | named parameters and what they drive (below) |

### Symbols

A symbol is one part of the art. It has a `name`, optional `flags` and a list of `frames`.

- `flags`: any of `bloom`, `onlight`, `snapto`, `fg`, `sh`, the game's own symbol flags.
- A frame of an `atlas: pack` file names its image: `image: fan_0.png`, or one rectangle of a
  sheet: `sheet: fan.png` with `rect: [x, y, w, h]` in pixels, `y` counted down.
- A frame of an `atlas: keep` file names its page and rectangle: `page: 0` and `rect: [x, y, w, h]`.
- `pivot: [u, v]` is the frame's pivot, normalised (`[0.5, 0.5]`, the centre, is the default).
  `center:` and `size:` give the frame's centre and size in pixels when you need them exact.

The packer trims every frame to its visible pixels plus a one-pixel ring, and keeps the art
drawn exactly where the whole PNG would have drawn it. Transparent margins cost no page space,
and frames that differ only in their margins share one rectangle.

### Anims

An anim has a `name`, a `rate` in frames per second and a list of `frames`. Each frame lists its
`elements`, the symbols drawn on that frame, front first:

| Element key | Value |
|---|---|
| `symbol` | the symbol's name |
| `frame` | which of the symbol's frames, from 0 (default 0) |
| `transform` | `[a, b, c, d, tx, ty]`: a 2×2 matrix and a translation in pixels |
| `pos`, `rot`, `scale` | the same thing in parts: `[x, y]` pixels, degrees, `[sx, sy]` |
| `alpha` | opacity, 0 to 1 |
| `tint` | `[r, g, b, a]` |
| `layer` | the layer name, when it differs from the symbol |

`repeat: n` on a frame holds it for `n` frames. An anim may also carry `drive: sim` and
`events:` (below).

A file that `Kanim2Convert` wrote from an existing kanim may carry `compat:` keys. They hold
values the game's files store that kanim2 would otherwise derive, so the conversion back is
byte for byte. Files you write by hand do not need them.

## Params and bindings

A file can name parameters and bind them to what its art does. Your code sets a parameter; the
framework draws the change.

```yaml
params:
  - {name: heat, min: 0, max: 1, default: 0}
  - {name: state, values: [off, on, broken], default: off}
  - {name: temp, source: cell.temperature, min: 273.15, max: 373.15}
bind:
  - {param: heat, symbols: [glow], tint: [[0, [1, 1, 1, 1]], [1, [1, 0.5, 0, 1]]]}
  - {param: heat, symbols: [glow], scale: [[0, 1], [1, 1.5]]}
  - {param: state, symbols: [lamp], visible: [on]}
  - {param: state, symbols: [screen], swap: {broken: screen_cracked}}
  - {param: state, anim: {off: off, on: on, broken: broken}, fade: 0.5}
  - {param: temp, symbols: [body], tint: [[273.15, [0, 0, 1, 1]], [373.15, [1, 0, 0, 1]]]}
```

```csharp
using OniFramework.Kanim2;

Kanim2Params.Set(gameObject, "heat", 0.8f);        // a float param
Kanim2Params.Set(gameObject, "state", "broken");   // an enum param
Kanim2Params.Set(gameObject, "tint", Color.cyan);  // a colour param (tint: param)
float h = Kanim2Params.Get(gameObject, "heat");
```

**Params.** A float param has `min`, `max` and `default`. An enum param has `values:`. A colour
param drives `tint: param`.

**What a binding can drive.** One property per binding. The ones that act on parts need
`symbols:`.

| Property | Value |
|---|---|
| `tint`, `scale` | a ramp of `[value, output]` points, linear, or stepped with `ease: step` |
| `visible` | a list of enum values, or `{above: x}` for a float param |
| `swap` | `{enumValue: sourceSymbol}`: the source is drawn in place of each target symbol |
| `frame` | `{anim: meter}`: scrubs that anim to the param's position, as the game's meters do |
| `speed` | a ramp of play-speed multipliers |
| `anim` | `{enumValue: anim}`, with `fade:` in seconds and `queue:` |
| `offset`, `rotation`, `stretch` | `[dx, dy]`; degrees, counter-clockwise about the pivot; `[sx, sy]` on top of scale, where a negative value flips |
| `lux`, `light_colour`, `light_range` | a light anchored to the symbol (`track:` on `lux`) |
| `fx` | an effect kanim, with `fx_anim:`, `fx_when:` (`{above: x}` or a list of enum values) and `once:` |
| `sound` | an FMOD parameter, with `sound_param:` and `ramp:` |
| `digits` | a number readout on a list of symbols, for example `"0.0"`; `glyph:` with `{c}` names the glyph symbols |

`offset`, `rotation` and `stretch` draw through the framework's copy of the game's batched
animation shader, which it switches on only for a kanim group that uses one of them.

**Simulation sources.** A param with `source:` fills itself every 200 ms of game time, and not
while the game is paused. No code is needed:

| Source | Value |
|---|---|
| `cell.temperature`, `cell.pressure`, `cell.mass` | the mean over the building's cells |
| `cell.element` | the element at the building's origin cell, for an enum param that lists element ids |
| `storage.colour` | the colour of the first item the building stores, for a colour param |
| `power` | 1 while the building is operating, else 0 |
| `light` | the light level at the building's origin cell, in lux |
| `time` | how far through the cycle, 0 to 1 |

**Cost.** A `Set` that does not change the value returns at once. One that does writes only
the outputs that moved, so an idle bound building costs nothing per frame.
`Kanim2Params.Summary()` reports what the bindings did.

**Not saved.** Set your params again when a save loads, as you would for a game meter.
Simulation sources refill on their first tick.

## Anims timed by the simulation

```yaml
anims:
  - name: working_loop
    rate: 30
    drive: sim
    frames: [...]
```

An anim with `drive: sim` advances on the simulation's step instead of on rendered frames. Its
completion and its loops then fire inside the simulation step, also while it is off screen. Use
it for an anim whose end gates gameplay, such as a door or a machine cycle.

It differs from the game's own timing on purpose: a driven anim keeps time off screen, where the
game freezes most anims, and after a long frame it follows the simulation's own catch-up limit.
Pause and game speed act as usual. `AnimDrive.IsDriven(controller)` and `AnimDrive.Summary()`
show what it does. Nothing is patched unless a loaded file has a `drive: sim` anim.

## Frame events

An anim with `drive: sim` can declare events. Each fires when the anim's time crosses its
frame, on the simulation step, before that step's loop and completion callbacks:

```yaml
anims:
  - name: working_loop
    rate: 30
    drive: sim
    frames: [...]
    events:
      - {frame: 0, name: tick, payload: {n: 0}}
      - {frame: 4, name: done, payload: {last: true, tag: half}}
```

```csharp
int handle = Kanim2Events.Subscribe(gameObject, "done", e =>
{
    float n = e.Number("n");   // also e.Text("tag"), e.Flag("last")
    // e.Name, e.File, e.Anim, e.Frame, and e.Payload in file order
});
Kanim2Events.Unsubscribe(gameObject, handle);
```

- `payload:` is a flat map of numbers, flags and text.
- Events are delivered through the game's event system, as `Kanim2Events.FrameEvent` with a
  `Kanim2FrameEvent` on the controller's GameObject. Subscribing to `Kanim2Events.FrameEvent`
  yourself sees every event of that controller.
- An event fires when the anim's time crosses its frame, by the same rule the game uses for its
  own anim events. A fresh play counts from before frame 0, so an event on frame 0 fires.
- Events on an anim without `drive: sim` are not fired, and the loader logs one `KANIM2-WARN`.

## Pages

- **Shared pages.** `atlas: pack` files without `override: true` share pages by default, so
  many small kanims cost a few pages instead of one page each, and draw in fewer batches.
  `Kanim2Loader.SharePages = false` in `OnLoad` gives every file its own pages. A file with
  `override: true` always keeps its own.
- **Packing on the GPU.** Pages are composed on the GPU, and the trim and duplicate checks run
  in compute shaders shipped beside `OniFramework.dll`. A graphics device without the support
  takes the CPU path, with the same pages, and says why on the `KANIM2-BOOT` line and in
  `Kanim2Loader.CpuPageReason`.
- **Cost of packing.** Packing while the game loads costs about 1.6 to 1.9 seconds per 100
  animations of 20 frames each. Ship finished pages (`atlas: keep`) to skip it.

In the running game a kanim2 animation costs the same as a classic one: at 1,000 animated
instances, frame time showed no measurable difference.

## Hot reload while you work

`Kanim2Loader.HotReload = true`, set in a development mod's `OnLoad` or later, watches every
loaded kanim2 file. Saving one swaps it into the running game: live buildings, prefabs and new
placements all get the new art. Only the changed file reloads. A file that fails to reload
changes nothing, the last good art stays, and the log says `KANIM2-RELOAD-FAIL`. A file on a
shared page moves to its own pages until the next start. Every swap walks all anim
controllers, so leave it off in a release.

## Using the format from your own code

The library parses, checks and converts files without the game:

```csharp
using OniFramework.Kanim2;

var diags = new List<Kanim2Diagnostic>();
Kanim2File file = Kanim2Schema.Parse(File.ReadAllText(path), diags);
bool ok = file != null && Kanim2Validator.Validate(file, png => Kanim2Png.TryReadSize(
    Path.Combine(dir, png), out int w, out int h) ? new[] { w, h } : null, diags);
foreach (Kanim2Diagnostic d in diags)
    Console.WriteLine(d);   // error or warning, line, path and message
```

- `Kanim2Schema.Parse` reads YAML or JSON and returns null only for broken syntax. A shape or
  type problem goes into `diags` with its line, so `Kanim2Validator.Validate` can report the
  rest. A file with any error is skipped by the loader.
- `Kanim2Schema.Write(file, json)` writes the canonical text back.
- `Kanim2Pack.Pack` packs an `atlas: pack` file's frames into pages, the same way the loader does.
- `Kanim2Convert.Compile` turns a checked file into the game's build and anim data, and
  `KanimBytes.WriteBuild` and `WriteAnim` write the two `.bytes` files. With the page PNGs, they
  go in `anim/assets/<name>/` like any classic kanim, and a mod shipped that way needs no
  framework at runtime. Ship one form per name, never both.
- `Kanim2Convert.FromBytes` converts a classic kanim to kanim2. A converted file compiles back
  to the same bytes.

## Limits

- Bindings, events and simulation-timed anims need the framework at runtime. Classic files
  compiled from kanim2 carry the art and anims only.
- A framework older than this release reads `params:`, `bind:`, `drive:` and `events:` as unknown
  keys, an error, and skips the whole file. Require API level 0.3 when your files use them.
- Publish only kanim2 files made from your own art. Converting a game kanim is for study on
  your own machine.

## Which version to require

Everything in this guide arrived in API level 0.3 and library version 1.4:

- A mod that uses the loader or the runtime: `FrameworkVersion.Require(0, 3, "MyMod")`.
- A tool that uses only the format: `OniFramework.LibraryVersion.Require(1, 4, "MyMod")`, or a
  reference to `OniFramework.Library.dll` outside the game.
