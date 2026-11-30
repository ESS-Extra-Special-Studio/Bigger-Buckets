# CurseForge page: Bigger Buckets

Text for the CurseForge project page, checked against v1.0.0 for Steam build 26658295.

## Project

- Name: Bigger Buckets
- Category: Gameplay
- Class: UE4SS Mods
- Game version: 1.0
- Licence: see LICENSE in the zip
- Relations: none. Does not need ESL:DragonWilds. UE4SS is handled by the CurseForge app.
- Logo: Desktop\Extra Special Studio\Dragonwilds\branding\logos\bigger-buckets\bigger-buckets-logo-plain-1024.png

## Short summary

The Compost Bucket, Large Compost Bucket and every watering can hold 3 times as much per fill. Configurable.

## Full description

Plain text with no Markdown symbols, so it pastes cleanly into the CurseForge editor. Make the section titles headings in the editor if you want them bigger. Paste everything between the rules.

---

Three plots per bucket is kinda wild. Bigger Buckets makes the Compost Bucket, the Large Compost Bucket and every watering can hold more per fill, so one trip to the composter or the water covers a whole bed.

Default is three times as much.

Compost Bucket: 150 becomes 450
Large Compost Bucket: 300 becomes 900
Wooden Watering Can: 200 becomes 600
Bronze Watering Can: 250 becomes 750
Steel Watering Can: 300 becomes 900
Adamant Watering Can: 350 becomes 1050
Rune Watering Can: 400 becomes 1200

Nothing else changes. Each container still pours at its normal rate, the tiers keep their order, and tooltips and fill bars show the bigger capacity. Plot counts per fill are approximate; the game does not show the per-plot amount.

Settings

Open BiggerBuckets\config.txt. compost_bucket and watering_cans each multiply how much that group holds. 1 is vanilla, the range is 1 to 20, and decimals work. Restart the game after editing. A missing or non-number value uses 3. A number outside 1 to 20 is clamped.

Multiplayer

Everyone in the world should use the same settings. Watering is applied by the host, so the host's copy most likely decides how much a fill holds. Each player's own copy decides what their tooltip and fill bar say.

Other mods

Stacks with pak mods that change capacity. Set the matching value to 1 in config.txt if you only want the other mod's numbers.

Install

The CurseForge app installs this into RSDragonwilds\Content\Paks\~mods\BiggerBuckets. Needs UE4SS for RuneScape: Dragonwilds.

Made by Extra Special Studio. Not affiliated with, endorsed by or sponsored by Jagex Ltd. RuneScape and RuneScape: Dragonwilds are trademarks of Jagex Ltd.

---
