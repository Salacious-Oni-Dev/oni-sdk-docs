# Kanim Studio

Kanim Studio is an animation and building editor that runs inside Oxygen Not Included. You
paint the parts of a kanim, animate them on a timeline, see the result drawn by the game's own
renderer, and export it to a mod. It can also turn the animation into a buildable building,
with its footprint, ports and logic, that runs without the studio.

The studio ships in the `OniLiveDev` host mod of
[oni-livedev](https://github.com/Salacious-Oni-Dev/oni-livedev), beside hot reload. It is a
development tool: install it on a development install, not in a game you play.

The files it works with are described in [kanim2](kanim2.md).

## Installing

1. Follow `LIVEDEV.md` in
   [oni-dev-environment](https://github.com/Salacious-Oni-Dev/oni-dev-environment) to build the
   host mod and copy it into the game's `mods/dev` folder. The build also places the code
   editor's libraries in the host's `lib/` folder; copy that folder with the mod.
2. Install the framework (see [Installing and removing](installing.md)). The studio's basic
   painting and animation work without it. Saving as kanim2, making buildings and the logic
   editor use the framework's library, `OniFramework.Library`.
3. Enable the host mod and start the game.

## Opening the studio

- **From the main menu:** the **Kanim Studio** button. Choose **New project** or **Load project**.
  A new project asks for a name of lowercase letters, digits and `_`; that name is also the
  kanim's name.
- **From a running game:** **Kanim Studio** in the pause menu. The game is saved and paused,
  and the world and HUD are hidden while the studio is open. **File > Back to game** returns to
  the colony with the project still open; the pause menu then offers **Back to Kanim Studio**.
- **From a building:** in sandbox mode, a building's menu has **Edit in Kanim Studio**. Choose
  a new project (a copy with its own art), or edit the building's own art in place.
- **At launch:** the `--kanim-studio` launch option opens the studio directly.

The canvas does not need a save or a colony, so it works on a fresh install.

## The window

The layout and shortcuts follow common painting programs: tools, colour and brush settings in
one column, layers and a navigator beside them, the canvas in the middle, and the timeline and
dope sheet below it.

- **Layers** are the kanim's symbols and their elements. Each has visibility, lock, opacity,
  masks and layer sets.
- **Tools:** Pencil, AirBrush, Brush, Water Color, Marker, Eraser, Bucket, the selection tools
  (rectangle, lasso, magic wand, selection pen and eraser), and a reference image you can move,
  scale, turn, flip and fade.
- **Timeline:** every part has property tracks (position, rotation, scale, skew, colour, image
  frame, draw order, visibility) with hold, linear, Bézier and eased keys. The dope sheet shows
  the keys per part, and the graph editor shows a property's curve. Onion skin and a motion path
  show the frames around the current one.
- **Banks:** each animation of the kanim (for example `off`, `on`, `working_loop`) is a bank,
  chosen below the canvas.
- **Bloom preview** shows the glow of parts flagged for bloom, as the game draws it.

### Shortcuts

| Key | Action |
|---|---|
| N, B, V, C, E, G | Pencil, AirBrush, Brush, Water Color, Eraser, Bucket |
| A or M, L, W | Selection, Lasso, Magic Wand |
| `[`, `]` | brush size smaller, larger |
| X | swap primary and secondary colour |
| Space + drag | pan the canvas, from any tool |
| H, Delete, End | flip the view, rotate it 90° left, rotate it 90° right |
| Home, Esc | reset the view's position, reset the whole view |
| Ctrl+Z, Ctrl+Y | undo, redo |
| Ctrl+T | transform the layer |
| Ctrl+S | save the project |
| Enter, `.` | play or stop, next frame |
| Alt+O, Alt+P, Alt+G, Alt+B | onion skin, motion path, graph editor, bloom preview |
| Tab, F11 | hide the panels, full screen |

**Others > Keyboard Shortcuts...** lists every shortcut.

## Making an animation

1. **Draw the parts.** Paint each part on its own layer, or use **Layer > Import Image...** to
   bring in a PNG. A part that moves on its own (a fan, a lamp, a door leaf) needs its own layer.
2. **Animate.** Pick a bank, move to a frame, and change a part's position, rotation, scale or
   colour. With **Auto Key** on, every change writes a key. **Animation > Bake keys** writes the
   frames the game plays from the keys.
3. **Generate the common motions.** **Animation > Generate pulse...** makes a pulse, bob, squash
   or vibration from presets, per part. **Animation > Generate fill meter...** turns a level part
   into the meter bank that a storage building fills.
4. **Share a preview.** **File > Export animation to GIF...** writes a GIF of the current bank.

**File > Save** saves the project. Projects are kept in the game's own data folder, under
`kanim-studio/projects/`, one `.kstudio` file each. Saving never changes a mod: only Export
does.

## Starting from an existing kanim

- **File > Copy from game...** copies a kanim the game has loaded into a new project, so you can
  study how it is built or use it as a starting point on your own machine.
- **File > Convert to KANIM2** converts the open kanim to a kanim2 text file.

Publish only art you made. A project copied from the game's art is for your own machine.

## Exporting to a mod

**File > Export to game/mod...** writes the project into a mod:

- **A new mod.** The studio creates a mod in the game's `Local` mods folder, with its own
  `mod.yaml` and `mod_info.yaml`, and enables it. The mod loads at the next start of the game.
- **An existing studio mod.** Each mod the studio made before is listed; export updates it.
- **Overriding a game kanim.** When the project has the same name as a kanim the game already
  has, the exported mod replaces it in the game.

The exported folder is an ordinary mod. Copy it into your own mod project, and add your own
code beside it.

## Making a building

**Make it a building...** in the export dialog turns the animation into a building:

- **Start from a game building** to take its footprint, its ports and its behaviour, with your
  art. Or start blank.
- **Build menu icon:** use a frame of the canvas, or paint the `ui` animation as its own image.
- **File > Building Logic...** opens a flow chart of the building's rules: what it reads (its
  inputs, its storage, its cell) and what it does. The rules are saved as data beside the
  building and run on the game's 200 ms tick.
- **File > Building Code...** shows the game code of the building you started from, and an
  editable copy that the studio compiles into your building's own assembly.

A new building is registered when the game starts, so it appears after the next start.

### At runtime

An exported building runs without the studio and without `OniLiveDev`. Its runtime is in the
framework's library (`OniFramework.Studio` in `OniFramework.Library`):

| Type | What it does |
|---|---|
| `KanimClones` | registers each studio building as a copy of its base building with the new kanim |
| `KanimPorts` | the building's ports, read from the file beside its kanim |
| `KanimBuildData` | the building definition values the studio sets |
| `KanimCloneLoop` | replays the banks that loop when the building is placed |
| `CloneLoopRule` | which banks replay when they finish |
| `KanimCloneMeterGlide`, `MeterGlideRule` | a fill meter glides to each new level instead of snapping |
| `LogicGraph`, `LogicGraphRunner` | the building's logic chart: its node catalogue, text format, checks and the runner on the 200 ms tick |
| `CloneTune` | the component numbers the logic chart sets |
| `StudioHooks` | lets the studio receive log lines and back up a file before a write; without the studio, lines go to the game log |

Players of a mod with a studio building need the framework installed. The exported
`mod_info.yaml` does not declare that dependency: state it on the mod's page, and when the mod
has code of its own, check it there with `LibraryVersion.Require(1, 4, "MyMod")` (see
[Writing a mod](mod-authors.md)).

## Reporting a problem

**Report Issue** on the studio's top bar writes one zip to your Documents folder, under
`Klei/OxygenNotIncluded/bug-reports/`. It holds a screenshot, a copy of the save, the game log
and the studio project. Attach it to an
[issue](https://github.com/Salacious-Oni-Dev/oni-livedev/issues).
