# Parity with Crosshair Addons

Upstream: [Walksy/Crosshair-Addons](https://github.com/Walksy/Crosshair-Addons), commit
`791a4315702f7948caf64bb676c98c8a8942bf4a`, MIT. Its drawing, layout and shield tracking are in
[Walksy/WalksyLib](https://github.com/Walksy/WalksyLib) (commit `4fc94ee`, MIT), which was read
for the same behaviour.

## Features

| Upstream | Here |
|---|---|
| Elytra icon below the crosshair while an elytra is worn | Same place and picture |
| Rocket icon that empties with the boost, lifetime taken as 10 ticks a flight step plus 5.5 | Same formula. The rocket is one seen within 3 blocks while you glide, as a mod is not told what a rocket is attached to |
| Hitmarker when your arrow hits a player | Same, from the damage event (`WorldRead.client_damage_events`) instead of the arrow hit packet |
| Hitmarker on any hit on a player (option) | Shows when the hit does damage, not for a blocked one |
| Mark on the aimed entity, players by default, any list or all | Same. The list is typed with commas, and a part of a name does not match |
| Shield icon while the aimed player blocks (off by default) | Same, 5 ticks of use |
| Shield break animation when you disable a shield (off by default) | Same five pictures and speed; your axe swing at a blocking player, then the break sound within 6 blocks |
| Attack indicator moves below icons that cover it, by the gap | Same numbers. The mod hides Minecraft's crosshair indicator and draws it lower |
| Third person option | Same |
| Mod on/off | Same |

## Differences

| Upstream | Here | Why |
|---|---|---|
| "Environment Blend" inverts the icons against the background (on by default) | White icons | Marrow 0.3.15 has no inverting sprite. Comes with `SPRITE_BLEND_INVERT` after it. |
| "Center Crosshair" (off by default) | Not there | Needs `Ui.set_crosshair_offset`, after 0.3.15. |
| Pixel editor for each icon, with frames and colors | Not there; a resource pack can replace the pictures | The settings kit has no drawing field. |
| Drag and drop layout screen with sizes | Offsets as numbers, no sizes | No such screen in the settings kit. |
| For another player with the shield in the off hand, the game knows which hand they use | Eating, drawing a bow or a trident in the main hand does not count; other uses could | A client mod cannot tell which hand another player uses. |
| Moves an attack indicator drawn by any mod | Only Minecraft's own | A mod cannot move another mod's drawing. |
| The hitmarker list of the server opt-out plugin | No server switch | The mod does not talk to that plugin. |

## Better than the original

| What | Proof |
|---|---|
| One sprite for an icon each frame. Upstream's `PixelGridRenderer.render` scans the grid and builds two arrays and a quad per lit pixel each frame, and `ProgressPixelGridHud.crop` a new 15x15 grid while boosting. | tests compare one draw per icon; "working out places allocates nothing" |
