# Your Phone · Server setup

[Player guide](README.md) · [Data and recovery](data-and-recovery.md) · [Mod integrations](integrations.md) · [Fabric client](https://www.curseforge.com/minecraft/mc-mods/wolf-phone) · [Paper companion](https://www.curseforge.com/minecraft/bukkit-plugins/your-phone-server-companion)

**Install the orange SERVER companion once on Paper. Each phone user still needs the blue CLIENT mod.** Other players can join without it. The companion adds phone numbers, contacts, DMs, groups, offline delivery, Feed, voice notes, shared places, live tracking and optional voice calls.

![A group conversation, a community post and a voice call invitation.](images/your-phone-friends.png)

## Choose the right files

| Destination | Minecraft 26.2 build | Purpose |
| --- | --- | --- |
| CLIENT · Player's Windows profile → `mods/` | `YourPhone-Client-1.0.130.jar` or `YourPhone-Client-1.0.129.jar`, plus Fabric API for 26.2 | Install only one client. Use Java 25 and Fabric Loader 0.19.3 or newer. |
| SERVER · Paper 26.2 → `plugins/` | `YourPhone-Paper-1.0.3.jar` | Gives phones and manages the mailbox. Paper provides SQLite. |
| Server resource pack | Matching `assets/wolfphone/` phone assets | Static model for players without the mod. The Fabric client includes its own phone assets. |
| Optional voice | Simple Voice Chat Bukkit plugin on Paper and compatible Fabric mod on both clients | In-game calls only. The tested bridge uses API 2.6.27. |

The [client files](https://www.curseforge.com/minecraft/mc-mods/wolf-phone/files) are for players. The [Server Companion](https://www.curseforge.com/minecraft/bukkit-plugins/your-phone-server-companion) has its own **Bukkit Plugins** listing. CurseForge shows a new project after approval and its files after release. If you only have the client, you can still [give out a local-apps phone](#local-apps-without-paper).

## Install or upgrade

1. Stop Paper normally. For an upgrade, [back up the server data](data-and-recovery.md#back-up-paper) and keep the working JAR outside `plugins/` for rollback.
2. Place **one** companion JAR in `plugins/`. Replace the old WolfPhone or Your Phone JAR. Keep `plugins/WolfPhone/` under that exact name. `WolfPhone` is still the plugin ID and data directory.
3. If you supply a server pack, merge the matching phone item definition, model and textures under `assets/wolfphone/`. Keep the namespace and `wolfphone:iphone` item model. A resource pack alone can show a static item but cannot run the apps.
4. Start Paper with Java 25. Look for `WolfPhone 1.0.3 enabled`, then run `/iphone version` in game. It should say `Your Phone 1.0.3`. Confirm `plugins/WolfPhone/config.yml` and `plugins/WolfPhone/phone.db` exist. No external database service or web account is needed.
5. Have a player with the matching client join. Issue a phone, put it in a hotbar slot and press **K**. Look for **People** beside the date and a number under **Messages → My card**.

## Issue phones

| Where | Example |
| --- | --- |
| Operator in game | `/iphone give Alex` |
| Server console, kit, shop or quest reward running as console | `iphone give Alex` |
| Check the installed build | `/iphone version` in game, `iphone version` in the console |

Replace `Alex` with the **exact name of one online player**. The command takes a name, not `@a` or `@p`. An item that won't fit drops at the player's feet. The `wolfphone.admin` permission defaults to operators and also grants moderation actions. Players don't need it to use a phone.

**Want a phone without asking staff?** Configure a kit, shop, quest or first-join reward to run the console command above with its own player-name placeholder. For a starter phone, run it once after the player joins. Use your reward system's claim tracking to prevent repeat grants. You can also stock a chest with issued phones. There is no built-in crafting recipe or automatic join grant in this version.

**Lost, lent or replaced a phone?** The mailbox belongs to the player's UUID on this server. A replacement restores access to the same number and history. Passing the item to a friend gives them access to their own mailbox. Maintain the same UUIDs when moving hosts or changing proxy settings.

## Local apps without Paper

The Fabric client recognizes the item model. On a vanilla-compatible Java 26.2 server or a world opened to LAN, the host or an operator with command access can issue the same item used in single-player. Replace `Alex` with the online player's username:

```mcfunction
/give Alex minecraft:paper[minecraft:item_model='wolfphone:iphone',minecraft:item_name='Your Phone',minecraft:max_stack_size=1] 1
```

This gives a player with the client a working handset. **In client 1.0.130**, Messages lists online players and uses Minecraft's `/msg` command. Try a whisper each way and check normal game chat. The recipient can reply from chat without a mod. Hidden players, chat settings, command permissions or plugins that replace vanilla whispers can affect this. There is no offline delivery in this mode.

For a server number, saved conversations, attachments, Feed, calls and live pins, use `/iphone give Alex` on Paper instead: the companion verifies its own item marker in the inventory. `/yourphone give` is for single-player with commands enabled.

## Voice calls

Install [Simple Voice Chat](https://www.curseforge.com/minecraft/mc-mods/simple-voice-chat) on the server and each calling client. Enable voice groups, expose the configured **UDP** port through your host and firewall, and verify normal voice chat first. Both players should connect to voice, enable it and exit other groups. In Messages, open a chat and tap **Call**. The other player presses **K → Answer** within 30 seconds.

The plugin creates a temporary isolated group on acceptance. **Hang up** to leave. Voice notes are recorded attachments and need no voice plugin. Snapchat calls use the player's own web account.

## Test with two players

1. Give Alex and Sam a phone each. Check that their numbers differ. Search by name or number and send a DM.
2. Have Sam disconnect. Send another message and wait for **Delivered to inbox**. Reconnect Sam with the phone, open the unread message and confirm the badge clears.
3. Send a photo, open its preview and fetch the full image. Try a fixed place and a live pin. Stop live sharing and confirm only the fixed place remains in history.
4. Invite Sam to a group, accept it, then post a clip to **Feed** and reply. If voice is enabled, test answering and hanging up.
5. During a planned restart, confirm the numbers and messages return. Calls and live locations must be started again.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `/iphone` unknown or denied | Confirm Paper loaded the companion, check `/iphone version` as an operator and verify `wolfphone.admin`. The Fabric JAR doesn't register Paper commands. |
| Item appears but won't open | Check the player's **active** Fabric profile, API, version, key binding and hotbar. A static pack is only artwork. |
| “Join a server running Your Phone” | Check the companion is enabled on this backend, the player has a server-issued phone in inventory, and any proxy passes `wolfphone:social_v1`. Reconnect after fixing the setup. |
| “Player unavailable” | Have both users open Messages with a phone. Check blocks, contacts-only DMs and group membership. An invitation alone does not give access. |
| Voice notes work but calls don't | Verify Simple Voice Chat on both ends, UDP reachability, groups, mute status and whether callers are already in a group. |
| “Network busy” or “Please wait” | Pause and check the conversation before retrying. For persistent delays, inspect disk space, disk latency and the Paper log. |
| Mailbox error or missing history | Preserve the data directory before further changes. Follow [crash recovery](data-and-recovery.md#after-a-server-crash). |
