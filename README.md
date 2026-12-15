# Skipjack

Skipjack for Paper: press jump in a boat to hop a block or an ice ridge, and drive at water speed on land. Vanilla clients, no mods.

**Status:** 0.1.0. Unit-tested, and run with bots on a copy of a real server on Paper 26.2 and 26.3 build 249 (2026-11-14): the hop and its cooldown work, and a boat on land goes 8 blocks a second. It hasn't been tried in a real game client, so the hop height may still need tuning with `hop-velocity`.

- Requires Paper 26.1 or newer and Java 25.

## What it does

Press jump while driving a boat and the boat hops. It works in boats, chest boats, bamboo rafts and chest rafts. The hop only adds upward speed. Sideways speed stays exactly as it was, and nothing about damage changes.

A boat can hop when it's touching water or ice: water (source or flowing), ice, packed ice, blue ice or frosted ice at its base or just under it. Waterlogged blocks and water plants count as water. With `hop-from-land` on (the default), it can also hop from solid ground, so it can hop up a shore onto land and back into the water. On land it keeps going at about its water speed while the driver holds forward, set by `land-speed`.

A few rules keep it from becoming a way to climb:

- **Cooldown.** 1.2 seconds between hops by default.
- **Landing.** After a hop, the boat can't hop again until it lands, on water or ice, or on ground with `hop-from-land`, even once the cooldown is over.
- **Climb limit.** Hops in a row can't take a boat more than 1.5 blocks above where the first one started, so stacked ice or a waterfall can't be hopped up. The count starts over after 10 seconds without a hop, or when the boat settles back near where it started.

Only the driver (the first passenger) can hop by default. Jump is read from the server's player input event, which a vanilla client sends, so no client mod is needed and there is no per-move listener.

## Install

Download `Skipjack-0.1.0.jar` from [Releases](https://github.com/ExtantApe/Skipjack/releases), put it in your server's `plugins/` folder and restart. It needs Paper 26.1 or newer and Java 25.

## Commands

None. Players hop by pressing jump in a boat.

## Settings

In `plugins/Skipjack/config.yml`. Values outside the safe range are moved to the nearest limit, and a warning goes to the console.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `cooldown-seconds` | 1.2 | 0.2 to 10 | Wait between hops |
| `hop-velocity` | 0.32 | 0.1 to 0.6 | Upward speed in blocks per tick. 0.32 should clear about one block |
| `any-passenger` | false | true or false | Let any passenger hop, not only the driver |
| `hop-from-land` | true | true or false | Let a boat on solid ground hop too, up a shore and back in |
| `land-speed` | water | water, vanilla, or 0 to 20 | Blocks a second a driven boat goes on land. water is 8, about its top speed on water; vanilla or 0 leaves the game's slow land speed. Reversing is half |
| `disabled-worlds` | none | list of world names | Worlds where boats can't hop |

There is no reload command yet. Restart the server after changing the config.

## Permission

`skipjack.hop`, on for everyone by default. Take it away to stop a player hopping.

## Building

You need Java 25.

```
JAVA_HOME=/opt/homebrew/opt/openjdk@25 ./gradlew build
```

The jar is `build/libs/Skipjack-0.1.0.jar`.

## License

GPL 3.0 only (GPL-3.0-only). Copyright (C) 2026 EXTANT APE. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Releases before this change were MIT and stay MIT.

### What this means for you

A plain summary, not the license itself. The LICENSE file is what counts.

- **Players and server owners:** use it for anything, free, including on a public or paid server. Running it for other people doesn't mean you have to share anything.
- **If you change it for yourself:** go ahead. Changes you keep to yourself stay yours.
- **If you share or sell a copy, changed or not:** give everyone who gets it the full source code under GPL 3.0, and keep the copyright and license notices.
- **If you build it into your own plugin and share that:** your whole plugin has to be GPL 3.0 too.
- **Businesses:** you can use it freely, but you can't ship a closed version.
