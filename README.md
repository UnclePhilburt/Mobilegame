# Klyra

![Klyra](title.jpg)

Android test build 0.7.1

[**Download Android APK · 102.6 MB**](https://raw.githubusercontent.com/UnclePhilburt/Mobilegame/main/Klyra.apk) · [SHA-256](SHA256SUMS)

Open the APK on an ARM Android device running Android 7 or newer. Choose **Update** over Relay Drift v0.6 or v0.7. This single-player test build uses a development signing certificate.

![Haven orbital concourse](haven.jpg)

## Haven
You start in a safe orbital plaza. Walk up to Idris at the red Armory or Sora at the teal Infirmary and tap the bottom prompt. Each vendor sells one permanent upgrade. Your starting 50 credits buy either **25% more hand cannon damage** or **30 extra health**. Ten standard kills earn enough for the other upgrade. You can equip both.

All combat power comes from play. There are no paid boosts, premium credits or real-money purchases.

Tap **Earth** in the upper right or visit Vale at Transit beyond the fountain. Choose **Sun Engine** for combat, **Open valley** for exploration or **Last position** to resume. Use **MAP → Return to Haven** on Earth to come back. Settings and discovered locations carry over from 0.6.

![Fountain garden](garden.jpg)
![Armory](shop.jpg)
![Destinations](launch.jpg)

## Sun Engine
You land at the Threshold. Use **MAP → Sun Engine** to return.

1. Follow the gold rings into Chime Court. Shoot the hovering **Stitch** first to cut off repairs. **Kites** fire twice. **Razors** close in and jump.
2. Use **ARC** (Q) to stun up to four linked enemies. Shoot a **Needle** in the glowing eye to stop its shot. Use **DASH** (E or Shift) with the stick to escape a **Kiln** blast. Dash goes forward if the stick is centered.
3. Break both **Bastion** guards with Arc or eye shots. Go through the lifting seal and fight **the Regent**. Dodge its marked blast, then slip between the projectiles. The volleys get wider and faster at half health.
4. Victory permanently cuts Arc recharge from eight seconds to five. **MAP → Rematch** resets the court, gate and boss while you keep the upgrade.

Health recovers after four seconds without damage. Ordinary patrols return when you relaunch. The gate saves when both guards fall. This build is single-player. No waves, timer or multiplayer matchmaking.

![Threshold](entry.jpg)
![Chime Court](gate.jpg)
![The Regent](boss.jpg)

## Explore
Open MAP and track **07 Breakwater** for the market, lanterns and well. Track **08 Cinder Works** for the refinery, crane and open machine hall. Walk within 12 metres to unlock fast travel. From the Open valley landing, head south to the junction. Continue south to town or head east for the factory. The houses are closed and the stalls are scenery.

![Breakwater market](plaza.jpg)
![Cinder Works service yard](yard.jpg)
![Lattice crane](crane.jpg)
![Turbine hall](shed.jpg)

## Performance
Tap **Balanced** next to aim speed in MAP to cycle through **Smooth**, **Ultra** and **Balanced**. Smooth reduces rendering resolution and disables multisampling. Ultra requests native rendering and 8× MSAA. The selection saves locally.

The HUD reports FPS and the slowest frame in milliseconds during each sampling window. Lower peak times mean fewer long frames. At a steady 60 FPS each frame takes about 16.7 ms. Test the same walking route on each setting to compare.

## Controls
- Push the left stick to move and reach its outer edge to sprint. Drag on the right to look.
- Tap the arrow to jump. Use ADS to aim, hold FIRE to shoot and tap the ammo indicator to reload.
- Swim across Mirror Lake or battle patrols in the valley. There are no waves or timers.

![Lake from the eastern slope](shore.jpg)
![Mountain range](valley.jpg)
![Gloves during a cylinder change](reload.jpg)

The lake now follows the terrain triangles and uses a baked shoreline reflection. Moving objects are absent from the reflection. Built with [Godot](https://godotengine.org/license/) and Blender. See [credits](CREDITS.md) for the CC0 environment assets.
