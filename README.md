# Crosshair Addons (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Crosshair Addons in the game](./docs/cover.webp)

![gliding](./docs/gliding.webp)

![worn](./docs/worn.webp)
<!-- /pictures -->

Small icons around the crosshair: an elytra while you wear one, how much firework boost is left,
a hitmarker when your arrow hits a player, and a mark on the player you aim at. For Minecraft
`26.4.1` with [Marrow](https://marrowmc.com), written in Blood. Client only.

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [Walksy/Crosshair-Addons](https://github.com/Walksy/Crosshair-Addons) (MIT, commit
> `791a4315702f7948caf64bb676c98c8a8942bf4a`). It is not made by, endorsed by, or affiliated with
> Walksy or Mojang Studios. It was written new in Blood after the behaviour of the upstream mod.

## Use

Install it. The config button in the mod list turns each icon on or off, moves it, and has the
two shield icons (off by default): the aimed player blocks, and you disabled a shield.

If another mod draws the attack indicator itself, turn "Move Attack Indicator" off.

## Not in this port

Icons that invert the background, the pixel editor for the icons, the drag-and-drop layout screen,
icon sizes and centering the crosshair. [`PARITY.md`](./PARITY.md) says why. The pictures can be
changed with a resource pack.

## Better than the original

- **Less work each frame.** Each icon is one sprite. The original's library builds new arrays and
  one quad for each lit pixel of each icon every frame, and a new 15x15 grid while boosting.

## Install

In the Marrow launcher, or `marrow add crosshairaddons`.

## Status

Tested with the Marrow test host and a short fuzz run. Its in-game test, [`tests/e2e/crosshairaddons.json`](./tests/e2e/crosshairaddons.json), passes in the real Minecraft 26.4.1.

```
marrow test .
```

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream design and pictures: MIT ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM),
  [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
