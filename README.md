# AetherStrike for Dalamud

First-person practice and private matches for FFXIV. This repository distributes compiled builds and the Dalamud update feed.

## Install once

1. Open `/xlsettings` and select **Experimental**.
2. Under **Custom Plugin Repositories**, paste the URL below, click **+**, enable the entry and save.
3. Open `/xlplugins`, search for **AetherStrike** under **All Plugins**, then choose **Install**.
4. Enable Penumbra for native weapons and open `/astrike`.

```text
https://raw.githubusercontent.com/Noxphyxia/AetherStrike-Releases/main/repo.json
```

Keep the repository enabled. Use Dalamud's normal plugin updates for new releases. If you previously installed AetherStrike as a development plugin, disable that copy before installing here.

## Internet room test

Everyone should use the same version. Use **Enter first person** on **Create / Join** to scout an area. Press Esc to return. The distance readout is available in Practice only.

Stand at the desired center and choose **Create / Join → Internet → Create Room**. Outdoor radii range from 50 to 500 yalms. Spawn pads can move inward to clear ground. Housing automatically uses a smaller radius. Weapon range remains 200 yalms. Share the full room code privately. Guests paste the code and choose **Join Room**. Choose weapons and teams, enter first person and move to the marked spawns. Once everyone is ready the host holds Alt and clicks the countdown button. Esc clears readiness and cancels a pending countdown while keeping your weapon. Return to first person in your spawn to ready up again.

The host PC runs the room. Internet rooms start a bundled Windows x64 helper, AetherStrike.Link, which uses iroh for encrypted connections and public development relays. Participants share callsigns, loadouts, positions and shot paths with the host. Invites contain connection information and peers may see each other's IP addresses. Only exchange codes with people you trust. Use the separate LAN option only on trusted networks.

Hold **Tab** in first person or hold the scoreboard button in **Room** to see kills, deaths and K/D. Acid is green and Hydro is blue. OBJ is reserved for future modes. After elimination choose a weapon and respawn when the timer expires. Protection lasts three seconds or until you fire.

**Profile** saves live stats locally across characters on this PC. Draws and unfinished games count as played. Practice is excluded. A shotgun blast counts as one shot, with head hits taking priority. K/D uses kills when deaths are zero.

## Playtest 0.0.13.2

Update everyone before hosting. Copy a trusted friend's full AS1 invite and choose **Join from clipboard**. Only room members receive character IDs, positions, weapons and aim information. The host also receives displayed race, estimated height and shot paths.

- **Practice → Enter first person** lets you practice locally on visible players, mobs and NPCs. A hit shows temporary health on your screen. Their actual HP and actions stay untouched.
- **Create / Join → Shared practice** lets friends spawn and spar immediately without affecting scores or lifetime stats. Anyone in the room can join mid-session. Nearby nonparticipants and NPCs are also local practice targets. Their simulated health and falls stay on the shooter's PC. Room members instead use host-confirmed hits.
- Hold **Alt** in first person to switch weapons in either practice mode. Switching preserves HP. Competitive loadouts still lock until death. Practice eliminations use the short beep from the kill clip. Matches retain the spoken confirmation.
- Watch the other player from the front. Their weapon should rest diagonally, rise during fire, and lift higher when aiming. Shared pose timing and physics need in-game verification. Rigs without the expected humanoid joints use a simpler tipping motion.
- The Room panel shows the rendered race, estimated height and assigned HP. Lalafell start with 100, Elezen and Viera with 130, Roegadyn and Hrothgar with 145, and everyone else with 125. Height is estimated from the rendered skeleton. Test unusual scaling before a match.
- **Ragdoll duration** in Practice, Settings or Create / Join sets a 5–60 second timer, default 5. Set it before creating the room. The host controls the room timer and respawn delay. Solo targets use your own setting. Falls tip away from the shooter without changing actual character positions.
- KIA fades to black on elimination. The fall uses a local joint simulation with a flat floor. Remote grips, falls and appearance overrides are experimental. Scene weapons require Penumbra on each viewing PC.
- After Match Over the host can press **Rematch**. Select loadouts again and return to spawn.

If the overlay appears, open **Settings → Weapon and hands**. Check the Penumbra base and last failure. A personal collection can work while the base is unassigned. If needed, assign a real collection with no enabled mods as base. **This changes Penumbra globally for unassigned objects and persists outside AetherStrike.** Record the old selection before applying and restore it in Penumbra if needed. Re-enter first person and check for Native model loaded. If a valid base is already set, share the displayed error before changing anything.

The host uses approximate hit volumes and scenery-clipped shots without latency compensation. Third-party plugins may break after game updates.
