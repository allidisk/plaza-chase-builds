# Plaza Chase: downloads

Plaza Chase is an online chase game for 2–8 friends. One player is the **Runner** and grabs a
10-second head start. Everyone else is a **Chaser** and has to tag them before the clock runs out.
The Runner sees every Chaser on the map. The Chasers only get a hot/cold distance meter and a
short "Spot" ping.

## Download

- **[Windows](https://github.com/allidisk/plaza-chase-builds/releases/latest/download/PlazaChase-windows.zip)** (64-bit)
- **[Linux](https://github.com/allidisk/plaza-chase-builds/releases/latest/download/PlazaChase-linux.tar.gz)** (x86_64)
- [All releases](https://github.com/allidisk/plaza-chase-builds/releases)

### Windows

1. Unzip it into a normal folder, such as Documents or Desktop. Avoid Program Files, because
   the game needs to be able to update itself.
2. Run `PlazaChase.exe`. Keep the two `.dll` files next to it.
3. The first time, Windows SmartScreen may warn about an unrecognized app. Click
   **More info → Run anyway**.

### Linux

```sh
mkdir -p ~/PlazaChase
tar -xzf PlazaChase-linux.tar.gz -C ~/PlazaChase
~/PlazaChase/PlazaChase.x86_64
```

Keep the two `.so` files next to the game. For Steam features, run the native Linux Steam client.

The game checks this page for a new version every time it starts and updates itself
automatically.

## Playing with friends

- **Over Steam (easiest):** have Steam open, click **Host on Steam**, then invite friends or send
  them the lobby code to paste into **Join**. Steam will show you as playing "Spacewar". That's
  expected: the game borrows Steam's public test app ID.
- **Direct IP:** click **Host (IP)**. Friends on the same network join with your local IP. Over
  the internet, use Tailscale or forward UDP port 7777.

Everyone needs the same version. The auto-updater takes care of that.

## Controls

WASD move · Mouse camera · Space jump · Shift / left click dash · Q / right click Spot (Chasers)
· Tab map · Esc pause. Gamepads work too.

## Credits

Art and sound by [Kenney](https://kenney.nl) (CC0). Fonts: Titan One and Fredoka (SIL OFL). Steam support by
[GodotSteam](https://godotsteam.com) (MIT). Made with [Godot Engine](https://godotengine.org) (MIT).
Full notices are in `THIRD_PARTY_NOTICES.txt` inside each download.
