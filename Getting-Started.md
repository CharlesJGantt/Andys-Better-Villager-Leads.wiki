# Getting started

Import `Andys_Better_Villager_Leads_1.0.2.mcaddon` on a supported desktop/mobile device and activate the included Behavior and Resource Packs. Use Bedrock 26.30+ (including 26.45) and leave cheats and every experiment off. Back up existing worlds before changing packs. Console players can join a Realm configured using a supported importing device.

Version 1.0.2 corrects an entity load error that the 1.0.0 build reported for villagers, wandering traders, and zombie villagers on every world start, and matches vanilla's celebration-firework behavior after raids, pushing, and piston interactions. Leads, convoys, and saved world settings are unchanged, so updating from 1.0.0 needs no reconfiguration.

Use a normal lead on a villager, baby villager, wandering trader, or zombie villager. Walk along a clear path. Tether to a fence using normal lead controls. Bring the entity into contact with an empty boat/minecart and keep the rope slack; pulling beyond 10 blocks can dismount it.

For a two-villager convoy, attach both villagers to yourself with two leads first. Keep holding a lead, crouch/sneak, and interact with the adult villager you want at the front. The other villager transfers to that front villager while the front remains attached to you: `player → front villager → follower`. Do not connect the villagers first; the later lead interaction can be interpreted as retrieval. Retrieve or cut an incorrectly ordered link and start again. A native transfer can include several mobs attached to you, so separate unrelated leashed mobs first.

Operators use `/andy_leads:menu`; every setting begins enabled. No custom transport or admin item is needed. Changes save immediately and are applied to loaded entities as they are processed.

BDS operators extract the inner BP/RP archives into server pack folders and activate their manifest IDs/versions in the world's pack lists. Leave `allow-cheats=false`. Use `andy_leads:status`, `andy_leads:set <setting> <true|false>`, and `andy_leads:reset` in the console. The console prints help instead of opening a menu. Settings persist even when changed with nobody online.

Achievement eligibility still needs verification in a fresh Survival world before it is advertised as confirmed.
