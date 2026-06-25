# First Campaign Checklist

Use this as the short path from "I installed it" to "we flew Turn 1 and the campaign advanced."
It deliberately favors safe defaults over exploring every setting.

## Before launch

1. **Install the latest build.** Download `414th-retribution-latest.zip` from
   <https://github.com/bradyccox/414Ret/releases/tag/latest>, extract it outside
   `C:\Program Files`, and run `retribution_main.exe`.
2. **Point Retribution at DCS.** On first launch, select your DCS World install and your
   `Saved Games\DCS` folder. Start Retribution before DCS so it can manage `MissionScripting.lua`
   and record mission events.
3. **Keep a backup habit.** Save the campaign before generating each turn. A campaign saved by a
   newer build may not load in an older build, so keep per-turn backups if you are testing builds.

## New-game choices

1. **Pick a manageable campaign.** For a first run, choose a smaller map/campaign rather than a
   huge, unit-heavy theater. You can move to *Germany - Red Tide* once the loop feels natural.
2. **Use the recommended factions and date.** The campaign's recommendations keep aircraft,
   weapons, units, and liveries aligned with the scenario.
3. **Leave the core systems on defaults.**

   | Setting / system | First-run recommendation |
   |---|---|
   | IADS engine | Leave **MANTIS** selected for new campaigns; Skynet is still available for preference or older saves. |
   | Recon intel-fog | Leave **ON** so TARPS and BDA matter. |
   | TARS / TIC / Flight Control | Leave default plugin states unless you are isolating a problem. |
   | SCAR auto-planning | Leave **OFF** until you have flown a hand-built SCAR. |
   | Combat SAR auto alert | Leave **OFF** unless you specifically want the AI standing alert. |
   | Drop-spawn unit placement | Leave cheat settings **OFF** for normal play. |
   | DTC cartridge export | Leave **OFF** unless Hornet players want to test the manual DTC load flow. |

4. **For multiplayer, enable "Never delay player flights."** This keeps human pilots from being
   held out of the cockpit by AI schedule timing.

## Turn Zero

1. **Review your air wing.** Make sure you have enough aircraft for CAP/BARCAP, SEAD/DEAD,
   Strike, CAS/BAI, and support. If you want fork-specific tasks, check for the right squadrons:
   F-14 for TARPS, C-130J for JAMMING, CH-47/C-130 for Combat SAR.
2. **Buy conservatively.** Aircraft and ground-unit purchases arrive next turn. Use auto-purchase
   if you do not want to hand-manage routine reinforcement.
3. **Set ground stances.** Defensive holds, Aggressive/Breakthrough pushes, Retreat falls back.
   Your air plan should match the ground posture.
4. **Use Reveal fog of war only as a planning/debug view.** It shows ground truth but is never
   saved. Turn it back off if you want the campaign's recon game intact.
5. **Commit Turn Zero.** There is no mission to fly on Turn Zero; committing moves you to Turn 1.

## Turn 1 planning

1. **Start with one clear objective.** Pick a front, SAM site, convoy, airfield, or ground target
   and build one package around it.
2. **Frag the support the target needs.** Strikes near air defenses need SEAD/DEAD and escorts.
   CAS/BAI should support the front you actually want to move.
3. **Check TOT and starts.** Cold-start player flights can push timing earlier; adjust package TOT
   if any start time becomes invalid.
4. **Add player slots.** Make the human flights client/player slots before generating.
5. **Generate the mission and keep the window open.** The generated `retribution_nextturn.miz`
   is the mission to load in DCS.

## Flying and debrief

1. **Load the generated mission in DCS.** For co-op, upload the same `.miz` to the dedicated
   server and fly it there.
2. **Fly the plan or skip the turn.** Only events inside the running mission change the campaign.
3. **Exit and submit results.** Accept the debrief results in Retribution to advance the campaign.
   Read the Mission Impact summary first: territory, runway damage, aircraft losses, and pilot
   outcomes tell you what actually changed.
4. **Save after the debrief.** That becomes the starting point for Turn 2.

## If something looks wrong

- A runtime feature did not appear: check that its Lua plugin is enabled, then see
  [Lua Plugins](Lua-Plugins).
- A SAM picture feels strange: read [IADS Engines: MANTIS and Skynet](IADS-Engines-MANTIS-and-Skynet)
  and [Air Defense and the Air War](Air-Defense-and-the-Air-War).
- Your target is visible but composition/rings are missing: that is probably recon intel-fog.
  See [Fog of War and Reconnaissance](Fog-of-War-and-Reconnaissance).
- A custom payload did not load: suspect a stale CLSID first. See [Custom Loadouts](Custom-Loadouts).

## Next pages

- [Getting Started](Getting-Started)
- [Air Wing Configuration](Air-Wing-Configuration)
- [Turn Zero](Turn-Zero)
- [Your First Operation](Your-First-Operation)
- [Mission Planning](Mission-planning)
