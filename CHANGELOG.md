# Changelog

## 1.3.1 (2026-11-27)

Fixes for 1.3, and a better way to see what a builder needs.

**What a builder is short of, as items.** When a builder runs out, chat now says it once, in short ("Bob stopped
builder: it's short of 129 blocks of 8 kinds, put them in its chest at ...") with a **[show what's missing]** button:
click it (or hover for the whole list as text) and a chest window opens with exactly the missing items, laid out as
they'd go in the chest. It's look-only: nothing comes out of it and nothing goes in. `/puppet <name> job missing` opens
it any time, even after the builder stopped, and `/puppet <name> job materials <structure>` now shows a structure's
whole bill of materials the same way. From the console both print the full list. No more lists cut off at "and 2 more".

**A builder that can't open its chest says why**: a block or a cat on top keeps a chest shut.

**Puppets with a daily routine sleep in their bed again.** At night a routine puppet walked to its exact home spot first
and only then looked for its bed. If something stood on that spot's way (a chest beside the bed, the bed itself) it
stood there all night, two blocks from a bed it never tried. Now it goes straight to its bed (fetching food from its
chest on the way if it has none), and only waits at the home spot when there's no bed. Two puppets with one bed: one
sleeps, the other waits.

**The example test is safe to run on a world you play on.** In 1.3 it removed every puppet on the server, killed
every mob, pet, villager, item frame and armour stand in loaded chunks, and cleared blocks near 0, 0. It now works in
its own test area far out (x and z 29,990,000, up at y 200), touches only that area and its own puppet, and clears
the area again when it's done. Baselines saved by the old one still match.

**`/puppet test run` with a name that doesn't exist** says where it looked instead of "An unexpected error occurred",
and a headless run (`-Dpuppets.test=...`) with a missing file now stops with exit code 1 instead of never finishing.

**`/puppet tactics use <team> faeling`** (or any bundled brain) loads that brain, as `/puppet brain` does. Before, it
started an empty brain with the same name.

**A companion with nothing to hand over** says so, instead of walking over and standing there.

**Every version:** 1.16.5, 1.18.2, 1.19.2, 1.20.1, 1.20.4, 1.21.1, 1.21.4, 1.21.11 and 26.3, on every loader, 22 builds.

## 1.3.0 (2026-11-27)

Puppets that live and work alongside you, and that test your server. And two new brains.

**Two new brains: Mae 6 and Faeling.** Pick them on the War page, with `/puppet brain <team> mae6` / `faeling`, or fight one yourself
with `/puppet duel faeling`.
- **Mae 6:** a small neural network picks the technique for every exchange (Mae 5 used a table), trained on 13,339
  wars. Wins 75% of rounds against Puppets 1.1 and 54% head to head against Maestro 4.8.
- **Faeling, the last Puppets brain:** Mae 6's choices, with a second network on the controls that decides every tick
  how to move, strafe, sprint, jump, swing and block in close fights. Trained by trial over 405,164 duels, including
  against copies made to find its weak spots. Tested in the 1.3 jar, it won 74% of rounds against Maestro 4.8
  (236–85), 75% against Mae 5 (241–80), 72% against Mae 6 (245–95) and 97–100% against Puppets 1.1, over standard
  kits, random kits and fights where its opponent had better gear.
- Faeling is full strength on hard (and when no difficulty is set). On easy and normal it fights like Mae 6 with that
  difficulty's limits, so it stays beatable. Bows, crossbows and guns are still Mae's.
- A saved or copied Faeling keeps its tick network.

**Companions:** "Bob, come with me" (or `/puppet Bob companion me`). A companion stays near you, fights monsters
that come at either of you (with crits, keeping clear of a creeper about to blow), picks up what's lying about, and
brings you its haul when its pockets fill ("Bob, give me your stuff" any time). It catches up if you get far ahead,
and sleeps in a bed near you when you sleep, so it never holds the night up. "Bob, help me mine / chop / farm" has it
work around wherever you are, and move with you.

**Builders:** `/puppet <name> job builder structure <name> at <x y z> [rotate 90|180|270] [from <chest x y z>]`, or
"Bob, build my_house there with stuff from that chest". A builder follows a structure block save (your world's, any
built-in one like `minecraft:village/plains/houses/plains_small_house_1`, or a `.nbt` / Litematica `.litematic` in
`puppets/structures`) block by block in survival: from the ground up, solid blocks before what hangs off them, digging
out what's in the way, fetching materials from the chest and saying what it's short of. Several puppets given the same
build share it out. `/puppet <name> job materials <structure>` lists what a build needs.

**Daily life:** `/puppet <name> routine home <x y z> work <job...>`, or "Bob, live here and work as a farmer". By day
it works its job; in the evening it walks home and sleeps in a bed there; in the morning it goes back to work. At home
it takes food from its chest when it has none.

**Orders in chat, 1.3:** "there", "here" and "that chest" mean what you're looking at (or where you stand); "then"
chains orders ("Bob, go there then fish"), each starting when the one before is done. Jobs by name ("mine here",
"chop trees over there and put the logs in that chest", "fish"), building, companions and routines all work from chat.

**Test kit, for modders and server admins:**
- `/puppet loadtest start <count> [radius <r>]`: puppets that play like players (roaming, mining, chopping, building,
  fighting) fill the area, and every 10 seconds you get the server's tick time and which chunks the puppets cost the
  most in. `/puppet loadtest stop` writes the report to `puppets/reports`.
- `/puppet test run <name>` runs `puppets/tests/<name>.txt`: commands, `wait`, `test <title>`, `assert <command>`,
  `waituntil <command> [timeout]`, and `same <name> <area>` (the first run saves what the area looks like; later runs
  fail if it changed, so a recorded script replayed by a puppet becomes a regression test). Results to chat and to
  `puppets/reports` as text and JUnit XML. An example comes with Puppets.
- Headless for CI: start a server with `-Dpuppets.test=<file>`; it runs the scenario, then stops with exit code 0 if
  everything passed and 1 if not.

**Film tools:** `/puppet campath <name> add [seconds]` at each point of a shot, then `/puppet campath <name> play`:
your view glides through the points on a smooth curve, worked out every frame. `/puppet scene <name> record <actor>`
records you as one actor while the parts recorded so far play around you; `/puppet scene <name> play [campath <path>]`
plays every part at once as one take, with the camera path if you give one.

**Mob puppets 2.0:** right-click while you drive a mob uses its own power where you look: ghast fireballs, blaze fire
charges, skeleton and pillager arrows, snow golem snowballs, witch potions, wither skulls, shulker bullets, llama spit,
evoker fangs, the warden's sonic boom, and an enderman's teleport. Each has the mob's own recharge. Also
`/puppet mob <name> power`.

**In the menu:** the Jobs page has a new More page with all of this for the picked puppet: make it your companion
(and what it helps with), give it a home and a day's work, build a structure where you're looking, record and play a
camera path, and run a load test or the example test.

**They carry on after a restart:** puppets already came back after a server restart; now they also go back to what they
were doing: their job, routine, guarding, wandering or following, and companions to their owner (waiting for them if
they aren't on yet).

**Puppets don't hold the night up:** puppets aren't counted when players sleep, so the night skips as if only the real
players were on (1.18.2 and newer; `puppetsCountForSleep` in the config turns counting them back on).

**Works with Embeddium, Sodium and Rubidium:** since 1.2, Puppets crashed the game on load next to Sodium-based
renderers (they replace the terrain setup that the possession camera hooked into). That hook is now skipped when one of
them is installed; they already build terrain around the camera.

**Bundled brains stay as shipped:** in 1.2, after a restart a world's saved copy of a bundled brain (Maestro 4.8,
Mae 5) came back without being fixed and kept learning from every fight, drifting from the trained one. Bundled brains
are now read fresh from Puppets each time the server starts.

**Smaller things:** `/puppet <name> rightclick` now says what it clicked and what happened.

**Every version:** 1.16.5, 1.18.2, 1.19.2, 1.20.1, 1.20.4, 1.21.1, 1.21.4, 1.21.11 and 26.3, on every loader, 22 builds.

## 1.2.0 (2026-11-18)

**Every version Puppets runs on:** Minecraft 1.16.5, 1.18.2, 1.19.2, 1.20.1, 1.20.4, 1.21.1, 1.21.4, 1.21.11 and 26.3
(Fabric and Forge, plus NeoForge from 1.20.4; 26.3 on Fabric and NeoForge). 22 builds, each tested in game.

**Puppets fight like players now.** Puppets at war used to walk at their enemy and swing. Now each team fights with a
trained brain that picks its moves the way a PvP player does: crits, W-taps and S-taps, timing hits, circling, shield
blocks, baits and counters, breaking shields with an axe, pulling in with a fishing rod, poking from the edge of reach,
and backing off to eat and heal. It reads what its enemy does and changes its plan.

- Two brains come with Puppets:
  - **Maestro 4.8** (the default): the all-rounder. Reads how its enemy fights and picks a fight plan every 10 seconds.
  - **Mae 5**: thinks twice a second, choosing one of 14 techniques for every exchange. Trained on 7,691 wars.
- `/puppet brain` lists them. `/puppet brain <team> <brain>` gives a team a brain (add `learn` to have it keep learning
  from its fights), `/puppet brain <team> off` goes back to the 1.1 way of fighting, and `/puppet brain default <brain>`
  changes what teams use when nobody picks.
- How good they are: against 1.1 puppets, Mae 5 won 72% of rounds (287–114, over standard kits, random kits and fights
  where the 1.1 puppet had better gear), and Maestro 4.8 won 64% in its tests. Head to head they're about even: Mae 5
  won 283 rounds to Maestro 4.8's 295.

**Fight one yourself:** `/puppet duel [brain] [easy|normal|hard] [rounds]` spawns a puppet next to you with a copy of your
kit and fights you, first to the rounds you ask for (one if you don't). Easy reacts slowly, misses and knows few moves;
hard is everything it knows.

**Difficulty in wars:** `/puppet war red blue skill easy|normal|hard`, or each team on its own with
`/puppet tactics skill <team> easy|normal|hard|learning|basic` (basic is 1.1's plain fighting).

**Squads:** from normal difficulty up, a team on foot fights together: everyone focuses the most hurt enemy near the
squad, and nobody runs on ahead to get picked off alone.

**Tournaments:** `/puppet bracket start <first to> <kit> <Name=brain:skill> ...` runs a knockout bracket where you stand,
each match a duel in rounds, until there's a champion. For example
`/puppet bracket start 3 stone Maestro=maestro4 Mae=mae5:hard Rookie=easy`. `/puppet bracket status` shows who's on,
`/puppet bracket stop` ends it.

**Broadcast camera:** `/puppet camera [on|off] [speed]`. Your view stays where you stand and turns after the fight like a
camera operator would: it lets small moves go, eases in and out, and never whips round. Good for watching or recording
a war. Moving the mouse hands the view back to you.

**The Arena page:** a new page in the menu (O, then War, then Arena >) for all of the above: duel a brain at a difficulty,
set each team's difficulty, start a tournament from a ready-made line-up, and switch on the camera.

**Brains you can keep:** a team that's learning gets better at beating whoever it fights, you included.
`/puppet tactics save <team> <name>` saves what it learned to `puppets/brains/<name>.json` (shared between worlds and easy
to send to someone), and `/puppet tactics load <name> <team>` brings it back. `/puppet tactics stats` shows what each
team has learned.

**Driving mobs and puppets far away (fixed):** while you drive or watch a puppet or a mob puppet, the world around it now
loads and draws however far you take it. Before, taking it past your view distance snapped the camera back to your body.
Your body stays where you left it with its chunks kept loaded, and if anything hurts it while you're away, a warning
shows above your hotbar. Your own hand and what you hold are no longer drawn in front of the puppet's eyes while you drive it.

**Respawned puppets on 1.21.11 and 26.3 (fixed):** a puppet brought back with `/puppet <name> respawn` (or between a war's
rounds) couldn't be hurt any more, because the game waited for a client that a puppet doesn't have. They now come back
fully in the fight.

## 1.1.0 (2026-11-13)

**Five more Minecraft versions.** Puppets now runs on 1.16.5, 1.18.2, 1.19.2, 1.20.4 and 1.21.4 as well, on Fabric and Forge, plus NeoForge from 1.20.4. That's nine versions and 22 builds in all. Every build passes the same in-game test: spawning, walking, jumping, following, scripts, the menu, driving, recording and replay, and inventory. The 1.16.5 build runs on Java 8, like the game itself.

**Smarter wars**
- Tanks and aircraft go looking for enemies across the whole battlefield (up to 1,024 blocks), instead of only what's nearby. Gunners hold fire until a target is close enough to hit.
- An aircraft with no enemy in sight circles where it is, instead of falling out of the sky. A helicopter on the ground lifts off and waits.
- A tank stuck on a rock or a wall backs off at an angle and tries again.
- The War page opens without a puppet picked. The whole-war buttons work, and the ones for a single puppet are greyed out.

**For addon makers**
- Addons can add their own commands, run something every server tick, and add pages to the menu's War screen.
- A new war advisor hook lets an addon steer puppets in a fight: where to move, when to hold fire, where to fly, how wide to circle and how close to drive.

**On the older versions (1.16.5 to 1.19.2)**, signs only have a front, so recorded sign edits all go on the front. Superb Warfare and TACZ support is only on the versions those mods exist for.

## 1.0.0 (2026-11-08)

The first release.

**Builds:** Minecraft 1.20.1 (Fabric, Forge), 1.21.1 (Fabric, Forge, NeoForge), 1.21.11 (Fabric, Forge, NeoForge), 26.3 (Fabric, NeoForge). Every
build passes the same in-game test: spawning, walking, jumping, following, scripts, the menu, driving, recording and
replay, inventory and stats; the mob test checks every mob feature below.

### Puppets
- Real players: tab list, `/list`, damage, air, hunger, saving, riding.
- The menu (O): spawn, pick, and work any puppet; every button shows its command.
- Actions: move, jump, sneak, sprint, look, turn, use, attack, mine (once, held or every N ticks), drop, swap, slots,
  screens (click, buttons, trade, signs), mount, run any command, say, respawn, kill.
- Behaviours: follow, goto, wander, guard, stay.
- Recording and replay, including other mods' packets; replay in place or relative.
- Plain-text scripts: wait, repeat, loop, waituntil, @Name, log, stop.
- Possession: drive a puppet with your own keys and see through its eyes.
- Shadow: a puppet of you stays when you log off.
- Skins from any player, kept across restarts. Rejoin after restart.
- Named mod support: Superb Warfare, TACZ, Trinkets, Curios, Rackcraft.
- Superb Warfare: puppets change seats, fire mounted guns at a named target (the turret keeps tracking it between
  shots), and fly aircraft in a circle with `sbw orbit <x> <y> <z> <radius>`, using the same mouse and throttle a
  player's client sends. An AC-130 holds about ±8 blocks of a 200-block circle.
- Helicopters: `sbw goto <x y z>`, `sbw hover` and `sbw orbit` fly an SBW helicopter (Mi-28, AH-6) with the collective,
  the mouse and its own hover mode; it hovers within about a block and circles within about a block of the ring.
  Gunners aim along SBW's own firing solution, so they hit from a moving aircraft.
- Puppet warfare: `/puppet <name> team <team>`, `/puppet <name> fight [teams]`, `/puppet war red blue`. Each puppet finds the
  nearest enemy on another team and fights with what it has: planes and helicopters circle over them, tanks close in
  and fire, gunners track and fire, TACZ riflemen keep their distance and reload, archers aim for the drop, and the
  rest charge in with swords (hitting the vehicle if the enemy is inside one).
- Loadouts: `/puppet kit save <name>` keeps what you carry and wear; `/puppet <name> kit <name>` hands it out.
- Wars that keep going: `/puppet war red blue respawn` brings the fallen back after 5s where they started, with their
  kit. `/puppet peace` ends it. Mob puppets join wars too (`/puppet mob <name> team red`): zombies charge, skeletons
  shoot, golems smash.
- Anti-air: puppets crewing an HPJ-11 or LAV-AD (or holding an Igla) go for aircraft first; `fight prefer air|ground`
  to choose. Puppets fire Superb Warfare's own hand-held guns and launchers, and reload them.
- Rounds: `/puppet war red blue rounds 5`. A round ends when one team is left standing; everyone goes back where they
  started with what they started with, until a team has won 5. A war without rounds or respawns ends by itself when
  one side is gone.
- The war's score on screen: bars at the top for the round and score and for each team (still up, kills, fighters
  and vehicles lost), a casualty list in the sidebar (every kill as `killer [weapon] victim`, every vehicle or
  emplacement destroyed), each kill above the hotbar, and a title for each round and the winner. `/puppet war hud
  off` hides it (config `warHud`). It's all the game's own bars, sidebar and titles, so players without the mod see it.
- Igla homing: puppets keep their Igla's sights up while the missile flies (it only stays guided while its owner
  aims), aim under its launch kick and lead the aircraft, and hold fire when it's too close to turn.
- A puppet that can't see an enemy goes after the nearest one instead of standing still, and one trapped in a pit
  digs a staircase out (config `digOut`).
- Pathfinding: puppets walking somewhere find their way round walls, up steps and round lava (config `pathfinding`).
- Patrols: `/puppet <name> patrol <x y z> <x y z>... [once] [wait <ticks>]`.
- Chat orders: say "Bob, follow me", "Bob, come here", "Bob, stay", "everyone, guard" (config `chatOrders`).
- Mob puppets drive Superb Warfare vehicles too: possess one in the driver's seat, or `/puppet mob <name> sbw <keys>`.
- `check` for automated tests; addon API with an example addon.

### Jobs
- miner, quarry, lumberjack, farmer, courier, fisher, crafter (plus guard), by command or the menu's Jobs page.
- Real tools at real speed, digging only what it can see (tunnelling to hidden ores), eating when hungry, emptying
  into a chest, picking up drops, and stopping with a reason when it runs out of something.

### Driving together
- A second driver joins the first: keys add up, the look follows whoever turned last; a co-driver takes over when
  the main driver lets go.
- Watch: look through a puppet's eyes without driving.

### Mob puppets
- Take over any mob (`/puppet mob take`, or the menu's Mobs page); its own AI stands down.
- Walk, look, jump, goto, come, follow, wander, stay, attack, mount; scripts and recordings; driving.
- Per kind: horses jump high and rear, farmers harvest and plant, tamed pets sit, sheep graze, creepers ignite,
  endermen pick up and place blocks.
- Unrestricted: place, break, fly, talk, hit, speed, teleport.
- Own mind: hand its AI back while it stays a puppet.

### Fixed during testing

- TACZ: puppets no longer sprint into range (TACZ won't fire or reload on the run).
- NeoForge: mods that send data to joining players (Curios) no longer stop puppets joining.
- Puppets really jump, sneak and sprint (the API's hold-key methods had hidden the game's own).
- A mob taken mid-walk stops where it stands.
- Forge 1.21.1: if the world starts before Forge's event bus, `/puppet` registers on the first tick.
