# TestZone architecture

TestZone is the development bench for the mod family. It watches engine callbacks, runs scans, traces perception and sound, and hosts the review tools that curate animations, sounds and places.
Damian runs it at the desk. It adds no gameplay, and it ships beside the mods it inspects.

## Glossary

- A tool is a game UI window Damian opens on a key to review content and log a call or note: AnimationTool, GeoTool, SoundTool.
- A trace is a feature that logs what the game does while Damian plays, with a separate MCM tab and log file: the watcher, the perception trace, the sound trace.
- A device is the in-game object a tool is drawn as: one kit of vanilla textures with a case, screens, keys and lamps.
- A base layout is a tool's `configs/ui/<tool>.xml`, drawn in true 4:3 units with `anchor=` on its root.
- A variant is the `_16` or `_21` copy of a base layout that `stalker-manager.sh ui-variants TestZone` writes. X-Ray loads it on a 16:9 or 21:9 screen.

## Core model

Each feature has an MCM home, a logger and an output file.
A tool reads the game, plays or forces content on demand, and appends lines to a file in the logs folder.
Saved game state stays as the tool found it.

## Principles

- Dev-only. A tool or trace serves Damian at the desk or a session outside the game through the remote.
- TestZone is the only code inside the game that serves a session outside it, and it uses only xray with the modded exes' Lua overlay, Anomaly, Lua and xlibs, never another mod.
- Each feature owns an MCM prefix and tab, a logger in `TZ_LOGGERS`, and an output file.
- xlibs supplies the primitives, and only a primitive goes there (xlibs `doc/architecture.md`, Invariants). File system work is `xfs`, window building is `xcui`, and timers and slicing are `xslice`.
  What only TestZone's tools share stays in TestZone.

## Boundaries

- `_tz_manifest.script` and `_tz_init.script` hold the identity and the xlibs dependency gate.
- `tz_mcm.script` owns every option, and `build_path()` routes a key to its tab by prefix.
- `tz_help.script` opens a tool's manual page from the help elements in that tool's layout.
  A manual is its string id, then `<id>_2` and `<id>_3` while they exist, since the XML parser stops the game at load on a string line over 4096 bytes.
- `tz_ui.script` holds what every tool window shares beyond the xlibs primitives: the lamp pair, the key popup, the disk browser's rows and the file of each game run.
- The tools are `tz_anim_tool.script`, `tz_geo_tool.script` and `tz_sound_tool.script`, each with its base layout and variants in `configs/ui`.
- `tz_anim.script` is the animation bench AnimationTool plays through.
- The traces are `tz_watcher.script`, `tz_perception.script` and `tz_sound_trace.script`.
- The scans are `tz_scanner.script` and `tz_geometry.script`.
- `tz_profiler.script` holds the profiler wraps.
- `tz_commands.script` and `tz_fx.script` are console benches run through `run_string`.
- `tz_service_browser.script` is the service NPC browser behind `tz_commands`' `service_next`, `service_prev`, `service_again`, `service_go` and `service_stop`.
- `tz_remote.script` is the outside channel: the folder spool and the module reload.

## Runtime

- `on_key_press -> <tool>._on_key_press()`: when the key matches the tool's MCM bind, `_try_open()` returns on `Check_UI()`, else it shows the window and calls `Register_UI()`.
- In a tool window Damian picks an item, then plays, steps or tags it. Each tag, call or note appends one line to the tool's file, and the bottom screen shows the last two.
- Esc with no edit box focused closes the window. `hide()` stops what the tool started and calls `Unregister_UI()`.
- `actor_on_net_destroy` cleans up what a window or trace holds.
- The stroll is a state machine whose state lives in the save. `start_stroll()` stores the route under `m_data.tz_stroll`, and each stop runs warp, clear, hour, weather, hold.
  A level change rebuilds the Lua state between `save_state` and `load_state`. `actor_on_first_update` then resumes the stored stop.
  A warp is `ChangeLevel` with no fade, to the stop's smart or the level's lowest game graph vertex.
  The weather goes through `level_weathers`' manager, whose check each game hour then keeps the stroll's preset. The weather stays unpaused, since a paused weather starts no bed or ambient effect.
  Each stop moves the clock forward to the top of its hour, and a 120 s stop, 12 game minutes, then stays inside that hour.
  The stop hours sit mid-band in the presets TestZone sets (`environment/weathers/w_clear1`, `w_rain1`, `w_storm1`, `w_foggy1`): clear 6, 12, 19 and 1, rain 12 and 0, storm 12 and 1, fog 13 and 1.
- The service NPC browser lists every trader, medic and mechanic of xlibs `xdata.npc_roles` wherever his object stands, sorted by level and section, once per Lua state, so the numbers hold between runs.
  A jump moves the player on the NPC's level, else changes level to the NPC's vertices. Its state lives in the save under `m_data.tz_service_browser`, as the stroll's does.
  `actor_on_first_update` finishes a level change and finds the NPC again by id.
  The player stands on the NPC's spot from `xdata.points`, else on his floor 1.5 m from him, facing him.
  The PDA shows the number, name, section, roles, faction, smart with its hub flag, level and online state. Each jump writes a line to the `service_browser` file of the run.
  While browsing, god mode is on and stalkers ignore the player (`start_actor_ignore`). `service_stop` puts both back.
- The remote is a spool, Producer-Consumer over a folder. A 1 s timer takes the first `.lua` in `appdata/testzone/inbox` and removes it.
  It then runs the text under `xpcall`, requests a log flush, and writes a started record, then the result, to `outbox`.
  Each record carries the game's launch and its Lua state.
  A finished record ends on `end` and the run's name, and a reader waits for that line before it trusts the record.
  A file in `watch` runs when its text differs from its last run in this Lua state: on each load and edit. The writer renames a finished `.part` file to `.lua`, and a half-written file never runs.
  `error` is the dead-letter folder, and nothing clears it. A run that fails to compile or throws leaves its source and its result there, and a file the poll cannot read is copied there whole.
  When the poll starts, it closes each started record of an earlier Lua state. Within this launch the record becomes `reloaded`.
  From an earlier launch it becomes `stopped` and moves to `error` with its watch file. A watch file that crashed the game therefore never runs again.
  `testzone_remote_status.txt` is the heartbeat, written 1 s after the poll starts and every 5 s after that. A fresh file means the poll runs.
  It carries the launch, the Lua state, the level and the game hour.
- `tz_remote.load_module()` swaps a module for its edited source. It compiles first, then removes what the old module owns from five registries.
  They are the callbacks, the timers, the per-frame calls, the xsound listeners and the xbus subscribers.
  A function belongs to a module when its environment is the module table, or when a function it closes over has it. That covers TestZone's timer watch wrappers.
  It runs the new source under xray's module header, starts it, and lists the modules that still hold the old copy in a local.
- `tz_remote.load_all_scripts()` reloads every script of every mod: it rescans the scripts folder, saves as `tz_reload`, and loads that save once its `.scop` and `.scoc` exist. It gives up after 30 s.
  A load rebuilds the Lua state from the files on disk, with the game state taken from the save. It is complete where `load_module()` is fast.

## Rules and invariants

- A review tool leaves saved game state untouched. MovieTool's scene keys change the world on purpose: hour + moves the clock and weather sets the weather.
- A tool stops only the plays it started. SoundTool stops its handles and leaves every other sound playing.
- `on_key_press` fires before the UI takes the key. `Check_UI()` guards every open path, and a key typed into a note box opens no second window.
- A tool logs to `testzone.log` under its logger. A trace writes a separate file: `testzone_remote.log` (the remote), `testzone_sound_trace.log` (Sound trace),
  `testzone_arena.log` and `testzone_stroll.log` (the arena and stroll commands), `testzone_movie.log` (MovieTool), `testzone_perception.log` (Perception).
- An MCM key carries its feature's prefix: `geo_`, `soundtool_`, `movie_`, `perception_`, `profiler_`, `remote_`. A key with no prefix sits on the main tab.
- The remote runs code from a folder. It starts only with `-dbg`, a level loaded and the Remote switch on, and it never moves into xlibs.
- A reload refuses a module that declares a class, one an unlocalizer rewrites, and any module while `lua_use_functor_cache` is on, since each would keep old code running.
- The stroll puts back every setting it changed: the key prompt, god mode, and the emission and psi storm options.

## UI rules

Layout:

- A tool's base layout places every box. Lua places no box from numbers in the script.
- A tool builds its controls with `xcui.build()` from one ordered list of layout names and kinds, which is also the draw order.
- After editing a base layout, rerun `stalker-manager.sh ui-variants TestZone` and commit the variants with it. A variant is never edited by hand.
- A list box is sized only in XML. Its scrollbar is placed once, when the list is built.
- A tool reopens where it closed: its view, selected row and scroll, kept in the script until the Lua state is rebuilt, which a save load and a level change both do. SoundTool rebuilds an open pool from its recipe, which copies its outside files again.
- A tool reads playlists: a `.txt` of one item per line or a `.tsv` whose first column is the item, a `;` line a comment.
  In SoundTool a key the game knows names the game's file. An absolute path or a file beside the list is copied into the cache, and it is the game's file when its bytes equal the game's loose copy under its key, compared once on selection.
  A copy packed in an archive is never compared, and such a file stays external.
  A tab after an entry starts its play setting, which the first key plays for an external file: `2d` at the ear, `as <channel>` through that channel's play, `as bed <channel>` through the engine's bed roll, `as voice` 2.5 m out at head height, `3d <m> h<m>` at a fixed spot.
  `[browse files]` at the root opens the logs folder, and `..` climbs to the drive list, through `tz_ui.get_browse_rows()`.
  AnimationTool lists `.tsv` and `.txt` files, SoundTool `.txt` and its folders of `.ogg`.
  The list's first line is the path box, which shows where the list is. A folder or playlist pasted over it opens on Enter, through `tz_ui.parse_path()`, which drops the quotes of Explorer's "Copy as path".
- A tool writes one file per game run in the logs folder through `tz_ui.write_line()`: `<tool>_<launch date>_<launch time>.txt`, every line tab-separated as time, source (the playlist, the pool or the level), what was pressed, the item, the tool's own details, the note last.
  The launch time is `os.time() - os.clock()`, since `os.clock` counts from process start, so every Lua state of one run finds the same file.
- AnimationTool and MovieTool dock right and GeoTool left, and the world stays visible beside them. SoundTool fills the middle.

Style, an analog Soviet device built from vanilla parts:

- Each tool is a separate device with a key family and a screen color of its kind, and every tool shares one title row.
  The title sits left, and the green lamp, the red lamp and the info key sit at the right edge.
- Every tool's keys are the PDA radio player's: keys in the radio key's outline with a cut corner at each group end. A key shows one icon and no word, and its popup names it.
- An icon is an xlibs icon, named `xlibs_icon_<tabler name>` in the layout, 16 units square, drawn 1:1 at 30 px on a 2560x1440 screen. The same action uses the same icon in every tool.
  `tools/tz-icons.py layout` writes each icon's id into the base layouts.
- Play, stop and volume down and up are the vanilla PDA radio icon keys at their native 60x30. SoundTool keeps the radio keys for previous and next too, as Damian ruled.
  In AnimationTool and MovieTool, previous and next are chevron icon keys. One chevron steps to the next item and two jump to the next group, as MovieTool's squad keys do.
  They keep vanilla's pairs, volume down and up, prev and next, stop and play, each pair closed by the cut corners its two keys carry.
- Four kinds of key, one look each. A command acts once, and a toggle lights its green diode and brightens its icon.
  A choice lights one member of its joined group with the lit key texture, and a value is a glass screen beside the keys that change it.
- A key's popup shows its word after the cursor rests 500 ms, checked every 50 ms by `tz_ui.update_tip()` in the window's `Update` on `time_continual`, since paused game time would hold it.
  X-Ray's button hint waits a fixed 700 ms (xray `UIButton.cpp`, `CUIButton::Update`), and its strings load only at game start (`string_table.cpp`, `ReloadLanguage`).
- The info key is the PDA's circled i. The add-note key is a radio outline key with its plus drawn as two bars, so its stroke is heavier than a font's.
- The good and bad keys, a thumbs-up and a thumbs-down, form one key group with the add-note key beside the note.
  Their glyphs are the xlibs thumb-up and thumb-down icons, tinted the plus's gray in the layout.
- A key wider than its texture draws in frame-line mode, its ends at native size and its middle repeated.
  `configs/ui/textures_descr/tz_ui.xml` names those parts as cut-outs of vanilla textures, and X-Ray stretches a plain button's texture to the button (`UI3tButton.cpp`, `CUI3tButton::DrawTexture`).
- A screen is a gray rim, (50,50,50), with its glass 1.5 units inside, both the vanilla white rectangle tinted in the layout.
  SoundTool's glass is dark with car-stereo orange text, AnimationTool's dark with soft cyan, MovieTool's grey-green with near-black text like a camera LCD, and GeoTool's olive with dark text, the live readings on a lighter olive.
- Every window sits on the same opaque bevelled body, tinted rectangles named in `tz_ui.PANEL`. The note and the selected line sit on the screens' dark glass.
- A button acts on a click. A toggle holds a state and shows it lit. A texture is never stretched: frames and screens repeat their middle.
- Output shows on screens, lamps and lit keys. Input is the game's normal edit box.
- A green lamp lights while the tool runs something, and a red lamp lights when it stops. The unlit lamp is dimmed.
- The window carries the tool's name and the control labels, and no other text.
- The info key shows the tool's manual.
- MovieTool's keys sit on framed plates, one per task (SCENE, CAMERA, PATH, EFFECTS): a lighter fill, a faint border, the gold caption inside at the top.
  `tools/tz-icons.py layout` writes them from one table.
  Its camera modes, off, pov, chase, orbit, free and path, form one choice, since each replaces the running one. Speed, fov and calm show their value between the keys that change them.
  The path key sits on the PATH plate beside the keys that build a path, and lights like the camera keys while a path flies.
  The window lets the player walk while it is open (`AllowMovement`). A key it does not handle reaches the player as a move (xray `UIDialogHolder.cpp`, `CDialogHolder::IR_UIOnKeyboardPress`).
- Its top screen shows every setting the tool changed, as name and value pairs in the order of the plates. Its bottom screen, the status, logs what the last two presses did, with the time.

## Components

Each MCM tab is one component, in tab order.

- Main holds the callback watcher, the periodic stats, the deep introspection, the scans, the timer queue watch, the rate limit and the AnimationTool key.
  The watcher lists the 227 callbacks of vanilla, the overlay and our local build, and registers only those in axr_main's intercepts (`tz_remote.get_intercepts`).
  Its handlers only count and log. The per-frame and per-shot ones in `HIGH_RATE` wait for High-rate callbacks.
- Profiler wraps suspect functions with `xprofiler` and reports slow calls.
- Perception traces what the stalkers and mutants near the actor hear, see, remember and fear, and whom they pick as enemy.
- GeoTool holds its key and the refresh period. The window shows the position and every place check, refreshed while it is open.
  A note saves the spot with every reading to the GeoTool file of the run.
  Ring draws a circle of `debug_render` lines on the ground around the player, one point every 1.5 m, at a radius of 5 to 100 m, 25 by default.
  Each point sits on the walking grid's cell (`level.vertex_id`, `vertex_position`), else on a short ray down from 3 m above the centre, else the ring leaves a gap, so trees never lift it.
  Its lines take ids from 61000, at most 419, and go on a toggle, a level change or a load. A 100 m ring costs about 1.8 ms once, measured at 0.2 ms per 48 points.
  Range is a HUD window showing `level.get_target_dist()` every 0.1 s, a dash when it reads 0, and it hides while `hud_draw` is off, as MovieTool's film sets it.
  A note made with the ring lit keeps its radius and centre.
- SoundTool holds its key. The window plays channels, voice and any `.ogg` on disk, and writes good, bad or a note for the selected sound to the SoundTool file of the run (`add_verdict`), as AnimationTool does for a motion.
  It names each file's producer, the X-Ray or vanilla code that plays it: a channel, a script theme, a thunder strike, an NPC voice or a creature.
  The first key reads `game` for the game's file and replays it the way its producer does, each click its own roll: a mod's own player through `xsound.find_producer`, a channel through xsound's copy of vanilla's channel play, unfiltered (`xsound.play_at` `unfiltered`), an actor theme 2D at 0.8.
  A channel counts as played when a level of `level_maps_single` plays it in a section some weather names in its `ambient` key. A bed section comes from the level's ambient file when it holds the section, else from `ambients.ltx` (xray `Environment_misc.cpp:715-717`).
  A dynamic section comes from the level file alone (anomaly `sound_ambient.script:34-40`). The level index is built once per Lua state.
  A channel rolls as on the current level when that level plays it, else on a level that plays it dynamic, a surface level first, else as a bed. The roll and the volume take that level's underground flag (`xsound.compute_sound_dist`, `compute_channel_volume`).
  A producer the tool cannot replay exactly (an effect, thunder, an NPC line, a creature, an object theme) says the game plays it and the tool cannot yet (tz25).
  For an external file the first key reads `list` and plays the file's playlist setting, and an external file has no game play.
  When the first key cannot play the selected sound its label is dimmed, play plays nothing, and the screen gives the reason, so no mode falls back to another unseen.
  A playlist opens with the first key lit. 2D plays at the ear, and 3D camera-forward at a preset or typed distance, with a height, and a falloff the two boxes override when both are filled.
  The MCM option `soundtool_mute` vetoes every play the seven engine sound seams reach, and the tool's own plays pass under a flag. It holds xray's level music factor at 0, which is never saved, and stops the actor's looped wind and rain.
  `on_game_start` applies it before any bed, wind or music starts, so a save and load with it on silences what was already playing, and an option change applies it at once. A level change or a load lifts it at `actor_on_net_destroy`, so the main menu keeps its music, and the next load applies it again.
  The channel index is xsound's one walk of the channel root. The theme, thunder and effect indexes walk `script_sound.ltx`, `thunderbolts.ltx` and `effects.ltx` once per open, and the open line logs their cost.
  A file from outside the game is copied into `sounds/sound_tool_cache`, and the index rescans once per batch. The game plays only indexed names.
  The first copy gives the folder its own mount, `$sound_tool_cache$` through `xfs.register_mount`, and a batch rescans that folder alone. An exe without `FS_Path` rescans `$game_sounds$`.
- MovieTool holds its key. Film hides the HUD with `hud_draw 0` and `show_all_ui`, turns on god mode, and answers no to every `on_enemy_eval` on the player.
  Time steps `time_factor` down to 0.1 and `freeze_time` stops it; camera moves run on `time_continual`, so they keep moving in a frozen world.
  The camera modes POV, Chase, Orbit and Path drive the custom camera through `level.set_cam_custom_position_direction` each frame while one runs, smoothed by the engine's own camera filter (xray `EffectorBobbing.cpp:131-168`).
  A shot opens at the player's own `fov` until a fov key sets one, and the player's value comes back when it stops.
  Chase sits over a stalker's right shoulder and looks at his best enemy, read every 250 ms of real time, when it stands ahead of him, else ahead. A mutant is chased from behind and above.
  POV looks along the head bone axis that points where the creature faces, picked once per target from `matrix():setHPB(bone_direction)`, with the horizon level, so every skeleton works without a table.
  A stalker's POV sits at his eyes, the midpoint of his model's `eye_left` and `eye_right`, 2 cm ahead, with his head hidden.
  The eyes are read as an offset in the head bone's frame before the hide, because hiding pulls the eye bones in.
  A mutant's model has no eye bones. Its POV is locked to the head with no X-Ray smoothing, above the head top and ahead of the face.
  Rays on the mutant's collision shape find both, and the look alone is eased in Lua.
  With the window closed, the mouse turns the POV view off the head's look, up to 70 degrees sideways and 45 up or down, at the player's `mouse_sens`.
  `on_before_mouse_move` is registered only while a shot runs. It returns true for those moves, and the player's view stays still.
  A new target or a stop puts the look back on the head.
  Path flies a Catmull-Rom curve through keys taken from the current view (`device().cam_pos`, `cam_dir`), eased over the whole path; Free is the engine's `demo_record`.
  The player stays put until the target walks past two thirds of the online radius, then rides 10 m above it to keep it online.
  On death, or when a stalker filmed standing goes down in vanilla's wounded state (`xcreature.is_wounded`), the camera holds 1.5 s of real time on the body, and a target gone offline ends the shot.
  It then follows the killer, else the nearest standing creature with an enemy selected (`xcombat.get_best_enemy`). A down stalker has no killer, so he hands off to that fighter.
  With kill slow lit, that death plays at a quarter speed for 2 s of real time, which carries into the next shot. A pause wins, and a stop or reset puts the set speed back.
  A failing engine call can make the crash-save hook save the game, and the save ends the shot midway, so a shot change reads the shot's fields before the head goes back.
  Depth of field, a `.ppe` filter, a cyclic camera shake and a letterbox drawn as a render dialog make the look.
  Reset, a save, a level change, the main menu or the player's death ends every mode and puts back the camera, film, time scale, lens and look.
  Reset also puts back fov, calm and the player's view, and keeps the path keys.
  A camera key films the creature under the crosshair, else the nearest one with an enemy selected, else the nearest one.
  Prev and next step through the target's squad, or to the nearest creature when it is alone. Squad jumps to the next squad's leader.
  Screenshot checks the screenshots folder after the shot and says whether the game saved a file.
  A watch, `start_watch(id, opts)` from the remote, films one creature under Chase and takes a tagged shot (`tz_commands.write_shot`) each second, 8 by default,
  since the game writes at most one screenshot a second, its file named to the second. It logs `[WATCH] watch= frame= shot= id= t=` per frame, the id the filmed one after a death hand-off,
  waits one period after the last shot so the frame is written, then puts back the camera and film mode when it turned film on. `get_watch(n)` returns the ended record, `stop_watch()` ends it early.
  `hud_draw 0` leaves a mod's custom statics and render dialogs drawn, since `CUIGameCustom::Render` draws them unconditionally (xray `UIGameCustom.cpp:90-119`).
- Sound trace logs every play of the soundscape with its channel, distance, loudness, map and weather to `testzone_sound_trace.log`.
  Its `vol_eff` and `vol_music` fields are the console sliders from 2026-11-27, and earlier logs hold the script multipliers under the same names.
- Remote holds the switch for the folder spool, written to `testzone_remote.log`. `stalker-manager.sh testzone-send` is its outside half.
- `tz_commands.write_shot()` is the remote's screenshot. It shows a tag over the 16 nearest live stalkers and mutants within 100 m on screen, through the `shot_tag` nodes of `tz_movie_tool.xml`,
  re-placed each frame from `game.world2ui`. After two frames it calls `write_screenshot()`, which copies the frame drawn with those tags, then writes the record and closes.
  A stalker's tag shows `<id> <name> <community> <hp%> <m>` over his head bone, a mutant's `<id> <section> <hp%> <m>` 1 m over its position, since a missing bone warns under `-dbg`.
  The record goes to `testzone.log` as `[SCREENSHOT] shot=<n> path=<file> cam=<x,y,z> level=<name>` and one `[SCREENSHOT] tag shot=<n> id=<id> x=<px> y=<px> d=<m> text=<tag>` per tag,
  so the image joins every log on the engine id. `get_shot(id)` returns the record once, and `stalker-manager.sh testzone-shot` polls it and copies the shot.
- Development sets the log level and flush for every logger in `TZ_LOGGERS` and resets every option.
