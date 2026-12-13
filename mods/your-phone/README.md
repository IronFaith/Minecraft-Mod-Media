# Your Phone

[CurseForge](https://www.curseforge.com/minecraft/mc-mods/wolf-phone) · [Gameplay gallery](https://www.curseforge.com/minecraft/mc-mods/wolf-phone/gallery) · [Server setup](server-setup.md) · [Data and recovery](data-and-recovery.md) · [Mod integrations](integrations.md)

![A phone for your hotbar. The Midnight home screen above pixel mountains.](images/your-phone-hotbar.png)

**Playing solo? Install the Fabric client and Fabric API.** You can check your skin, take photos, play music, save places and open web apps without a Paper server.

## Which file do I need?

| Where you play | What to install | How to get the phone |
| --- | --- | --- |
| Single-player | Your Phone client + Fabric API in the player's `mods` folder | Enable commands and run `/yourphone give`. |
| LAN or multiplayer without Paper | The same client + Fabric API. Client 1.0.130 adds Minecraft whispers in Messages. | The host or an operator can [provide a compatible item](server-setup.md#local-apps-without-paper). The client cannot grant one on a remote server. |
| Multiplayer with a saved mailbox, Feed and live pins | Same client for each phone user, plus the [Paper companion](server-setup.md) once on the server | An operator runs `/iphone give Alex` while Alex is online. |
| In-game voice calls | The social setup above, plus [Simple Voice Chat](https://www.curseforge.com/minecraft/mc-mods/simple-voice-chat) on Paper and on each caller's client | Open a DM or group and tap **Call**. Voice notes work without Simple Voice Chat. |

**Versions:** Minecraft Java 26.2, Java 25, Fabric client **1.0.129** on Windows and optional Paper plugin **1.0.3**. Features marked **1.0.130** are in the test build. Check CurseForge Files for availability.

In CurseForge, select a **26.2 · Fabric** profile. Check [Files](https://www.curseforge.com/minecraft/mc-mods/wolf-phone/files) for the published client versions. Use Fabric Loader 0.19.3 or newer and Fabric API for 26.2. If installing manually, keep one `YourPhone-Client-*.jar` in that profile's `mods` folder. Replace any earlier phone client. A server plugin belongs in the server's `plugins` folder, never in the player's profile.

## Pick it up

| Action | Controls |
| --- | --- |
| Raise or lower | Press **K** with the phone in your hotbar or right-click it in either hand. **Esc** lowers it. |
| Go Home or resize | Press **Home** or tap the white pill. Tap **+ / −** at the bottom right to change size. |
| Keep moving | Walk normally in native apps. Hold **Alt** with movement keys while typing or using a web app. |
| Stow or use the mini-map | Press **K** again outside text entry in a native app to return to your previous slot. **Alt + K** toggles the mini-map while you have a phone in your inventory. |
| Control sound | **M** mutes. `[` and `]` adjust volume. |

## From skin to selfie

![Skins, the selfie grid and a campfire photo in Gallery.](images/your-phone-studio.png)

Open **Skins** and scroll through online players. Drag the model to rotate it, tap to turn it around, toggle **Layers** or zoom in with **Face**.

**Try a skin in 1.0.130.** Tap **Find skin** or the player's name, type a Java username and press **Enter**. You can also drag a 64 × 64 PNG (up to 512 KiB) onto Skins. Preview it, choose **Classic** or **Slim**, then tap **Wear locally**. You'll see it on your character and in selfies. Your account skin and the skin other players see stay the same. Tap **Restore** on your own model to switch back.

The icons beside the clock open **Gallery** on the left and **Camera** on the right. Flip the camera, use the grid and timer, and zoom up to 4×. **In 1.0.130**, the selfie preview faces you while **W** still walks forward. Drag the preview or hold right mouse to look around. While aiming, left-click to take a photo or stop recording. Release right mouse to use the controls.

Native clips run up to 15 seconds and can replay Minecraft sound effects. They don't record your desktop or microphone. Tap the Gallery preview for a photo grid, drop a PNG, JPG or GIF into Gallery, or select **Use as wallpaper**. With the Paper companion, **Send…** lets you check the recipient and preview before sharing.

## Use your own accounts

![TikTok LIVE's connection screen, the Minecraft Volume Alpha album on Spotify and a Minecraft selfie in the Snapchat camera preview.](images/your-phone-accounts.png)

Open a web app, choose **Sign in**, sign in directly with the service in the separate Chrome or Edge window, then close that window to return to Minecraft. Your Phone uses a browser profile for this game instance. It doesn't inherit your everyday browser's logins or send them to Paper. Changing browsers may require signing in again. Access, subscriptions, playback and calls depend on the service, account, region and browser.

- **Spotify:** open your library. Playback can continue on Home and in native apps. Tap **Stop** on Home to end it. Opening another web app replaces the current one.
- **TikTok:** scroll with the wheel. With the phone lowered, use **Alt + wheel**. In **1.0.130**, tap **QR code** to open TikTok's own login in the same tab. Scan and approve in the TikTok mobile app. Leave that tab open until your account appears. If TikTok reports a login limit, wait for the service to allow another attempt.
- **LIVE Center:** enter a creator's username and choose **Connect to chat** (**Read as guest** in **1.0.130**). Public rooms that allow guests need no sign-in. The phone reads chat, gifts and viewer counts without posting. In **1.0.130** you can also paste a `https://www.tiktok.com/@name/live` link. If the first connection fails, the phone can try a separate guest browser. **Use web room** uses your usual phone browser profile instead.
- **Snapchat:** **Flip** switches between the world and your avatar. Right-click the active preview to hold the camera, right-click to take a still, or use **Alt + R** to start and stop a video Snap outside calls. The virtual camera also works as a video source where Snapchat supports it. Snapchat calls are separate from server voice calls.
- **YouTube and Crunchyroll:** in **1.0.130**, if YouTube gets stuck after you skip ahead during playback, give it a few seconds. It can reopen the video at the selected time. Crunchyroll opens its login page directly. Use **Sign in** for browser verification. Protected playback may require a supported browser and subscription.

**Streaming:** Under **Settings → All settings & streaming**, tune the angle, distance and field of view. Optional Spout2 output uses the `WolfPhone Vlog Camera` source. Balanced and High can supply a separate 720 × 1280 portrait feed. The Windows x64 Spout runtime is separate. If shaders and a second camera cost too many frames, try Low, which reuses the visible view.

## Meet up with friends

![A Trail crew chat with a saved pin, the server Feed with a clip, and an incoming voice call.](images/your-phone-friends.png)

**Solo or on LAN in 1.0.130:** open **Skins → My contact card** to see your own face and copy your Minecraft username. If you're hosting, use **Esc → Open to LAN** and [give your friend a phone](server-setup.md#local-apps-without-paper). Open **Messages**, choose a player in **This world**, type and press **Enter**. These are ordinary Minecraft `/msg` whispers. A friend without a phone can read them in chat and reply with `/msg YourName hello`. The phone clears this history when you leave. Server rules and chat logging still apply.

**With the Paper companion**, open **Messages → My card** to see your server number. Search for a player by name or number. Send a DM, invite a group, or use **+** to attach a photo, clip or voice note. Friends can read saved messages when they reconnect with their phone. Invitations have to be accepted before the group conversation opens.

**Share** sends a fixed place or starts a live pin for 15 minutes, 1 hour or 8 hours. Tap a friend's **Live pin** to follow them. Stop early from the conversation. A live pin ends on disconnect; a fixed pin stays in the chat.

**Feed** is visible to phone users on that server. Share text, photos or clips, like a post or leave a reply. Use a chat for private voice notes and locations. You can limit DMs to contacts, mute a conversation, block a player or report a message. [What can the server see?](data-and-recovery.md)

## Make it yours

![Theme and ringtone choices, a campfire wallpaper and the local music player.](images/your-phone-style.png)

Choose **Midnight**, **Lagoon**, **Sunset**, **Orchid** or **Slate** in **Settings → Themes & ringtones**. In **1.0.130**, open **Settings → Colors & tones** and drag the color strip for a custom shade. Tap a preset to go back. Set different sounds for calls and messages or put custom WAVs in `wolfphone/ringtones/`. Open **Music** beside the date to play Minecraft discs or your own OGG Vorbis tracks in `wolfphone/music/`.

## Find your way home

![A dropped map pin and the same target 43 blocks ahead with the phone lowered.](images/your-phone-route.png)

Tap the weather or **Your Phone** to check the biome, time, day and coordinates in **My world**. Use **Copy XYZ** or open **Map**. Pan, zoom and tap a spot on terrain you've loaded. Name it, pick a color, then **Save place**. Select it in **Places** to toggle the beam, arrow and distance. **Map pins** can also show your last death and markers from other mods.

**Stuck app?** Try **Reload**, then `/yourphone restart` if Minecraft is responsive. Restarting ends calls and unsent captures but keeps saved logins. For a crash or a move to a new profile, see [player backups and recovery](data-and-recovery.md#player-backups).
