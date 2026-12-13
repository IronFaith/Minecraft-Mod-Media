# Your Phone · Mod integrations

[Player guide](README.md) · [Server setup](server-setup.md) · [Data and recovery](data-and-recovery.md)

Want a quest marker on the mini-map or a shortcut to your backpack screen? Your Phone 1.0.129 provides two **client-side Fabric entrypoints**. Neither needs a Paper mailbox or access to players' web accounts.

## Add a place or shortcut

Compile your client integration against the matching Your Phone client JAR and Fabric for Minecraft 26.2, using Java 25. The Fabric mod ID is `wolfphone-client`. Put the integration in your client source set. For optional support, keep classes that reference these interfaces separate from any common initializer that runs without Your Phone.

Add the entries you need to the `entrypoints` object in your own `fabric.mod.json`. Replace the example class names with yours. Keep your existing entries.

```json
{
  "entrypoints": {
    "wolfphone:places": ["example.trails.CampMarkers"],
    "wolfphone:shortcuts": ["example.trails.JournalShortcut"]
  }
}
```

| Entry | Implement | What to provide |
| --- | --- | --- |
| `wolfphone:places` | `com.wolfhouse.wolfphone.api.PlaceProvider` | `collect(Minecraft client, Consumer<Marker> sink)` supplies known locations with `sink.accept(new Marker(label, dimension, x, y, z, rgb))`. |
| `wolfphone:shortcuts` | `com.wolfhouse.wolfphone.api.PhoneShortcut` | `String label()` provides the button text. `void open(Minecraft client, Screen parent)` opens your screen after a tap in **My world**. |

**Map example:** A quest mod already knows the player discovered a campsite. It can offer a marker such as `new Marker("Trail camp", "minecraft:overworld", 120, 68, -32, 0x54EBCD)` while that quest is active. Use `PlaceProvider.Marker` if referencing the nested type outside the provider. Supply the correct dimension ID and a short nonblank label. The client keeps up to 128 extra markers across providers and displays up to 24 characters per label.

**Shortcut example:** Label a button “Quest journal”. Open your existing screen with the supplied parent so Back returns to the phone. Handle a `null` parent when the phone is lowered. A marker or shortcut does not grant permission to send messages or share locations.

Both callbacks run on the Minecraft client thread. Map refreshes are about two seconds apart while active, with a refresh on dimension change. Read cached state only. Avoid network calls, disk scans or chunk loads here.

## Check your integration

1. Open **Map → Map pins** and **Alt + K**. Check the marker in the right dimension, then end the quest and verify the marker disappears after a refresh.
2. Tap the weather on Home, scroll through **Mod shortcuts**, open your screen and return. Test raised and lowered modes.
3. If the integration is optional, launch your mod once without Your Phone. Its other features should still load.

For server-side kits or shop rewards use the [console command](server-setup.md#issue-phones). The mailbox database and internal messaging channel are not extension APIs.
