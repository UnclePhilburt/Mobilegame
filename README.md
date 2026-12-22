# Relay Drift · Breakwater v0.6.0

[**Download Android APK · 97 MB**](https://raw.githubusercontent.com/UnclePhilburt/Mobilegame/main/RelayDrift.apk) · [SHA-256](SHA256SUMS)

Open the APK on an ARM Android device running Android 7 or newer. Choose **Update** over v0.5. This single-player test build uses a development signing certificate.

## Explore
Open MAP and track **07 Breakwater** for the market, lanterns and well. Track **08 Cinder Works** for the refinery, crane and open machine hall. Walk within 12 metres to unlock fast travel. From the starting trail, head south to the junction. Continue south to town or head east for the factory. The houses are closed and the stalls are scenery.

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
- Swim across Mirror Lake or practice on the original twelve patrol drones. There are no waves or timers.

![Lake from the eastern slope](shore.jpg)
![Mountain range](valley.jpg)
![Gloves during a cylinder change](reload.jpg)

The lake now follows the terrain triangles and uses a baked shoreline reflection. Moving objects are absent from the reflection. Built with [Godot](https://godotengine.org/license/) and Blender. See [credits](CREDITS.md) for the CC0 environment assets.
