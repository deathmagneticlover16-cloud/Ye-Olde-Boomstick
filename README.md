# Ye Olde Boomstick

A Forge 1.20.1 musket and rifle mod focused on readable, semi-arcade battlefield combat.

## Gameplay

- Right click with an armed firearm to fire after its ignition cue and a subtle recoil shake.
- Hold right click with an empty firearm to reload. The musket takes 15 seconds and the rifle takes 45 seconds. The vanilla horse-jump meter replaces the XP bar and changes through five red-to-green stages. Releasing or unequipping pauses at the beginning of the current stage and stops the sound. Reloading consumes no ammunition.
- A completed reload enters the armed stage and plays an audible confirmation. The musket stays armed until the next right click fires it.
- Musket balls deal 24 damage, travel at seven blocks per tick, and use 10 inaccuracy. Recruits below five armor are guaranteed to take lethal damage from a standard full-health hit.
- Rifles use 1 inaccuracy and deal 30 damage, enough to kill a full-health target in full iron armor while leaving stronger armor meaningful.
- Musket balls play one of eleven positional whizz sounds when passing within four blocks of a player. Each projectile can whizz once per listener.
- Block impacts are non-destructive but throw seven particles from the struck block and play a short, pitched version of that block's break sound.
- The musket bayonet gives 6 total melee damage. The rifle has no melee modifier and punches for the standard 1 damage.
- Custom translucent drifting smoke grows denser with nearby volleys. Five short-lived sparks appear at the muzzle.
- Close and distant reports crossfade over the first 40 blocks. At and beyond that threshold, only the distant report remains, with 50% more gain than the previous mix.
- Close and distant reports each randomly select from four mono recordings and vary by up to 15% in pitch. Recruit volleys spread across at most three ticks, while reports still play immediately without a client queue.

## Recruits compatibility

Players hold an armed main-hand firearm in the true two-handed charged-crossbow pose. Moving it to the offhand shoulders it and disables firing or reloading; taking a previously shouldered firearm from a Recruit no longer leaves the player's main-hand weapon shouldered. Armed muskets and rifles use their cocked loaded models while aiming; fired and shoulder states use their matching supplied models. Recruits switch to either firearm for an existing target or strategic-fire position, reload without ammunition, use the weapon's own melee damage within two blocks while empty, and shoulder it after 2.5 seconds without an action.

Recruits is an optional dependency. Ye Olde Boomstick also runs on its own.

## Development

Use Java 17 and run:

```sh
./gradlew build
```

The built mod is written to `build/libs/`.
