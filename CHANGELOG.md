# Changelog

## [1.8.1] - 2026-12-23

### Fixed

- **Using a LINK CABLE no longer locks the game on a white screen.** KADABRA,
  MACHOKE, GRAVELER and HAUNTER all evolved and the cable broke as it should,
  and then the screen stayed white with nothing to press. Newer versions of
  the game end the evolution movie on a blank white layer that whoever started
  the movie has to take down, and the cable did not know about it. The cable
  now hands the whole evolution to the game's own routine, which cleans up
  after itself and brings the map's music back too.

  The suite had the evolution screen stubbed out, which is how this got
  through. It now also runs the cable from the bag to the bag on the game's
  real screens.

## [1.8.0] - 2026-09-14

### Added

- **A rung for the RUINS OF ALPH, and a row that can carry its own.** MEW's
  AREA line read "behind nothing" beside a reason saying you get there by
  solving something. The room is not somewhere a player walks to — the
  chamber puzzle's own `setmapscene RUINS_OF_ALPH_INNER_CHAMBER` is what
  opens the floor — so the gate table, which answers for getting *to* a
  place, could not answer for getting *in*.

  Two things fixed it, and neither is new: **a SOLVED PUZZLE** joins the
  Johto ladder, which already had room for something that is not an HM or a
  badge (Kanto's ladder carries "the SILPH SCOPE", "the FLUTE", "the BICYCLE"
  and "the SAFARI ZONE"); and a row can now override its map's rung, which is
  Gen 151's own rule — Kanto's MEW overrides the MANSION's with `4 JOURNALS`
  for exactly this reason. Johto's MEW is the same shape, so it gets the same
  answer rather than a new one.

  Every row's rung, its own or its map's, is now checked against the ladder:
  a hint that prints a requirement nobody can look up is worse than a hint
  that prints none.

## [1.7.0] - 2026-09-11

### Added

- **SPOILERS.md has a Johto half.** The document covered Red, Blue and Yellow
  and stopped, so the whole ALL 251 placement table -- thirty-five rows, both
  sets -- was missing from the one file that exists to answer "where did you
  put it?". It is generated now by `tools/dump_placements2.lua` out of
  `gen2/placements.lua`, through the same table the spawns come from, and
  `tools/regen.sh` builds both halves in the one command it always did.

  Two things read differently there and the document says why. A Johto
  placement SUBSTITUTES rather than appends, because Gold's grass roll is a
  fixed seven-entry ladder and an eighth slot can never be drawn. And the
  levels column is a BAND -- the low, middle or high third of the destination
  map's own levels -- because a row takes a third of whatever that map holds
  on the cartridge you are playing, and printing one Lv range would be
  picking a cartridge without saying which.

### Fixed

- **Two Johto maps claimed to be open ground while their own rows said
  otherwise.** ICE PATH B3F, three floors below the one that needs STRENGTH,
  and SILVER CAVE OUTSIDE, whose MOLTRES row already reads "behind sixteen
  badges" -- both carried no gate at all. Every row's requirement is now a
  rung the ladder actually has, checked for the whole table rather than for
  the maps somebody remembered.

- **Route 32's grass was behind SURF.** The gate table was flat -- one gate
  per map -- and Route 32's entry was the river, marked as such in a comment
  no reader of the table was in a position to act on. The two version
  exclusives that land in its GRASS were behind SURF, on a route a player
  walks down on the way to UNION CAVE. A key can name the method now
  (`ROUTE_32:water`), every reader goes through `P.gateFor`, and the spawn,
  the hint text and the spoiler table cannot answer it differently.

## [1.6.2] - 2026-09-07

### Fixed

- **Installed on its own on Gold, Silver or Crystal, this mod crashed.** The
  MOD MANAGER page showed:

  ```
  FAILED: mods/gen151/build.lua:36:
  attempt to index local 'record' (a number value)
  ```

  `build.lua` is ALL 151's — a placement table researched against *Kanto*
  maps, Red and Blue's version exclusives, and a 151-entry dex. On Gold it
  read Johto's encounter registry with Kanto's shape and took the game down.

  The manifest says `games: [gen1, gen2]`, and that is true of the
  *repository* — the Gen 2 half has been in `gen2/` since 1.6.0. But `entry`
  is a single file, so a standalone install ran the Gen 1 half on both
  cartridges. Inside the Gen1Wild bundle it never showed, because
  `features.lua` carries `gen1_only = true` on ALL 151 and lists ALL 251 and
  the GS BALL as their own rows — the bundle was making a choice the entry did
  not.

  The entry dispatches now. On a Gen 2 cartridge it installs **ALL 251 and the
  GS BALL** — the two features 1.6.0's changelog announced and which a
  standalone install has never actually had — and returns before a single
  Kanto table is read.

All notable changes to Gen151 are recorded here, in
[keep a changelog](https://keepachangelog.com/en/1.1.0/) order.

## [1.6.1] - 2026-09-07

### Fixed

- **The `gen2/` file names are written out in full** rather than assembled from
  a prefix at runtime. The bundle's `tools/check.py` reads these names
  *statically*, to prove every file a feature loads is actually shipped — and a
  runtime prefix is invisible to it, so it resolved three of the five against
  Kanto's copies at the repository root and called the other two missing. A
  literal path is honest to the reader and to the checker at once, and the
  reason it matters is unchanged: `build.lua`, `placements.lua` and `roll.lua`
  exist on both sides with the same names and different contents.

## [1.6.0] - 2026-09-07

### Added

- **`ALL 251`** — every one of the 251 obtainable in one save, on one
  cartridge, without trading, while every vanilla encounter keeps its exact
  vanilla behaviour. A separate row rather than ALL 151's Gen 2 arm, because it
  is separate research: a different placement table, against different gaps, on
  different maps. None of ALL 151's three inputs survives the move — Gold's dex
  is 251, its maps are Johto, and its gaps are closed by different means. The
  two are each gated to their own generation and can never install together.

  It brings the ten Gen 2 trade evolutions (a missing cable rather than a
  missing habitat, so answered in code rather than in the table), and the
  statics: LUGIA, HO-OH and SNORLAX stay until they are caught, RAIKOU and
  ENTEI go back to roaming. Nothing writes an event flag — Gen 2's
  `EVENT_FOUGHT_*` are load-bearing for progression a player would not expect
  to lose.

- **`GS BALL`** — unlocks Crystal's own CELEBI event, which shipped finished
  and unreachable outside Japan. Off is a Crystal that never heard of the
  Mobile Adapter, which is the Crystal everybody played.

  Both sit here rather than in repositories of their own because they answer
  the question ALL 151 answers — *can this save actually hold them all?* — and
  the research behind all three is one body of work.

### Changed

- The Gen 2 files live under `gen2/`, and the folder is load-bearing rather
  than tidiness: `build.lua`, `placements.lua` and `roll.lua` exist on both
  sides with the same names and different contents. `mod:read` is rooted at the
  mod's own folder, so a bare `"build.lua"` from the Gen 2 side would quietly
  load Kanto's — which compiles, and is wrong in a way nothing would report.

- `tools/check.sh` runs the three Gen 2 suites, so the gate covers them.

## [1.5.2] - 2026-08-29

### Changed

- **TEST BENCH is a developer row now, not a player one.** Turning it on grows
  a `BENCH` row in the START menu that forces this mod's spawns, hands over a
  kit and plays the cable sounds on demand. That is the whole point of it and
  no part of playing the game, and a row saying `TEST BENCH` and nothing else,
  sitting in a shipped cart's options between `RARITY %` and `LEGENDARIES`, is
  an invitation to find out what it does.

  It is offered only in developer mode (`POKEPORT_DEV=1`, or `--developer`),
  read from `mod.developer` -- the verdict the loader resolves once and copies
  onto the handle, which is the only way a sandboxed mod can learn it. The
  bench itself is unchanged and works there exactly as before.

  The **read** is gated on the same flag, not just the row, which is the half
  that matters on an upgrade: somebody who turned it on while it was an
  ordinary row would otherwise keep a `BENCH` row in their START menu with
  nothing left in the options to remove it with.

## [1.5.1] - 2026-08-25

### Changed

- **MEW's sealed AREA screen now says something.** It drew a blank map, which
  is indistinguishable from a hint that failed. Gen1Dex 1.4.0 puts its own
  `NO RECORD REMAINS` / `GO ADVENTURING!` line over a species nobody can answer
  for, and this mod's refusal for MEW now reads as exactly that -- the same
  screen ARTICUNO, ZAPDOS, MOLTRES and MEWTWO get, since the four statics live
  in no wild table and never had a hint either.

  That sameness is the point rather than a side effect: a seal that read
  differently from an ordinary blank would tell the player MEW is in there
  somewhere, which is the one thing the seal exists not to say. The suite now
  compares the two screens glyph for glyph.

  Needs Gen1Dex 1.4.0 for the line; against 1.3.0 the seal is silent as before,
  and against no Gen1Dex at all the AREA screen stays the cartridge's own.

## [1.5.0] - 2026-08-25

### Changed

- **The AREA screen moved to Gen1Dex, and Gen151 keeps only the words.**
  Opening AREA on an entry you have never met, the box under the map, the press
  that takes it down and the START that puts it back now live in
  [Gen1Dex](https://github.com/wild1walker/Gen1Dex) 1.3.0 -- the mod that
  registers the POKeDEX and draws the row the press lands on.

  It was here for two releases, and reaching a dex list this mod does not own
  cost exactly what that implies: `PokedexMenu.new` and `TownMap.new` wrapped
  from the outside, and every row stamped with its species so a dex mod that
  replaced the rows wholesale did not strand the lookup -- which is the bug
  that shipped in 1.2.0, because Gen1Dex replaces them wholesale. A content mod
  has no business owning a UI surface it has to reach two screens deep to
  install. Neither engine screen is touched by Gen151 any more, and
  `dexarea.lua` is gone.

  What is left is the half that was always this mod's: the sentence. Gen151
  registers one caption provider with that screen and answers for the species
  it placed, from the same resolved rows the roll layer is using, so a hint
  still cannot drift from its spawn. The map, the level band, the tier and the
  HM a map needs read exactly as they did before.

  **MEW is still sealed**, and now says so out loud: while its gate is shut the
  provider withholds an answer rather than returning nothing, which stops
  Gen1Dex's own reading of the encounter tables from filling the gap. The
  caption turns up the moment the journals are read, and goes away again on a
  save that never read them.

  **AREA HINTS** means the same thing it did -- this mod's words on that screen
  -- and does nothing at all without Gen1Dex installed, which the mod logs once
  on load. Everything else about Gen151 is unchanged: the spawn layer, the
  LINK CABLE, the journals and the legendaries never touched the dex.

  `engine_internals` is still declared, for one call: the LINK CABLE's own
  sound effect reaches `src.core.Sound`, which the mod surface has no facade
  for. The two screen wraps that used to be the reason for it are Gen1Dex's.

### Fixed

- **The roll suite's own RNG was reporting the roll layer as broken.** Its two
  share assertions -- "an added species takes exactly its configured share" and
  the Super Rod peer -- measured 5.79% for a 4.30% tier and failed. The layer
  was right: the same experiment through `math.random` lands on 4.30%.

  The harness generator was a single power-of-two LCG. Successive outputs of
  one lie on a coarse lattice, and both assertions ask a *conditional*
  question -- given that the previous draw was small enough to produce an
  encounter, how is the next one distributed? Small-then-small came out far
  likelier than chance, so the measured substitution rate ran a third above
  the weight that produced it. It is L'Ecuyer's combined MRG now (two
  prime-modulus streams, differenced, every product under 2^53 so it is exact
  on LuaJIT's doubles too), whose mean over twenty seeds is 1.007 times the
  configured share.

  Both assertions now state a 4-sigma binomial band rather than a flat
  percentage, which is what every other statistical check in that file already
  did: at 4.3% of ~16,500 encounters one sigma is 25 hits, so the old flat 10%
  band was 2.6 sigma wide and would have flaked on a seed nobody chose.

- The AREA screen with no Gen1Dex installed is now asserted rather than
  assumed: the cartridge's own screen, no caption strip, no input of its own,
  and this mod's spawns still blinking their nests on it -- which they do off
  the encounter table the engine already reads, with nothing of this mod's
  anywhere near the screen.

## [1.4.0] - 2026-08-25

### Added

- **The four legendaries stay until they are caught.** Vanilla sets
  `EVENT_BEAT_<SPECIES>` on ANY non-blackout end -- win, catch or flee alike
  (`Commands.static_battle`, quoting `home/trainers.asm`) -- and hides the
  object, so knocking one out by accident or panicking and running deletes that
  species from the file forever. That is not a rare encounter, it is a saving
  throw, and the countermeasure players use is to save in front of it and reset
  on a bad outcome.

  Nothing about the encounter changes: same object, same level, still exactly
  one of each, so they are still the sole exception to renewability. What goes
  away is losing one permanently. Catch it and it is gone as always; beat it or
  flee it and it is back when you re-enter its map. It also repairs a save that
  lost one before this mod was installed. **LEGENDARIES = ONE SHOT** restores
  the cartridge's behaviour.

  No hardcoded map list: the flag is `EVENT_BEAT_<SPECIES>` and the object is
  `<MAP>_<SPECIES>`, both derived and both confirmed against the engine's own
  `toggle_objects` table. The restore runs on map entry rather than at
  `battle.ended`, because `static_battle` sets the flag and hides the object
  *after* the battle ends -- reacting any earlier lands between the two and
  destroys the only signal that anything needs restoring.

## [1.3.1] - 2026-08-25

### Fixed

- **Two tiers gave identical odds on quiet maps.** One ceiling shared by every
  tier flattened the top of the ladder: on a 10/256 map the rate solve wants
  10.4% for an UNCOMMON and 6.2% for a RARE, and a single 4.30% cap clamped
  both to 4.30% -- so MAGMAR (uncommon) and HITMONCHAN (rare) came out at 1 in
  23 with the same 412-step hunt. Below about 15/256 the two tiers had stopped
  being distinguishable at all.

  Each tier has its own ceiling now -- 4.30% / 3.28% / 2.24%, the geometric
  mean of the absolute cap and the tier's own flat share. The commonest tier is
  still pinned to vanilla's ninth slot so the absolute bound has not moved,
  every ceiling is still above its tier's flat share so a quiet map can still
  lift it, and the ordering is strict at every one of the 256 possible map
  rates. `placements_test` walks all 256 rather than the handful Kanto uses,
  since the next dataset through it will have rates of its own.

  Found by breaking the rates down into hours and odds rather than by any test,
  which is the argument for doing that regularly.

- `placements_test`'s own `check` re-formatted messages that were already
  formatted, so a failure whose text contained a literal `%` -- which a message
  about percentages always does -- crashed instead of printing the number that
  was wrong. It swallowed the very failure above on first run.

## [1.3.0] - 2026-08-25

The encounter rates were not fair, and the numbers say so.

### Changed

- **The rarity ladder is anchored to the cartridge's own slot widths.** Gen 1's
  rarest wild slot is 3/256 -- 1.17% of a map's encounters, about 85 encounters
  to meet one -- and nothing here is rarer than that any more. VERY_RARE was
  0.4%, three and a half times rarer than anything in Kanto, which worked out
  at ~250 encounters a species and 5,534 median steps for a Bulbasaur in
  Viridian Forest. For a **starter**. The new ladder is 4.30% / 2.50% / 1.17%,
  each anchored to a share vanilla itself charges.
- **A tier is now a promise about the hunt, not about the share.** A fixed
  share costs nearly twice as much on an 8/256 route as on a 15/256 one and
  wore the same word on the tin either way. The share is re-solved from each
  map's own encounter rate, so a tier costs the same walk wherever it lands:
  every very rare is now 603-604 median steps instead of 2,952-5,534.
- **Two ceilings**, because equalising the hunt on a quiet map wanted Lapras to
  be 12% of Route 20, which does not read as "rare" but as "Lapras lives here".
  No placement may be more than 4.30% of a map (vanilla's ninth slot); no map
  may give away more than 25% of its encounters. Where a ceiling bites the hunt
  runs longer than the tier's target, which is the right trade.
- `TROPHY` (0.1%) is removed. Nothing used it and it was thirteen times rarer
  than anything in the game.

Seeing all 23 additions once on Red: **~43,000 steps before, ~9,700 now.**

### Added

- `placements_test` now checks the whole model rather than the numbers: no tier
  is rarer than vanilla's floor, every row's hunt matches its tier's target
  unless a ceiling explains it, and both ceilings hold on all three versions.

## [1.2.0] - 2026-08-25

### Added

- **The AREA map can be navigated once the hint is down.** The d-pad moves the
  cursor between locations with the plain town map's own snap-to-nearest, and
  the top strip names the selected place instead of the species you looked up.
  START still brings the hint back. Vanilla's AREA screen answers A and B and
  nothing else, and returns from its draw before it reaches either the cursor
  or the banner, so dismissing the hint left you on a map you could neither
  read nor move around.

  Whether the d-pad moves anything and whether this draws a cursor are
  separate questions: on a build with no Kanto art the engine falls through to
  a list that already draws its own cursor and banner, so only the movement is
  added there.

### Fixed

- `features_test` picked its example species out of `pairs()` order, so it was
  a different test on every run -- and one assertion compared a species id
  against a header built from its display name, which is how that surfaced.

## [1.1.5] - 2026-08-25

### Fixed

- The blinking prompt was drawn on top of the last word of the hint. It sits
  in the second line's eighteenth column, and that line was budgeted all
  eighteen columns of box interior -- so `VERY RARE  2 SPOTS`, which is
  exactly eighteen, put the arrow through its final S. The six-row dialogue
  box hid this by giving the arrow a blank row of its own under the text; the
  four-row box has no such row. The second line gets seventeen columns now and
  the arrow gets the eighteenth, and the spot count is spaced with one space
  rather than two so it still fits.
- `features_test` now measures this through a real draw, over every species
  the mod places, and fails if the widest caption line reaches the prompt's
  cell. Several test messages were also passing format arguments to a check
  that takes a plain string, so a failure printed `%q` instead of the value.

## [1.1.4] - 2026-08-25

### Changed

- The AREA hint box is **four rows rather than six**. The dialogue box
  double-spaces its two lines because it is typing a story at you and has
  nothing behind it; this is a two-line label over a map, and the sixteen
  pixels that buys back are two whole tile rows of Kanto.

### Added

- **START reopens the hint** once it has been dismissed. Dismissing one you
  were still reading should not mean leaving the AREA screen and coming back
  in. START does nothing at all on that screen in vanilla, so nothing is taken
  away to pay for it, and both presses play the same Press_AB the screen plays
  for every other button.

## [1.1.3] - 2026-08-25

### Changed

- **The AREA hint is the game's own dialogue box now.** It was a bare white
  strip with two lines painted into it, which read as a debug overlay rather
  than as the game talking to you. It uses `Font.drawBox` and the same
  arithmetic on the same constants `src/render/TextBox.lua` uses for every
  other box -- the frame tiles, the box geometry, the text baselines, the
  blinking prompt in the corner -- so it lands on the same pixels rather than
  on pixels that look about right.

### Fixed

- The AREA header ran off the right edge of the screen. Vanilla writes into a
  19-column strip without measuring it, and `CHARIZARD AREA UNKNOWN` is 22, so
  it was cut mid-word. It is now measured in the pixels the glyphs draw -- not
  in bytes, which a variable-advance font skin would get wrong -- and shortened
  to `CHARIZARD UNKNOWN` only when the full line would not have fitted. A name
  short enough to leave vanilla's line alone leaves it alone.
- Every caption line is clamped to the box's own width in one place, so a
  source that forgets its budget cannot overflow.

## [1.1.2] - 2026-08-25

### Fixed

- **An upgraded install had the whole dex surface switched off, while its own
  option row read ON.** HINTS was a three-way choice through 1.0.x and became
  a toggle in 1.1.0. The loader hands a stored option straight back -- it
  checks nothing against the schema the mod defines today -- so an options
  file written by 1.0.x answered `hints == true` with the string `"dex"`.
  Not true. `dexarea.lua` never installed: no AREA on an undiscovered entry,
  no line under the map, and the bench reporting AREA HINTS as off. Three
  separate-looking faults, one stale string.

  Every option row is now checked against its own schema before it is read, so
  this is fixed for the whole class rather than for the row that caught fire:
  a stale value on a toggle, a number out of range, or a choice that is no
  longer offered all fall back to the row's default, with a line in the log
  saying so. `"area"` -- which really did mean "leave the dex alone" -- is
  carried across to OFF rather than reset, so nobody who switched hints off on
  purpose gets them back.

## [1.1.1] - 2026-08-25

### Changed

- **The AREA hint now covers all 151**, not just the species this mod placed.
  A vanilla Pokemon's line is read straight out of the live encounter tables
  -- the map where it has the biggest share, that map's own level band, and a
  rarity worked out from Gen 1's ten slot buckets -- and one that is in no
  table at all falls back to the evolution table (`EVOLVE ODDISH / AT LV21`,
  `LINK CABLE / ON KADABRA`). None of it depends on having caught the thing.
- **A press takes the hint away.** The strip covers the bottom two tile rows
  of Kanto and one of them has nests in it. The first A dismisses the hint,
  the second closes the screen the way A always did; B still leaves at once.
  The engine's own more-below arrow marks the waiting press.

### Fixed

- AREA would not open on an undiscovered entry next to a dex mod that replaces
  the list's rows. The species was being recovered from a row's POSITION, by
  rebuilding the vanilla dex order and indexing it -- which holds only while
  the list is the vanilla list. It now reads the species off the row itself,
  which every dex list carries, so sorting, filtering or replacing the rows
  cannot strand it.
- The screen wraps stacked on every reload. A second load of the mod -- a hot
  reload, a profile switch -- painted a second hint strip over the first.

### Added

- A **DEX WRAP** row on the bench, which names every link that has to hold for
  a press on an undiscovered entry to open AREA: who owns the dex, whether it
  calls the builtin, whether it kept the A handler, and whether its rows name
  their species. Written because the report that sent me here could not be
  reproduced from the outside, and the possible causes need opposite fixes.

## [1.1.0] - 2026-08-25

Six things a human found by playing it, which is the only way any of them
were ever going to turn up.

### Changed

- **The hints moved onto the dex AREA screen, and FIELD NOTES is gone.** The
  POKeDEX now opens its side menu on an entry you have never seen -- vanilla
  refuses, which is backwards for a mod about finding what you have not met --
  with AREA on it, and the AREA map carries a line underneath saying how to
  get there: method, level band, and either the rarity or the HM you need to
  be standing there at all. The FIELD NOTES key item and its screen are
  deleted, and so is the `gen151_hints` companion that added a HINT row to the
  same menu. Both were a second place to look for an answer that belonged on
  the first one.
- Mew keeps its seal: while its gate is shut there is no nest AND no caption.
- **Every text box the mod prints was rewritten to fit.** A page that renders
  three lines does not stop -- the engine only waits between lines when the
  break is `\v` -- so the top line scrolled away while the player was still
  reading it. Fifteen pages across five files did that. `tests/text_test.lua`
  now paginates every string in the mod with the real `TextBox.paginate` and
  fails the build on any page that would scroll unread.
- The LINK CABLE **asks before it commits**, which is where B gets a meaning:
  everything after the question is a trade evolution, and a trade evolution
  has never been cancelable on any cartridge. The question also carries the
  one line of description Gen 1 has nowhere else to put, now that the FIELD
  NOTES screen it used to live on is gone.

### Added

- A second sound on the cable break. The snap stays exactly where it was, on
  the page that says the cable broke; **ZzZzap** now gets an arc of its own --
  the noise channel's 7-bit polynomial, three bursts and a decay, over a
  square sweeping up where the snap sweeps down. It fires as the box comes up
  rather than after the word has finished typing.

### Fixed

- The bench's MEW row said nothing and looked like it did nothing. It now
  confirms what it did, and when MEW EVENT is switched off -- the one case
  where flipping the flag really does move nothing -- it says so instead of
  failing silently.

## [1.0.3] - 2026-08-25

### Added

- **TEST BENCH**, an option in Gen151's own settings, default off. On, the
  START menu grows a **BENCH** row (and OPTIONS grows one under MODS) that
  forces this mod's spawns, hands over the kit, plays the LINK CABLE sounds on
  demand, pushes the break box, flips the Mew gate, warps to every map it
  places on, and marks the dex SEEN. Off, nothing registers: no row, no
  screen, no wrap on the encounter chain.

### Removed

- The `gen151_debug` companion mod, whose entire contents this is. A bench in
  a second archive is a bench nobody has installed at the moment they want it,
  which is exactly how it went. One implementation, in the mod you already
  have. The v1.0.2 archive still exists for anyone who wants the old shape.

## [1.0.2] - 2026-08-25

### Changed

- **MEW EVENT now defaults on.** It shipped off because it is an invention
  rather than a restoration, and that reasoning has not changed -- but a mod
  called Gen151 that leaves 151 out of the box is answering a question nobody
  asked it. Nothing about the feature itself moves: the gate is still all four
  Pokemon Mansion journals, MEW is still absent from the encounter table until
  the flag flips so AREA cannot spoil the location, and the toggle is still
  there for anyone who wants the cartridge's own answer.

## [1.0.1] - 2026-08-25

A companion fix. Gen151 itself is unchanged; the version moves because one
release covers every mod in this repo.

### Fixed

- `gen151_debug`: the bench was unreachable in practice. Its only way in was a
  row appended to the end of the OPTIONS list, which shows four rows at a time
  over a list around thirty long -- so the row sat seven screenfuls down and
  looked like it had never been added. It now sits directly under the MODS
  row, and the START menu carries a **BENCH** item at the top as a second door.
- `gen151_debug`: the CABLE SFX row blamed CABLE SOUND when no sound was
  registered. The snap is built by the LINK CABLE code, so the switch that
  decides whether it exists is TRADE EVOS.

## [1.0.0] - 2026-08-25

First release.

### Added

- Renewable wild spawns for every species with no renewable source on Red,
  Blue or Yellow: the version exclusives, the starters, the one-time gift
  Pokemon, the NPC-trade Pokemon, the fossils and Snorlax. A row is applied
  only where its species is actually missing, so no version has to be
  detected and a species another encounter mod already provided is left alone.
- A two-stage encounter roll: the engine's own `Encounter.roll` against the
  map's original slots, then one independent substitution check at the
  placement's rarity. The encounter rate is never touched, and with every
  rarity at zero the RNG stream is identical to a clean install draw for draw.
- LINK CABLE, sold on Celadon Department Store 4F beside the evolution stones
  for 2100. Runs one trade evolution as a trade evolution -- non-cancelable,
  so it always completes -- then breaks on screen, after the evolution
  resolves and only on success.
- FIELD NOTES, a key item listing every species Gen151 placed that has not
  been caught yet, with the map, the method, the level band, the rarity and
  the gate. Composed from the same placement rows the roll layer uses.
- An optional Mew unlock, default off: reading all four Pokemon Mansion
  journals flips `GEN151_MEW_FOUND` and Mew becomes a very rare renewable
  encounter in the Mansion basement. Until then Mew is absent from
  `data.encounters` entirely, so the dex AREA screen cannot spoil it.
- Ten mod option rows, one per independent decision.
- `tools/gapset.py`, which derives the gap set from the pret disassembly using
  the same parse the engine's own extractor performs, and the rest of the
  derivation pipeline that generates `placements.lua`'s version-exclusive
  rows, `hints.lua` and `SPOILERS.md` from it.

### Not changed, on purpose

- Articuno, Zapdos, Moltres and Mewtwo keep their vanilla statics. They are
  the sole exception to the renewability rule and there is no option to add
  one, so there is no dead row in the options menu either.
- No vanilla encounter slot, level or rate on any map on any version. Asserted
  in `tests/mod_load_test.lua` against the real Kanto tables.
