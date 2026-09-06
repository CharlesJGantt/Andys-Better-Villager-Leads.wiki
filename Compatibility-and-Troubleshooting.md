# Compatibility and troubleshooting

Target: Minecraft Bedrock 26.30+, including 26.45, for local worlds, multiplayer, Realms, and BDS. Version 1.0.2 is the current release package; it corrects a load error that 1.0.0 reported for villagers, wandering traders, and zombie villagers, and matches vanilla's celebration-firework behavior after raids, pushing, and piston interactions. Both packs declare add-on product type; use a fresh Survival world with cheats/experiments off to verify achievement progress before relying on it. The RP declares PBR and keeps vanilla textures/models; Standard and Vibrant Visuals depend on client graphics support.

The five modified entity definitions are based on retail 26.30. Another BP overriding the same villagers/trader/zombie villagers can replace their transport support or lose its own changes depending on pack order. Definitions are not merged automatically. Later vanilla entity changes may require an add-on update.

## Cannot attach a lead

Enable the category in world settings, confirm both packs and the supported game version, allow entity initialization, and test without competing entity behavior packs. Ordinary zombies, husks, drowned, and other unspecified mobs intentionally remain unsupported.

## A passenger exits a vehicle

Keep its lead under the 10-block strong-pull threshold or detach after boarding. Use an empty seat and bring the mob into actual contact with the vehicle.

## Leads drop after disabling a setting

Disabling a category or convoy holding intentionally releases its affected links. Re-enable the option and attach again.

## Content Log shows a load error for villagers, traders, or zombie villagers

This was fixed in 1.0.2. Update to the current `.mcaddon`; no reconfiguration is needed afterward.

## Menu is unavailable

Only world owners/operators can use `/andy_leads:menu`. Missing commands suggest the script failed to register: check BP activation, stable API dependencies, Bedrock version, and Content Log. BDS uses direct console status/set/reset commands instead of forms.

## Mobs disappear, take damage, or lose leads at portals

Traders still despawn, zombies still burn and attack, and portals/curing/infection retain vanilla transformation behavior. Leads do not grant invulnerability, permanence, or custom cross-dimension preservation.

## Another player's villager will not trade with an empty hand

Empty-hand control interactions are protected while the entity belongs to another player's active convoy. Hold an emerald or another non-control item to trade.

Report reproducible problems with the exact Bedrock/add-on version, device, server type, active packs, and relevant Content Log text.
