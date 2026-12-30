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

Hold **Tab** in first person or hold the scoreboard button in **Room** to see kills, deaths and K/D. Acid is green and Hydro is blue. OBJ is reserved for future modes. After elimination choose a weapon and respawn after five seconds. Protection lasts three seconds or until you fire.

**Profile** saves live stats locally across characters on this PC. Draws and unfinished games count as played. Practice is excluded. A shotgun blast counts as one shot, with head hits taking priority. K/D uses kills when deaths are zero.

This experimental build uses approximate hit volumes and 125 HP. The host uses reported player positions and scenery-clipped shots without latency compensation. Remote weapon animations are still in development. Third-party plugins may break after game updates.
