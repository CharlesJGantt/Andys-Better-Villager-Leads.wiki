# Features and configuration

Normal vanilla leads attach to the following categories, each independently configurable by world owners/operators:

| Setting | Default | Target |
|---|---|---|
| `adult_villagers` | true | Adult villagers, including legacy villagers |
| `baby_villagers` | true | Baby villagers; adult policy applies after growth |
| `wandering_traders` | true | Wandering traders |
| `zombie_villagers` | true | Adult/baby zombie villagers, including legacy entities |
| `convoys` | true | Living villagers holding other leashed entities |

The leash thresholds are 6 blocks for following, 10 for stronger spring pull, and 20 for breaking. Native dampened springs, fence knots, and vehicle boarding provide transport. Empty seats, collision, and terrain still matter. Excess rope tension can dismount a passenger. Custom teleport recovery, portal preservation, and guaranteed unsticking are not included.

To form `player → front villager → follower`, first attach both villagers directly to yourself with two leads. While still holding a lead, crouch/sneak and interact with the intended adult front villager. Bedrock transfers the other player-held villager to the front. Building the villager-to-villager link first invokes a different native retrieval interaction when you try to add the player link.

Operators open `/andy_leads:menu` and select a button to change one value. On BDS, run `andy_leads:set zombie_villagers false` as an example; use any setting above and true/false. Status lists saved values; reset enables all settings. Commands work with cheats off and reject unprivileged players, NPCs, and command blocks.

Disabling a type releases its leads. Disabling convoys releases villager-held links but leaves direct player leads available. Settings are persistent; unloaded actors adopt the new policy on load. Existing vanilla animal behavior is untouched.

Active player attachments and supported convoy controls are protected from other players' leads/shears/empty-hand transfers. Use an emerald to trade with a villager attached to someone else. Damage, fence destruction, and permanently claiming mobs are outside this protection. Unowned and fence-ended convoys are shared.
