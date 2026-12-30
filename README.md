# Onfall

Onfall is an offline-first combat and encounter tracker with a bundled 5.5e (D&D 2024) System
Reference Document 5.2.1 ruleset and a versioned, data-driven runtime for homebrew or independent
games. The SRD is one protected ruleset, not an implicit engine default: a project can fork it or
start from a genuinely blank generic foundation. It does not rely on material from proprietary
rulebooks outside the SRD. Multiplayer support is planned for the future.

The SRD material is supplied through a separate bilingual content pack (Italian and English) for
guided character creation, class progression, feats, actions, spells, equipment and creatures. See the
[SRD attribution and licence](#srd-attribution). Onfall's engine, user
interface and bundled encounter examples are original, while desktop and Android share the same
engine, data and screens.

> **About this repository.** This page presents Onfall through documentation and screenshots.
> The source code is private. This repository contains no installers or playable builds.
> See [License](#license) for terms of use.

## Contents

- [What it is](#what-it-is)
- [Modular rulesets](#modular-rulesets)
- [Starting a session](#starting-a-session)
- [The battle](#the-battle) and [the enemy CPU](#the-enemy-cpu)
- [The Compendium](#the-compendium) and [the SRD content pack](#srd-content-pack)
- [Settings](#settings) and [Android or compact layouts](#android-and-compact-layouts)
- [Architecture](#architecture), [versioning](#version), and [running the project](#run)
- [License](#license)

## What it is

Six parts living on the same engine:

1. the **Compendium**, an editable archive of characters, creatures, and reusable abilities;
2. an **encounter builder** that turns Compendium templates into an independent game session;
3. a **combat engine** that is independent from the interface, deterministic, audited, and undoable;
4. an **enemy CPU** that plays the opposing side when nobody at the table wants to, at three levels
   of ruthlessness or not at all;
5. a **Rules** library for read-only standards, editable drafts, published homebrew revisions and
   generic formulas, values, resources, triggers and action economies;
6. a **game interface** that presents the fight as a turn based battle.

Five destinations hold them together: **Battle**, **Game**, **Compendium**, **Rules** and
**Settings**. The navigation rail on the left collapses to icons, or disappears entirely, when the
table needs the room. **Rules uses a scroll glyph**, while the tome remains exclusive to the
Compendium, so the two destinations stay distinct even when their labels are hidden.

The screenshots use the English interface and Onfall’s bundled adventures. You can switch between
English and Italian during play, including the units of measurement.

## Modular rulesets

The **Rules** destination lists bundled standards as read only and lets a table create an editable
homebrew fork or a blank independent ruleset. Rules can be searched and filtered by origin, kind,
intent, automation level and enabled state. Its five task areas separate overview, catalog, guided
building, testing, and technical management. Publishing freezes a revision and validates formulas,
identifiers and reference links. Every new game embeds that exact revision; an existing game can
switch revision with pause, conservative state migration, audit and Undo.

Independent rulesets do not inherit undeclared SRD classes, stats, skills, equipment, damage types
or conditions. Their generic runtime supports typed values, formulas, tables, resources, arbitrary
events and triggers, named turn budgets, linked effects and scoped state for session, actor, object,
scene or campaign. Rulesets can also declare state lifetime/ownership/sync, multi-target actions,
health models, movement topology and units, scene procedures, and persisted data-generated sheet
sections. Classes and progression are executable catalog data rather than labels: an added class is
available to compatible character creation and contributes its linked progression, grants,
resources and modifiers. The primary guided sheet remains deliberately D&D-shaped, while classless
or radically different games use the generated sections and the general non-combat `GameSession`.
Portable published homebrew revisions can be imported or exported from Rules. The
[guided editor](sample/rules-homebrew-editor.png) supports natural-language calculations,
advanced visual blocks and direct editing of the underlying rule data.

Desktop and Android use the same rules repository, compiler, session binding, sheet projector and
view model. Desktop uses at most a catalog/creation panel beside the active workspace. Compact and
Android layouts move from list to detail as separate pages, keep editor actions outside scrolling,
and preserve 48 dp touch targets for dense controls. A ruleset created or imported on either
platform therefore has the same identifiers, validation, runtime semantics and persisted format.

## Starting a session

A session begins from one of four places: a **bundled encounter**, the **templates** already in the
Compendium, **from scratch**, which opens the Compendium to write the cast first, or a **saved
session**. The three bundled encounters are written to be played as they are and to show the engine
at different points of a campaign: *The Ruins of Deepvale* (level 1), *The Iron Ford* (level 4),
*The Broken Crown* (level 20). Their names follow the interface language, like everything else the
SRD pack carries.

The builder also asks for the exact published **ruleset revision** to snapshot into the new game,
then walks through participants, grid, start mode and opposition. In the participants step each
template gets a **faction** and a **quantity**, so the same stat block can enter the fight four times
without being duplicated in the archive. The grid step sets columns, rows and the distance one
square represents. Distances follow the selected language: metres in Italian, using the rules
conversion (5 feet = 1.5 m), and feet in English. The mode step chooses between **Fight mode**, which
lays allies and enemies out facing each other and ready to roll, and **Roleplay & Fight &
Exploration**, which opens the same grid empty and leaves placement to the table. The last step picks
the opposition: **Sandbox**, where the table moves the enemies exactly as it moves the allies, or one
of the three CPU levels described below.

A combatant is **copied** into the session, so ordinary changes to HP, conditions, turns, and
position never alter its Compendium template. Explicit stat corrections and spent resources, such as
Action Surge, Wild Shape, spell and Pact slots and healing uses, are instead synchronized with the
authoritative sheet, including when Undo restores them. The log says so plainly when a write does not
go through. Several sessions stay open at once in independent tabs, each with its own map, turn
order, dice state, event log and undo history.

<table>
<tr>
<td align="center">
<img src="sample/session-start.png" width="720" alt="The Ruins of Deepvale, The Iron Ford and The Broken Crown on the Game screen"/><br/>
<sub>Start a bundled encounter, use Compendium templates, create a party from scratch or reopen a saved
game.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/desktop-session-ruleset.png" width="720" alt="SRD 5.2.1 selected alongside the blank ruleset in the desktop setup wizard"/><br/>
<sub>Choose a published ruleset revision before adding participants.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/session-grid.png" width="720" alt="A 20 by 15 grid with 5 feet per square and a preview of the map scale"/><br/>
<sub>Set the grid dimensions and the distance each square represents.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/session-mode.png" width="720" alt="Two starting modes with Fight selected and exploration available"/><br/>
<sub>Start with combat or leave the grid open for roleplay and exploration.</sub>
</td>
</tr>
</table>

## The battle

On the desktop the battle screen keeps three areas visible together: the **party** on the left, the
**battle scene** in the center, the **enemies** on the right. The turn order runs across the top. It
can show the order alone, include every initiative roll, or stay hidden to give the map more room. The
event log stays below the enemies. The side columns **resize by dragging their edge**, and when
they get narrow each combatant's information folds into a vertical list instead of being truncated.

The active combatant's abilities are listed under the map. Automated single-target abilities enter
aiming mode and resolve when a target is picked. Area abilities are centred on a map square, detect
every creature they cover and resolve saving throws, with half damage when the ability calls for it.
In Edit mode the table can mark those saves manually before applying the result. Passive abilities
remain available as rules text, while abilities that require a table decision are explicitly marked
for manual resolution.

Each turn tracks movement, Action, Bonus Action and Reaction separately. The command bar shows what
is still available, supports shared initiative turns, lets the table choose which tied combatant is
acting, and provides explicit controls to skip or end a turn. Action Surge grants its extra Action
through the same resource system, while Wild Shape replaces the Druid's combat projection with the
chosen Beast form without losing the authoritative character sheet.

The engine covers attacks and area effects with digital d20
rolls, advantage and disadvantage, damage types, saving throws, conditions, concentration, death
saves, healing, temporary hit points and exhaustion. It also refuses what the rules refuse; an
out-of-range shot is reported as a warning, not silently resolved.

**Healing abilities are resolved by the app**, not called by hand: the engine checks the target is
on the healer's side, that a self-only or ally-only spell is used as written, and that a dead target
is not brought back by ordinary healing. **Spell slots and Pact slots** are carried into the fight
from the sheet, shown on the card of whoever holds them, and spent as part of the same undoable
command as the spell. The engine can also cast a healing spell from a higher slot and scale its dice
to the level chosen, up to ninth; today that is the enemy CPU's move, described below, while from
the table the spell is played at its own level.

Initiative ties can be played **together or separately**, and the choice is made before the fight
starts: with ties joined, everyone on the same initiative acts in one shared turn and the screen
lets you pick which of them is holding the ability bar. Once combat is active the setting is locked.

The tactical map is a grid. You **zoom with the mouse wheel**, drag the tokens to move them, and
change the scale and the size on screen. Map options set columns and rows, grid visibility and
opacity, the background image taken from the archive, and an automatic arrangement of every token.
The background is not stuck where it lands: **map editing** drags it over the grid and stretches it
from the corners, keeping the proportions, or from the edges freely, and one button fits and centres
it again. Hovering the **movement left** control lights the squares the combatant on turn can still
reach and dims the rest of the map; a click keeps that halo on while the token is dragged.

### Board tools, scene tokens and loot

The map also owns a persistent **Board layer**, independent from combat rules and their Undo
history. Its toolbox holds thirteen tools: **Table**, which hands the pointer back to normal play,
**Edit Board**, which picks a drawing up to move, resize, rotate, retype or delete it, and then hand,
measurement, freehand ink, area templates, labels, pings, fog, floor tiles, walls, scene tokens and
an eraser. Area templates have two modes: the rules shapes (cone, cube, cylinder, emanation, line,
sphere), drawn for illustration only, and a set of **stamps**: flame, light, danger, door, treasure.
A measurement stays live while it is being taken and can be **pinned** to the board to survive the
next one. On the desktop the toolbox can be pinned open beside the map instead of reopened each time.

The **Layers** panel shows and hides background, floor, grid, scene tokens, annotations, stamps,
walls and fog one by one; combatants are a protected layer and cannot be hidden. In its painted mode
fog is laid down directly from the GM view with three brush sizes (1×1, 3×3 and 5×5), or covered and
revealed all at once; player preview is only needed to check the final view. The Board can be
**locked** against accidental changes, or shown through that preview. Both leave only Table, hand,
measurement and ping in reach. Its own Undo and Redo never rewind attacks, turns, or other engine
commands.
Board contents travel with the session and its recovery draft.

The **Walls layer** paints blocked grid cells with add and erase brushes, in those same three sizes.
A combatant cannot be placed on a wall; movement follows the shortest legal route around it and
spends that real distance, while a closed barrier makes the destination unreachable. Walls also
block attacks and area line of effect. Hiding their layer changes only presentation; the rule remains
active until the wall is erased.

The **Floor layer** paints visible map blocks with the same brush workflow. Floor is deliberately
for presentation only: every map cell is walkable by default, whether or not it has a floor tile.
Painting floor over a wall clears that wall, while only cells currently marked as Walls block
movement and line of effect. Floor can also fill the whole map or be removed at once; filling the
map preserves every existing Wall.

The Fog tool carries two modes. **Painted** is the one described above. **Dynamic sight** computes
what can actually be seen instead. Sight leaves whoever is looking and is stopped by Walls, using
the same conservative line the engine already walks for attacks and area line of effect. Closed
diagonal corners are included, so the map never reveals a target the rules would refuse to hit.
Sight reaches as far as the vision radius. That radius is a map-wide value in feet, in metres in Italian, and single
combatants can be given their own, zero meaning blind. Like range, it is measured in Chebyshev
squares: a diagonal costs one.

Dynamic sight is not only on or off. Both the GM view and the player output can be switched between
three visibility presentations:

| Presentation | What it shows |
|---|---|
| **All** | The whole map is readable and no dynamic veil is drawn. |
| **Memory + black** | Current sight is clear, explored memory stays dim, and never-seen cells are solid black. |
| **Memory + half-light** | Current sight is clear, explored memory stays dim, and never-seen cells remain visible but darker than the explored area. |

Creatures outside current sight are never left as silhouettes; switch to All when the GM needs to
administer hidden pieces. Explored memory is saved with the session, while the painted mask is left
untouched in the file, so switching back to Painted restores the fog exactly as it was. **Forget
explored** wipes the memory and deliberately sits outside Board Undo because no undo step could
honour it. The mode itself and every radius are ordinary undoable steps.

The GM view and the player output do not have to look through the same eyes. The GM eye switch on the
Fog bar offers **Turn**, which looks through whoever holds the turn, monsters included, and **Party**,
which answers "what can the characters see right now?". The player output always uses the standing
party. The rendering selectors beside it are independent, so changing the GM's veil never changes the
player output and vice versa. None of these choices stops the party from writing explored memory.

The player preview always looks through the standing party, all of them at once: a combatant or scene
token the party cannot see is not dimmed but left undrawn. One visible square of
it is enough to show it, so a Huge creature leaning out of a corner does not appear from nowhere,
and the same goes for the movement, range and area-resolution overlays centred on it. Characters who
are down keep their turn and their death saves but stop being eyes, and only the party ever writes to
the explored memory: a monster crossing a corridor does not hand it to the players. Hiding the Fog
layer turns sight off along with the veil; nothing is computed and nothing is hidden.

**Scene tokens** are narrative map objects rather than combatants: they have no HP, initiative, turn,
or rules. A token can use an imported image (including PNG) or Onfall's fallback medallion, and has
its own name, colour, footprint, label and player visibility. Stable categories distinguish
characters, allies, NPCs, monsters, objects, traps, hazards, terrain, loot, vehicles, markers, and
anything else. They remain on a separate layer and can be selected, moved, resized, rotated, edited,
or removed without changing the encounter roster.

After an image is imported, Onfall opens a **non-destructive token framing editor**. Dragging moves
the artwork behind the circular frame; the slider, or a pinch gesture on touch screens, zooms from
the cover fit up to 4×, while Reset restores the centred full-frame crop. The chosen focus and zoom
are saved with the local portrait library and reused everywhere that token is drawn, without
altering or duplicating the original image. The same editor is available for character and creature
portraits in the Compendium, so their tactical combatant tokens keep the selected composition too.
Replacing or removing an image also clears its old framing, and libraries written before this
feature continue to open with their portraits centred.

The bundled SRD content pack supplies structured rules data, but no creature or item artwork. The
examples below therefore use the SRD Wolf, Longbow, and Ranger equipment with Onfall's fallback
medallions; no external illustration was added.

Any scene token can be marked **Collectible**, independently from its visual category. The GM assigns
an inventory category (potions, weapons, armor, scrolls, or miscellaneous), quantity, a description
that follows the item into the character sheet, and separate private GM notes. Collecting it from the
token editor targets a real party character: Onfall persists the item before removing the map token,
and a retry cannot duplicate the same source token. Consumed loot is deliberately excluded from Board
Undo, so it cannot be collected twice.

The command bar's **Items** panel and the character sheet read the same structured, persistent
inventory, with category filters and an item detail pane. All controls, validation messages, errors,
and accessibility labels in this workflow switch between Italian and English at runtime; names and
descriptions written by the user are kept as entered.

<table>
<tr>
<td align="center">
<img src="sample/battle-board-tools.png" width="720" alt="Wall placement controls above the dungeon map and the board toolbox on the left"/><br/>
<sub>Walls block movement, attacks and line of sight. The toolbox also includes fog, layers, brushes and
scene tokens.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/battle-dynamic-sight.png" width="720" alt="Aelis and her party in a lit section of the dungeon surrounded by fog"/><br/>
<sub>Aelis can see the room around her. Explored passages stay dim and unexplored areas stay black. The
GM can follow the active character or the whole party.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/battle-dynamic-sight-layers.png" width="720" alt="Layer controls beside the same dungeon in half-light"/><br/>
<sub>Control the grid, tokens, annotations, walls and fog from Layers. Half-light keeps unexplored rooms
faintly visible to the GM.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/scene-token-editor.png" width="720" alt="Wolf named in the token editor with Monster selected and a W medallion"/><br/>
<sub>This Wolf is a Monster token. Onfall shows a medallion until you upload and frame a portrait.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/scene-token-loot.png" width="720" alt="Collectible Longbow token with Weapons selected, quantity one and damage details"/><br/>
<sub>A collectible Longbow with its range, damage and weapon properties from the SRD.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/character-inventory.png" width="720" alt="Aelis Redcrow’s inventory with the Longbow selected and its effects on the right"/><br/>
<sub>Aelis’s inventory shows a sample of the Ranger’s starting equipment. Select an item to read its
properties.</sub>
</td>
</tr>
</table>

**Table tools** cover the same state changes when they have to be entered by hand: an ability check
with its modifier, damage of a chosen type, healing, temporary hit points, conditions, exhaustion
and death saves, on any combatant and not only the one holding the turn.

With **Edit mode** on, the table composes the scene freely: it corrects name, AC, HP, and initiative
directly on the cards, reorders the turns and picks the current one, adds combatants to either side,
drags characters from the side bars onto the map, and moves tokens ignoring the movement limits.
Outside Edit mode those shortcuts disappear, so a session is not altered by mistake.

Every action lands in an **append-only event log**, and successful engine commands can be undone
without advancing the random number generator, so the rolls that follow an undo are the rolls that
would have followed anyway.

<table>
<tr>
<td align="center">
<img src="sample/battle-screen.png" width="720" alt="Allies and enemies face each other on a torchlit bridge in The Ruins of Deepvale"/><br/>
<sub>Turn order runs above the map, with combatant cards on the sides and the event log beside the
commands.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/battle-edit-mode.png" width="720" alt="Editable combatant cards next to the battle map"/><br/>
<sub>In edit mode, move tokens freely and correct names, AC, HP or initiative on the cards.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/battle-table-tools.png" width="720" alt="Table tools dialog with combatant selection, ability checks and hit point controls"/><br/>
<sub>Resolve checks, damage, healing, temporary HP, conditions and death saves by hand.</sub>
</td>
</tr>
</table>

Named sessions are saved with the whole combat state, map and token placements, event log and dice
state, so a reopened session keeps rolling from where it stopped and its subsequent digital rolls
stay reproducible. They are autosaved after changes, and unsaved work is guarded on close. Beside
those chosen saves the application keeps an atomic **draft of the whole workspace**, deleted after a
clean exit: if the process is interrupted, the next run offers back every open tab, including the
sessions that never had a name.

## The enemy CPU

The opposing side can be left to the table or handed to a **deterministic CPU** that commands it and
nothing else: it never plans for a member of the party, and it never touches a turn that is not its
own. It reads the combat state to decide and then acts through the same public commands the table
uses, so its moves land in the same event log, cost the same turn budget, and can be undone from the
same history.

Difficulty changes only the **quality of the choices**. Rolls, armour class, hit points and the turn
budget are the engine's and are identical at all three levels. Nothing is inflated to make the CPU
harder.

| Level | How it plays |
|---|---|
| **Sandbox** | No CPU at all. You move the opposition and make it act, exactly as you do the allies: useful for refereeing by hand, trying a scene out, or setting an encounter up. |
| **Easy** | Keeps it simple: the nearest target, the first useful ability, healing only in an emergency and with the smallest slot that will do. No focus fire, no flanking. |
| **Medium** | The normal level. It coordinates attacks and healing, looks for good positions, plays as a team, and upcasts a heal just enough to pull an ally out of danger. |
| **Sorry for you!** | Focuses fire on vulnerable targets, flanks, avoids friendly fire and spends higher slots to get its whole side safe at once. |

The turn is played back **one command at a time**, so the table sees each move and each attack
before the next, the selection following whichever enemy is acting; the pace is set in Settings,
from a long pause between commands down to *Instant*, which resolves it all at once. Each command
lands in the event log as it happens, and when the turn is over the strip above the map states the
outcome: the level played, the priority target the group had picked, and how many attacks, heals and
moves it took.

The whole CPU turn can be **undone as one batch**, after which automation stays paused until *Resume
CPU* is pressed, so the table can take the enemy side back at any point. If the state changes
between one command and the next, for example because someone edits a card, applies damage by hand or
resolves something at the table, the CPU stops rather than acting on a board it did not plan for and
says so. A
safety limit of sixteen decisions per combatant guarantees it always hands the turn back.

<table>
<tr>
<td align="center">
<img src="sample/session-difficulty.png" width="720" alt="Medium selected between the easier and harder CPU options, with Sandbox above"/><br/>
<sub>Choose Sandbox for manual play or one of three CPU difficulties. The rules stay the same.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/battle-cpu-turn.png" width="720" alt="Three enemies have moved into melee range on the bridge and Tarvos is up next"/><br/>
<sub>After the CPU turn, the summary above the map names the target and the event log records each
action.</sub>
</td>
</tr>
</table>

## The Compendium

The Compendium is the archive everything else draws from: **character sheets**, **creature stat
blocks**, the shared **ability catalog**, and the local libraries of portraits and map backgrounds.

A character sheet can be filled in by hand or driven by the **guided SRD creation**, which proposes
class, complete background, ability increases, skill and tool proficiencies, starting-equipment
package, cantrips, prepared spells, Wild Shape forms and class resources in exactly the quantities
the SRD prescribes, and validates each choice as it is made.
Existing manual sheets are left untouched until the guided mode is activated on them. From there a
character advances from level 1 to 20 at the official XP thresholds; class resources, proficiencies,
feats, cantrips, prepared spells, spellbooks, always-prepared spells and derived Extra Attacks stay
attached to the sheet and are available to the Compendium and the combat screens. **Spell slots**,
with the Warlock's Pact slots counted separately, are derived per level and tracked on the sheet, so
the fight starts from the pool the character actually has left. Short and long rests restore the
resource pools from the sheet itself, and a long rest is also where a Druid swaps one known Wild
Shape form for another.

The armour class is not a single number typed in. The sheet chooses a **base method**, such as manual
final AC, unarmoured defence, a class feature such as Draconic Resilience or worn armour, and lists
the modifiers on top of it, so the total can be read back as the sum that produced it.

The full character editor also covers ability scores, saving throws, skills, speed,
proficiencies, weapons, traits, feats, spellcasting, equipment, inventory and notes. Entries drawn
from the shared ability archive remain linked to their rule data instead of being copied as loose
text.

Creatures use the 2025 stat block model, wider than the projection the engine needs for combat, with
a live preview of the finished block at the top of the editor.

<table>
<tr>
<td align="center">
<img src="sample/sheet-progression.png" width="720" alt="Ysolde Dragonflame’s level 4 Sorcerer sheet with class resources"/><br/>
<sub>Track class progression, experience, hit points and class resources on one sheet.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/sheet-guided-creation.png" width="720" alt="Barbarian setup with backgrounds, skill proficiencies and starting equipment in the creation wizard"/><br/>
<sub>Guided character creation walks through the class, background, skills and starting equipment.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/creature-stat-block.png" width="720" alt="Live stat block for Vrasca, Lady of the Ford above her editable creature sheet"/><br/>
<sub>The Compendium previews the creature’s stat block as you edit it.</sub>
</td>
</tr>
</table>

### Ability archive

Every rule the application can attach to a sheet lives in one archive, filtered by **category**:
common action, class feature, subclass feature, origin feat, general feat, fighting style, epic boon,
cantrip, spell, metamagic, eldritch invocation, class option and custom, as well as by **class**. Each entry
declares how it behaves at the table: cost, whether it is active or passive, and, for spells, level,
school, casting time, components, duration and concentration. An entry that **restores hit points**
declares the amount, who may receive it (self only, ally only, or either), and how many dice it
gains per slot level above its own; healing is always active and automated, because the app resolves
it, so it cannot be marked passive. When an ability is picked from a sheet instead, the same catalog
is searched by name, rule text or prerequisite.

Entries coming from the SRD pack are **read only** and marked as such; the table decides only whether
to play them as active or passive. Anything else can be written from scratch, or produced with
*duplicate as custom* from an SRD entry and edited freely from there.

<table>
<tr>
<td align="center">
<img src="sample/ability-archive.png" width="720" alt="Aid selected in the spell archive with its rules and casting details"/><br/>
<sub>Filter abilities by category or class and read the selected spell on the right.</sub>
</td>
</tr>
</table>

### Local libraries

Portraits and map backgrounds are uploaded once and reused in every session. Every creature also has
an immediate **vector portrait drawn from code**, so the creature set itself carries no external
image-licensing dependency.

The map archive is the one exception: it ships with four battle maps, installed on first run so the
table is usable straight away. They are third-party artwork and their redistribution licence is
**not yet cleared**. The archive lists Anubis Tomb, Abandoned Well and Cathedral of Avacyn
Basement by DnDavid, along with VolcanoTempleHD. The map files are not included here. Everything
else in the local libraries is only ever what the player chose. Maps also have a folder of their
own, shown in the archive, so an existing collection can be dropped in instead of uploaded one by
one.

On the desktop the pointer is part of the theme: five cursor pairs, each with a pointing pose and a
map-grabbing pose, in three sizes, chosen in Settings, applied to the window as soon as they are
picked and remembered across runs.

<table>
<tr>
<td align="center">
<img src="sample/map-archive.png" width="720" alt="Four map thumbnails including Anubis Tomb and Abandoned Well"/><br/>
<sub>Upload a map once and reuse it across games.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/cursors.png" width="720" alt="Cold, Warm, Leather and Runic cursor previews in pointing and grabbing poses"/><br/>
<sub>Each of the five desktop cursor pairs has a pose for pointing and another for grabbing the map.</sub>
</td>
</tr>
</table>

## SRD content pack

The Italian and English SRD 5.2.1 pack is a separate module, so the engine and the licensed content
never mix. It carries 12 classes with their SRD subclasses, 408 class and subclass feature records
(including 10 metamagics and 28 eldritch invocations), 4 complete backgrounds, 33
starting-equipment packages, 17 feats, 339 spells, 38 weapons and 64 complete Beast stat blocks
eligible for Wild Shape. The pack is licensed under [CC BY 4.0](#srd-attribution).

The two editions are two sets of texts over **one set of identifiers**: the English pack adopts the
Italian ids rather than minting its own, and a generated crosswalk maps the names between them.
Those ids are what a saved sheet stores, so switching language renames what a character shows
without orphaning a single feature, spell or feat it had already chosen.

## Settings

The fifth destination holds the preferences that outlive a single fight. They apply to every game,
including the ones already open, and they are written to disk as soon as they change.

**Language** switches the whole interface between Italian and English at once, with no restart, and
carries the units with it: metres in Italian, feet in English. Game terms follow the System
Reference Document in the language being read. The choice is only recorded once it is actually made.
Until then the application follows the system, so carrying your data to a machine configured in
another language gives you that machine's language, not the previous one's.

**CPU pace** sets how the enemy turn is played back: *Slow*, *Normal*, *Fast*, or *Instant*, which
drops the pauses entirely and resolves the whole enemy turn in one go.

**Dice** controls both game-roll behaviour and presentation. With game rolls set to **Visible**, an
action that needs dice opens a **Linked** roll: player rolls wait for **Roll**, then the exact result
is committed to that pending attack, save, damage, healing, check, death save, or initiative step.
With game rolls **Hidden**, the engine resolves those rolls immediately and records them in the
event log. **Unlinked** remains the free tabletop roller; its results never alter the game state.

Roll presentation is independent from that choice. **Visually standard dice roll** preserves the
current compact tray. **Foreground dice roll** keeps the app visible behind a smaller central panel
and animates a real projected polyhedron for each d4, d6, d8, d10, d12 and d20, with restrained
lighting, perspective and shadow. Every number has a stable local orientation and is projected onto
its own face, so lateral values inherit that face's tilt and foreshortening instead of facing the
camera like flat labels. The throw combines a rising arc,
horizontal drift, squash, bounce and multi-axis rotation; it then aligns the face belonging to the
engine result toward the camera. A d100 uses one near-spherical polyhedron with 100 individually
numbered faces, and settles with the exact result facing the camera just like every other die. Its
animation is 10% slower than the standard one. A pending Linked roll first waits in a ready pose and
starts when the player clicks the die; once revealed, the result fades by itself after a few seconds
or immediately when the player clicks. Advantage and disadvantage animate both candidate dice; once
they settle, the higher or lower result respectively rises into focus while the discarded die fades.
Larger pools show the first dice and summarize the remainder.
Both presentations support Linked and Unlinked rolls, all three skins, and the reduced-effects
preference; reduced effects keeps the foreground reveal but removes rapid rotation, bounce and light
movement.

**Turn order** decides what the strip above the map shows: hidden, so the map gains the room; the
order alone, without the numbers; or the order with each combatant's initiative roll beside it.

**Backdrop** is a trade between looks and frames: embers and glow drifting slowly behind the
screens, or bare still stone, which is a few frames less to draw.

The last group is about data. **Panel layout**, including widths, collapsed panels, map zoom and plate
positions, can be reset in one move. The **data folder** the application writes to is shown so it can
be found, backed up, or copied to another machine, and the **version** is written out beside it, the
same one the window title carries, so a bug report can say which Onfall it came from. On the desktop
a second section holds the cursors; on Android, where the pointer is not the application's to set,
that section is simply not there.

<table>
<tr>
<td align="center">
<img src="sample/dice-polyhedra.png" width="720" alt="Seven polyhedral dice from d4 to d100 and two d20 rolls keeping 18 or 7"/><br/>
<sub>The highlighted die shows which roll counts for advantage or disadvantage.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/settings.png" width="720" alt="English, Normal CPU pace, visible initiative and an animated backdrop in Settings"/><br/>
<sub>Choose the language, CPU pace, turn order details and backdrop.</sub>
</td>
</tr>
</table>

## Android and compact layouts

The same screens run on Android from the same code. The battle keeps the map visible while Party
slides in from the left and Enemies from the right; the event log opens from a small control above
the vertically resizable command area. The session heading and the app navigation can both be
folded away to give the map more room. The desktop shell falls back to the same compact layout when
its window is narrowed below the width three panels need.

The phone previews below show the shared Compose interface at 1080 × 2400 pixels.

<table>
<tr>
<td align="center">
<img src="sample/android-phone/home.png" width="320" alt="Three illustrated adventures stacked above the other ways to start a game"/><br/>
<sub>Choose a bundled adventure on a phone.</sub>
</td>
<td align="center">
<img src="sample/android-phone/session-setup.png" width="320" alt="Party selection for The Ruins of Deepvale with ally and opponent controls"/><br/>
<sub>Choose the party and the opposition.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/android-phone/battle.png" width="320" alt="Ilvo Shortstep’s turn with the map between turn order and combat actions"/><br/>
<sub>The compact battle layout keeps the tactical map in view.</sub>
</td>
<td align="center">
<img src="sample/android-phone/compendium.png" width="320" alt="Character list with class icons and controls to create characters, NPCs and creatures"/><br/>
<sub>Browse the Compendium or create a new sheet.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/rules-library.png" width="320" alt="Fireball and Delayed Blast Fireball in the compact rules search results"/><br/>
<sub>Search rules and filter the results by type.</sub>
</td>
<td align="center">
<img src="sample/rules-homebrew-editor.png" width="320" alt="A saved SRD 5.2.1 homebrew draft with rule creation options in the compact builder"/><br/>
<sub>Start with a copy of the SRD and choose what the new rule should do.</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="sample/session-ruleset.png" width="320" alt="SRD 5.2.1 selected in the compact game setup wizard"/><br/>
<sub>Choose the rules revision for a new game.</sub>
</td>
<td align="center">
<img src="sample/android-phone/settings.png" width="320" alt="Phone settings for the interface language, CPU pace, turn order and backdrop"/><br/>
<sub>Adjust application preferences on a phone.</sub>
</td>
</tr>
</table>

## Architecture

| Module | Language | Role |
|---|---|---|
| `engine/rules-model` | Java 17 | versioned rule entities, compiler, formulas, links and generic scoped runtime |
| `engine/rules-persistence` | Java 17 | standards, copy-on-write drafts, immutable revisions and portable ruleset packages |
| `engine/domain-model` | Java 17 | actors, abilities, conditions, state, campaigns and rules-driven board geometry |
| `engine/core-engine` | Java 17 | seeded dice, combat and general GameSession state machines, append-only audit, Undo and CPU support profiles |
| `engine/board-model` | Java 17 | board layer: ink, templates, stamps, labels, scene tokens, fog, floor, wall and explored masks, vision settings and the sight field |
| `engine/persistence-json` | Java 17 | atomic saves, backups, import and export |
| `engine/character-rules` | Kotlin | versioned class choices, XP progression and class resources |
| `engine/sheet-model` | Kotlin | D&D character/monster sheets plus persisted rules-generated sections and fields |
| `content/srd-5.2.1-it` | Kotlin/JSON | Italian and English SRD classes, backgrounds, equipment, beasts, feats, actions and spells (CC BY 4.0) |
| `shared-ui` | Kotlin + Compose MP | theme, components, screens, presentation state |
| `desktop-app` | Kotlin | JVM window, dense shell |
| `android-app` | Kotlin | Activity, touch shell |

The engine is Java and stays usable from both platforms because Android and desktop both run on JVM
bytecode. The shared UI lives in `jvmSharedMain` rather than `commonMain`, which lets it use the
engine's Java classes directly.

`core-engine` knows nothing about localized texts, concrete classes, or monsters: it consumes a
compiled rules snapshot, while editorial content stays in separate packages.

Every engine module, the content pack and the presentation state carry their own unit tests, under
`engine/*/src/test`, `content/srd-5.2.1-it/src/test` and `shared-ui/src/desktopTest`.

The interface uses Source Serif 4 for adventure, character and ability names, Source Sans 3 for
rules, forms and combat values, and Cinzel for short section headings. All three work offline.

The local disk is the source of truth: sheets, ability catalog, sessions, images and preferences are
written under `~/.onfall`, atomically and with backups.

## Version

The product version is written once, in `gradle.properties`:

```properties
onfall.version=0.4.0
```

Gradle carries it from there into every place a version can appear: the desktop packages, the
Android `versionName` and its `versionCode` (`0.4.0` becomes `400`, so it keeps growing on its own),
and a generated Kotlin constant that the window title and the Settings screen read. Nothing else
needs editing, and a release can override the number without touching the file:

```bash
./gradlew :desktop-app:packageDmg -Ponfall.version=0.5.0
```

The form is checked as soon as the build is configured: three numbers separated by dots, no
leading zeroes, with major between 0 and 255 and minor/patch between 0 and 99. Those bounds
fit every package format and make the Android code unambiguous. Gradle also rejects `0.0.0` and
versions whose code would exceed Google Play's limit.

On macOS, `jpackage` refuses its command-line application version when the first number is zero,
although `CFBundleShortVersionString` supports the product's three-part version. The build therefore
feeds `jpackage` a positive, monotonic technical number and records it as Apple's `CFBundleVersion`.
The final DMG name and the `.app` metadata keep the real product version (`0.4.0`) in
`CFBundleShortVersionString` and `OnfallProductVersion`.

These numbers say nothing about file compatibility: saves, catalogs and boards each carry their own
`schemaVersion`, decided by the engine and moved only when a format actually changes.

## Run

These commands require access to the private source repository and a JDK 17 installation.
Android builds also require the Android SDK.

### Desktop

```bash
# standard run
./gradlew :desktop-app:run

# with Compose Hot Reload, useful during development
# (the main class must be passed explicitly from the command line)
./gradlew :desktop-app:hotRun --mainClass=app.d6d.desktop.MainKt

# with a custom data directory
./gradlew :desktop-app:run -Donfall.dataDir=/path/to/dir
```

On first run Gradle downloads the dependencies and compiles the engine and the
shared UI, so the window can take a minute or two to appear. The `run` task
stays attached to the running application: close the window (or press `Ctrl+C`)
to stop it.

Native desktop packages include their own runtime, so the installed application does not require a
separate Java installation. Build the format for the current operating system with the matching
task:

```bash
# macOS
./gradlew :desktop-app:packageDmg

# Windows
./gradlew :desktop-app:packageMsi

# Linux
./gradlew :desktop-app:packageDeb
```

The generated package is written below `desktop-app/build/compose/binaries/main`. Native packages
must be built on their target operating system.

### Android

With a device or emulator connected:

```bash
./gradlew :android-app:installDebug
```

Then launch Onfall from the device's or emulator's app launcher.

To create a debug APK without installing it:

```bash
./gradlew :android-app:assembleDebug
```

### Tests

```bash
# every suite, engine modules and shared UI together
./gradlew check

# engine and content pack only
./gradlew test
```

`shared-ui` is a Kotlin Multiplatform module, so its suite is `:shared-ui:desktopTest` and it is
reached by `check`, not by `test`.

## License

Copyright © 2026 Antonio Dicorato. **All rights reserved.** The application may be downloaded,
compiled, installed, and used to play games for personal, non-commercial purposes. Modification,
redistribution, forks, and reuse in other projects are not permitted. The Italian and English
SRD content pack is licensed separately under [CC BY 4.0](#srd-attribution).

### SRD attribution

This work includes material from the [System Reference Document 5.2.1](https://www.dndbeyond.com/srd)
("SRD 5.2.1") by Wizards of the Coast LLC. The SRD 5.2.1 is licensed under the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/legalcode).

The Italian and English texts were converted into structured data for search, guided character
creation and progression. Changes cover spacing, line breaks, stable identifiers and metadata.
