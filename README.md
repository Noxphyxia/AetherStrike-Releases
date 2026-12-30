# AetherStrike for Dalamud

First-person practice and private arena setup for FFXIV. This repository distributes compiled builds and the Dalamud update feed.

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

Everyone should use the same version. Stand at the desired center and choose **Private Room → Internet → Create Room**. Share the full room code privately. Guests paste the code and choose **Join Room**. Choose weapons and teams, enter first person and move to the marked spawns. Once everyone is ready the host holds Alt and clicks the countdown button.

The host PC runs the room. Internet rooms start a bundled Windows x64 helper, AetherStrike.Link, which uses iroh for encrypted connections and public development relays. Participants share callsigns, loadouts and setup information including positions with the host. Invites contain connection information and peers may see each other's IP addresses. Only exchange codes with people you trust. Use the separate LAN option only on trusted networks.

This experimental build supports solo practice, rosters, spawn validation and a shared timer. Remote weapon animations and player damage are in development. Third-party plugins may break after game updates.
