# Your Phone · Data and recovery

[Player guide](README.md) · [Server setup](server-setup.md) · [Mod integrations](integrations.md)

**The player keeps personal files. The server keeps the shared mailbox.** Losing a phone item doesn't delete either one. A server backup can't restore a player's unshared photos, and a client backup can't restore a server's conversations.

## What gets saved?

| Location | Contents | After a restart |
| --- | --- | --- |
| Player's Minecraft instance | Gallery, wallpaper, settings, saved places, music, tones, local skin and separate web browser profiles | Completed saves remain on that PC. Web services can expire a session. |
| Player memory without the companion (1.0.130 test build) | A phone view of Minecraft whispers, up to 50 messages each for 64 players | Cleared on disconnect, losing the phone or restarting it. Minecraft and server logs are separate. |
| `plugins/WolfPhone/phone.db` on Paper | UUIDs, current player names, phone numbers, profile pictures, contacts, blocks, privacy settings, conversations, invitations, membership, mute and read state | The player reconnects with their UUID and a server phone to access the same mailbox. |
| Same SQLite database | Message text, authors, timestamps, fixed pins, sent photos, clips, voice notes, previews, Feed posts, replies, likes and reports | Committed history can be read again, including messages sent while the recipient was offline. |
| Server memory | Current sessions, typing, pending transfers, calls and live sharing | Temporary state ends. Reconnect, call again or start a fresh share. |
| World and plugin configuration | Inventories and map data in the world; the phone map ID in `plugins/WolfPhone/config.yml` | Preserve these with the matching server backup. |

Saving a place doesn't publish it. Sending a **fixed pin** stores a copy in the conversation. A **live pin** goes to the eligible online members at the start, for 15 minutes, 1 hour or 8 hours. The server does not add a trail of live coordinates to the mailbox. Stopping, disconnecting or restarting ends the share. Recipients can still remember coordinates they saw.

The Paper plugin doesn't receive browser cookies, web logins, the unshared Gallery, local music or the Snapchat camera feed. Web services run through the player's browser and receive what the player sends to them. A **voice note** is stored like an attachment; the plugin doesn't write voice call audio to `phone.db`.

**Without the companion**, the 1.0.130 test build sends whispers through the Minecraft server as normal `/msg` commands. They can appear in game chat and logs. There is no phone database for these conversations. **Wear locally** saves an outfit on the player's PC. A shared selfie can show that outfit even though other players still see the account skin in the world.

## How delivery works

1. The Fabric client checks that the server offers the social channel and that the player has a phone. Paper checks the issued item and uses the Minecraft connection's UUID and name. The first sync assigns a number on that server.
2. Paper checks the conversation, membership and applicable privacy rules. Only joined members can read group history. A pending invite isn't membership. **Feed** is public to phone users on that server; fixed pins and voice notes belong in conversations.
3. The mailbox validates the attachment and commits the action in a SQLite transaction before returning success. A failed transaction is rolled back. **Delivered to inbox** means the server saved it, not that the recipient saw it.
4. Online peers get an update. Offline recipients see saved messages on the next sync. Opening the latest conversation page advances the reader's seen position.

**Who can see DMs?** In-game access is limited by membership. Messages and attachments are stored on the server without end-to-end encryption. Anyone with database or backup access may be able to read them. Limit access to those files. Reports store a message ID, reporter number and time; the Paper log identifies the message and reporter. Authors and `wolfphone.admin` users can remove content they can access. Blocking or muting is not deletion.

## How the mailbox limits work

These are the limits for Paper **1.0.3**. They bound individual requests, not the total size of a server.

| Resource | Behavior |
| --- | --- |
| Server tick | One background worker handles mailbox transactions and media inspection in order. Its queue holds 128 waiting tasks, with up to 6 pending requests per player. Inventory and world access stay on the server thread. |
| History | Indexed inbox and timeline queries return up to 48 conversations or 12 timeline items per page. Directory pages show up to 12 players. |
| Transfers | Photos and clips use 36 × 36 previews. Full attachments are fetched on demand. Data is split into chunks of up to 28,000 bytes, with at most two outgoing chunks per player per tick. |
| Media | Up to 900,000 bytes per attachment, 120,000 bytes per profile or group image. Native clips are up to 15 seconds at 6 FPS. Voice notes are up to 15 seconds of 16 kHz mono audio. |
| Activity | Sends, invites and group creation share a 0.5-second cooldown. Uploads have a 4-second cooldown and new calls a 10-second cooldown. Live pins update every 20 server ticks. |
| Groups | Up to 32 membership slots including pending invites, and 50 owned groups per player. |

**Plan disk space separately.** A thousand maximum-size attachments alone can add about 900 MB before previews, indexes, the write-ahead log and backups. There is no automatic age-based purge or total storage quota in this build. Monitor free space and backup size, set a retention policy for your community and avoid editing the live database. Use one local mailbox per Paper server; don't point multiple backends at the same file.

## Player backups

In CurseForge, open the profile's folder. Close Minecraft and its sign-in window before copying or restoring files. Paths below are relative to that profile.

| Back up | What it restores |
| --- | --- |
| `screenshots/WolfPhone/` | Saved `.png` photos and `.wclip` clips |
| `wolfphone/pins/` | Named places. The lookup key depends on the single-player world path or multiplayer address. Moving a world or using a different address may show a different list. |
| `wolfphone/wallpaper.png`, `wolfphone/style.properties` | Wallpaper, theme and tone selections |
| `wolfphone/skins/` | The outfit for each Minecraft profile on this PC (1.0.130). Use **Restore** in Skins to remove yours. |
| `wolfphone/music/`, `wolfphone/ringtones/` | Your local OGG tracks and WAV sounds |
| `config/wolfphone-client.properties`, `wolfphone/browser-choice.txt` | Phone settings and preferred browser |

Keep `wolfphone/browser-profile/` (Edge), `wolfphone/profile-chrome.exe/` (a Chrome **folder**) and the separate `wolfphone/guest-live/` browser cache private. Leave these out of shared packs and support uploads. Sign in again on a new PC. Single-player inventory belongs to the Minecraft world save, so back up the world as well.

If an app freezes while the game responds, use **Reload** or `/yourphone restart`. The command ends calls and unsent captures and preserves saved logins. After a full client crash, relaunch the same profile, rejoin and check Gallery and the chat before trying again. A capture still being written may be incomplete. Back up the folder first and move a damaged new file aside rather than deleting the whole Gallery.

## Back up Paper

1. Use the server's normal `stop` command. Wait for the process to exit. A clean shutdown lets the mailbox worker finish queued work and close SQLite.
2. Take a dated copy of the **entire** `plugins/WolfPhone/` directory with the world, player data, configuration and plugin version. Keep a separate copy off the server and restrict access.
3. SQLite uses [write-ahead logging](https://sqlite.org/wal.html). If `phone.db-wal` and `phone.db-shm` exist, keep them with the matching `phone.db`. They may disappear on a clean close. Never mix files from different snapshots. For online database-only backups, use a tool built on [SQLite's backup API](https://sqlite.org/backup.html) instead of copying a live file.
4. Practice restoring into a separate test directory. Check the database and test a known conversation and attachment before relying on a backup.

## After a server crash

1. **Preserve the evidence.** Pause automatic restarts, confirm Paper has stopped and copy the whole data folder, including any `-wal` and `-shm` files, before opening it. Check disk space, permissions and the log for `Could not open WolfPhone mailbox` or `Phone request failed`.
2. **Try the intact set first.** With the original files together and writable, start one Paper process normally. SQLite can recover committed work from an intact log. An interrupted, uncommitted action may be absent. A lost acknowledgement can also leave a message saved even though the sender didn't see confirmation.
3. **Verify before resending.** Check `/iphone version`, the phone number, latest conversation, an attachment and Feed. A missing badge is not proof that a message is missing. Check the chat itself to avoid duplicates. Calls and live shares must be restarted.
4. **If the mailbox won't open**, stop Paper. On a disposable, writable copy of the complete folder, confirm `phone.db` exists first. From that directory, if you have the SQLite CLI, run `sqlite3 phone.db "PRAGMA integrity_check;"`. Expect `ok`. This checks structure, not whether a particular message was saved. Don't delete the log or create an empty replacement over the original.
5. **If necessary, restore** a known-good snapshot into a clean directory with Paper stopped. Keep the failed set separately. Restore the matching configuration, plugin version and world data as needed. Start Paper and repeat the two-player checks in [Server setup](server-setup.md#test-with-two-players). A restored backup only covers data up to its timestamp.

**What was tested:** With the 1.0.3 mailbox and Paper's SQLite driver, a disposable process was interrupted during an uncommitted change. Both reopening the original files and restoring a cold copy recovered the committed DM, voice attachment, Feed post, number and unread count. The unfinished change was absent. Both integrity checks returned `ok`. Disk damage and loss of the host still require backups.
