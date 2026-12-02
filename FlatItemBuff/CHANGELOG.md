**1.29.1**

```
- Fixed broken IL in RoR2 v1.5.1, specifically Warped Echo, Aegis and N'kuhana's Opinion changes.
```

**1.29.0**

Updated to work with Hallowed Concepts.
Most basic errors have been cleared and changes have been briefly tested to confirm they work.
Don't hesitate to contact me if there's still issues.

```
- N'Kuhana's Opinion:
- Fixed some configuration names and descriptions.
- Health Regen also grants soul charge. (HC Vanilla change that has been carried over.)

- Happiest Mask Rework:
- Minions spawned by Ghost Clones now also inherit the effect, less drone factories from Operator.
- This also means they'll now benefit from the damage increase for being a Ghost Clone.

- Old War Stealthkit:
- Cooldown can be cleared by using a Blast Shower. (HC Vanilla change that has been carried over.)
```

**1.28.0**

```
- Added a buff to N'Kuhana's Opinion
```

**1.27.0**

Small fix to various launch errors from Patch 1.4.1.
Please do contact me if there's anything to fix.

```
- Bison Steak Rework:
- Stacks are capped at 1 (+1 per stack) and kills refresh the duration.
- To compensate the health regen is now 2HP/s instead of 1HP/s.
^ With a Hearty Stew and a Forgive Me Please this could easily create insane amounts of damage, dialing the buff stacking back but making it a bit stronger by base.

- Warped Echo Buff:
- Fixed launch errors.

- Death Mark Buff:
- Fixed launch errors.

- Infusion Buff:
- Adjusted the soft cap so that it takes a bit longer to reach the hard limit.
^ If my math is correct I don't think it was realistically possible to reach twice the soft cap's value.
^ May expose the strength of the cap as a config setting in the future.

- Symbiotic Scorpion Rework:
- Fixed launch errors.

- Defense Nucleus Shared:
- Added item display for Box of Dynamite.

- Lost Seer's Lenses Rework:
- Added "Void Kill Immune Targets" configuration, allows the item to inflict void deaths even on targets immune to void deaths, added so end users can prevent future softlocks. (Default: true)

- Seared Steak Rework:
- Bison Steak Rework changes were applied the same here.

- Added a buff for Box of Dynamite.
```

**1.26.6**

```
- Wax Quail Buff:
- IL code is no longer atrocious and generally less prone to conflicting with mods that modify EntityStates.GenericCharacterMain.ProcessJump.
- Added "Boost Natural Air Jumps" configuration, allows Wax Quail to boost natural air jumps such as Mercenary's. (Default: false)
```

**1.26.5**

```
- Leeching Seed Buff:
- No longer activates if the hit does 0 or less damage.

- Growth Nectar Buff:
- Buff should be removed when all stacks of the item are lost.

- Happiest Mask Rework:
- No longer spawns ghosts in Bazaar and Computational Exchange.

- Lost Seer's Lenses Rework:
- Fixed original effect working from Deus Ex Machina's sure hit effect.

- Fixed a few item effects not being affected by Deus Ex Machina's sure hit effect.
```

**1.26.4**

```
- Defense Nucleus Shared:
- Spare Drone Parts displays should (finally) work again.
```

**1.26.3**

```
- Descriptions are now updated later in loading and no longer have logging info.
^ Should allow description changes to have priority over others, especially mods that correct vanilla item descriptions.

- Topaz Brooch Buff:
- Changed "Base Flat Barrier" default configuration. (8 -> 12)
- Changed "Base Percent Barrier" default configuration. (0.02 -> 0.01)
- Changed "Stack Percent Barrier" default configuration. (0.02 -> 0.01)

- Growth Nectar Buff:
- Fixed stacks past the first having no effect.

- Lost Seer's Lenses Rework:
- No longer causes void deaths to targets that are immune to void deaths, to prevent a potential softlock.
^ Still functions against said targets but now their bodies won't be instantly deleted.
```

**1.26.2**

```
- Warped Echo Buff:
- Fixed Pots and other non-master bodies from refusing to take damage and red texting your logs.
```

**1.26.1**

```
- Defense Nucleus Buff:
- Actually uses the new default configurations

- Seared Steak Rework:
- Fixed the regen buff being applied incorrectly.
```

**1.26.0**

Update to get it working with Alloyed Collective.
Basic testing has been done to confirm fixes, if there's any issues please contact me.

```
- Aegis Buff:
- Changed "Stack Overheal" default configuration. (0 -> 0.2)
- Changed "Base Max Barrier" default configuration. (1 -> 0.5)
- Changed "Stack Max Barrier" default configuration. (1 -> 0.5)
^ Has been tuned to better suit those that have "Tweak Barrier Decay" disabled, as that's the default configuration.

- Happiest Mask Rework:
- Changed "Stack Damage" default configuration. (2 -> 3)

- Defense Nucleus Buff:
- Changed "Base Armor" default configuration. (50 -> 30)
- Changed "Stack Armor" default configuration. (35 -> 30)
^ Small nerfs since Drones were made more durable.

- Seared Steak:
- Added a buff and rework similar to Bison Steak.
```

**1.25.1**

```
- Titanic Knurl Rework B:
- Changed "Laser Base Damage" default configuration. (0.5 -> 0.625)
- Changed "Base Duration" default configuration. (3.0 -> 4.0)
^ Laser itself felt too short by base and weak (like 1/3 of Laser of the Father's dps weak).
- Added some random spread to the extra shots.
- Laser begins a bit sooner when activated.
- Laser will fire from the user's head, if one cannot be found it will revert to their AimRay instead.
```

**1.25.0**

Fixes for SoTS Optimized Update, plus some extras.
Some audio cues and Spare Drone Part displays are borked at the moment.
I may have missed some things so please report errors.

```
- Added "FlatItemBuff_" to the start of config names for Gale users. Welcome back Config Update Mod.

- Voidsent Flame:
- Fixed for update.

- Defense Nucleus:
- Gives allied minions 50 (+35 per stack) armor.
- Changed "Stack Health" default configuration. (10 -> 0)

- Defense Nucleus Rework:
- Changed "Summon Count" default configuration. (3 -> 4)

- Titanic Knurl Rework:
- Changed "Base Cooldown" default configuration. (6 -> 8)
- Changed "Stack Cooldown" default configuration. (0.25 -> 0.15)
^ May have been a bit potent in more vanilla setups. It's designed to help start proc and on kill chains, so removing or reducing the proc coefficient isn't ideal.

- Added a second rework to Titanic Knurl called "Titanic Knurl Rework B".
^ A more active alternative to the first rework that's based on the Stone Titan's laser ability.

- Newly Hatched Zoea Rework:
- Added "Fire Delay" configuration, controls the time between each missile fired. (Default: 0.2)
```

**1.24.11**

Quick fix for Roadmap Update 3.
If other parts are broken be sure to contact me.

```
- Bison Steak:
- Fixed for update.

- Wax Quail:
- Fixed for update.

- Voidsent Flame:
- Fixed for update.
```

**1.24.10**

```
- Death Mark:
- Fixed for update.
```

**1.24.9**

Quick update for Roadmap Update 2, mainly boot up errors for changed items have been addressed for now.
If other parts are broken be sure to contact me.

```
- Growth Nectar:
- Fixed for update.
- Changed "Base Boost" and "Stack Boost" default configurations. (0.06 -> 0.04)

- Sonorous Whispers Rework:
- Fixed for update.
```

**1.24.8**

```
- Warped Echo Buff:
- Removed debug logging.

- Fixed some buffs/debuffs counting towards Growth Nectar when they shouldn't.
```

**1.24.7**

```
- Warped Echo:
- Added "Health Display" configuration, allows you to disable the displayed echo damage you'll take. (Default: True)
- Displayed echo damage now accounts for the Barrier stat.
- Displayed echo damage now accounts for the Armor stat, if configured to be affected by it.
- Fixed a bug with displayed echo damage not being subtracted correctly.
- Delayed Damage buff stacks again, so you can see how many times you're being hit.
- Changed "Base Armor" and "Stack Armor" default configurations. (8 -> 6)

- Infusion:
- Added "Buff Icon" configuration, shows a buff to display how many levels infusion is giving. (Default: True)
- Added "Buff Count Nectar" configuration, allows the above buff to count towards Growth Nectar. (Default: True)

- Lepton Daisy:
- Added "Use Base Radius" configuration, makes the healing nova use the base radius of holdouts instead of their current radius. (Default: False)
```

**1.24.6**

```
- Symbiotic Scorpion Rework:
- Made IL 1% more compatible.
```

**1.24.5**

```
- Fixed some on hit effects from this mod being called twice.

- Pocket ICBM:
- Added "Proc Coefficient" configuration. (Default: 1)
```

**1.24.4**

```
- Fixed AssistManager compatability.

- Warped Echo:
- Added "Use Old VFX" configuration, allows toggling the old VFX from before v1.3.6 of RoR2. (Default: False)
```

**1.24.3**

```
- Warped Echo Buff:
- Added an additional measure for one shot protection.
- Changed "Base Armor" default configuration. (6 -> 8)
- Changed "Stack Armor" default configuration. (6 -> 8)

- Breaching Fin Rework:
- Changed "Base Force" default configuration. (20 -> 24)
- Changed "Stack Force" default configuration. (2 -> 3)

- Unstable Transmitter Rework:
- Properly renamed to rework in the configs. It was "reowrk" on accident.
```

**1.24.2**

Also know as: "The Poorly Timed - nah I'm joking. Still though less than a week since I changed it.
Most things were fixed up to boot to the title, but I'm only listing the ones that were modified in v1.3.6.
Some damage interactions may not work as expected due to changes in the update.

```
- Elusive Antlers:
- Fixed for v1.3.6.
- Renamed in description and configs.

- Breaching Fin:
- Fixed for v1.3.6.
- Moved to Uncommon Items in the description and configs.
- Now classed as a rework.
- Base config values have been increased to better match its new tier.
- Changed "Base Damage" default configuration. (1 -> 1.5)
- Changed "Stack Damage" default configuration. (1 -> 0.3)
- Changed "Cooldown" default configuration. (5 -> 10)
- Only activates on damage from skills.

- Roll of Pennies Rework:
- Added a VFX when above a certain number of buff stacks.

- Warped Echo Buff:
- Fixed for v1.3.6.
- Added configs for ignore Block and Armor damage flags to taken and delayed damage.
- If damage triggered OSP the delayed damage from that instance will be Non-Lethal.
- Set the Proc Coefficient of delayed damage to 0.

- Unstable Transmitter Rework:
- Fixed for v1.3.6.
- Properly renamed to rework in the configs.

- Growth Nectar:
- Fixed for v1.3.6.
- Changed "Base Boost" default configuration. (0.04 -> 0.06)
- Changed "Stack Boost" default configuration. (0.04 -> 0.06)
- Removed "Visual Cap" configuration, it now uses the visuals from the v1.3.6 version.
```


**1.24.1**

Also know as: "The Poorly Timed Warped Echo Update"

```
- Warped Echo Buff:
- Fixed changes causing Pots to become fucking invincible.
```

**1.24.0**

Also know as: "The Poorly Timed Warped Echo Update"

```
- Added a buff to Warped Echo.

- Added a buff to Red Whip.
- Added a buff to Rose Buckler.

- Added a buff to Growth Nectar.

- Unstable Transmitter Rework:
- Strike Drone is marked as an ally for RiskyMod.
- Has a minion leash, like all other npc allies.
```

**1.23.6**

```
- Chronobauble Buff:
- Changed how debuff visuals are handled to hopefully fix an issue.
```

**1.23.5**

<details><summary>Notes</summary>Small update to fix some problems I noticed while playing, haven't played RoR2 in a while.</details>

```
- Partially updated for v1.3.5.

- Unstable Transmitter Rework:
- Fixed for v1.3.5

- Sonorous Whispers Rework:
- Now spawns on the Monster Team instead of Neutral as it caused many problems.
- Removed the increased damage it does to non-player teams.
- Defeating the boss now causes a large explosion that hurts the teams that are hostile to the player team.
```

**1.23.4**

```
- Lost Seer's Lenses Rework:
- Fixed chance not being affected by luck.
```

**1.23.3**

```
- Sonorous Whispers Rework:
- Actually fixed monster selection, whoops.
```

**1.23.2**

```
- Sonorous Whispers Rework:
- Added "Reward Limit" configuration, limits the amount of item rewards the monster can drop. Also caps other stacking effects when reaching this limit. (Default: 200)
- Added "Base Gold" and "Stack Gold" configurations, makes the monster give scaling gold upon defeat, I mean it is made of gold. (Default: 200, 100)
- Fixed "Base Rewards" and "Stack Rewards" configurations having no affect on item reward amounts.
- Now uses the Run's RNG when selecting the monster to spawn.
- Changed how the monster is selected to reduce repetition.
```

**1.23.1**

```
- Sonorous Whispers Rework:
- Fixed up item tags.

- Symbiotic Scorpion Rework:
- AI Blacklisted for real this time, this time.
```

**1.23.0**

```
- Configs:
- Seperated item configs for each tier, it was getting difficult to look through.

- Artifact of Spite:
- Changes moved to a new mod.

- Added a rework to Sonorous Whispers.

- Leeching Seed Rework:
- Healing from the Leech debuff is now scaled from the attacker's expected damage stat at level rather than their damage stat.
^ Just means having damage stat increases from items will actually increase the healing, for example Shaped Glass will now increase the healing previously it did not.

- Lepton Daisy:
- Removed the hyperbolic stacking calculations and made it linear.
^ Felt needlessly complicated, plus it's okay for some items to reach hard limits.
- Changed "Stack Healing" default configuration. (10 -> 5)

- Unstable Transmitter Rework:
- Added configuration "Respawn Minion", setting it to false makes the Strike Drone not respawn until the user respawns, like how Spare Drone Parts and Col. Droneman work. (Default: False)
- Finally wrote a nicer note about it in the README.
```

**1.22.5**

```
- Antler Shield Rework:
- Changed "Stack Armor" default configuration. (7.5 -> 5)
^ 7.5 armor is almost the same effective amount of health from a Personal Shield Generator.

- Death Mark Buff:
- Fixed config category name.
- Changed "Base Duration" default configuration. (7 -> 6)
- Changed "Stack Duration" default configuration. (7 -> 4)
- Duration is now scaled by proc coefficient, and can no longer proc on yourself.

- Old War Stealthkit Buff:
- Removed "Cancel Combat" configuration.
^ Never felt that impactful and this is designed to allow you to escape combat situations anyway.
- Added a stunning area of effect similar to Bandit's Smoke Bomb when activating.
- Description now mentions that it cleanses damage over time.

- Symbiotic Scorpion Rework:
- AI Blacklisted for real this time.
```

**1.22.4**

<details><summary>Notes</summary>Death Mark Rework has been changed completely and the fix to expired pings has been moved to a seperate mod. Most changes made are balancing related with a focus on being more consistent with the game, doing all this as the idea of the mod being complete is within sight, but still a while away.</details>

```
- Knockback Fin:
- Fixed certain flying enemies not going on cooldown once they have stable velocity, such as Flying Pests and Alloy Vultures.
- Made velocity based damage more consistent and the damage cap much more realistic to achieve.

- Death Mark Rework:
- Scrapped since the ping system can be quite frustrating at times.
- Changed to be closer to how Death Mark works but less binary and can be tweaked to work better with modded setups.
- Is now classed as a buff instead of a rework.

- Ignition Tank Rework:
- Added a configuration to make the proc requirement chance based like it was originally. (Default: 0, Originally: 10)

- Leeching Seed Rework:
- Added a configuration to make the healing from DoTs scale with the tick rate of said DoT. (It was doing this already by default)
- Changed "Base DoT Healing" default configuration. (4 -> 1)
- Changed "Stack DoT Healing" default configuration. (4 -> 1)
^ A tick rate of 4 is used as the baseline for DoT scaling so the healing amount is unchanged with these values.
- Changed "Leech Base Damage" default configuration. (0.5 -> 2.5) (Unchanged technically)
- Replaced "Leech Stack Duration" with "Leech Stack Damage" configuration.
^ This is done to be consistent with how other items increase their DoT damage.
- Healing from the Leech debuff is now scaled from the attacker's damage stat rather than with time.
- Changed "Leech Life Steal" default configuration. (0.1 -> 1)
- Removed "Leech Minimum Life Steal", now always in effect at a value of 1.

- Unstable Transmitter Rework:
- Changed "Cap Cooldown" default configuration. (2 -> 1) (I thought this would be annoying to hear constantly but it's not.)
- Changed "Base Radius" default configuration. (15 -> 16)

- Symbiotic Scorpion Rework:
- Changed "Slayer DoT Base Damage" default configuration. (1 -> 2)
^ Originally at 1 for balance reasons, but decided to set it to 2 so it's consistent with actual Slayer damage.
- Changed "Venom Base Damage" default configuration. (8 -> 6)
- Changed "Venom Stack Damage" default configuration. (8 -> 6)
- Removed Monster specific interaction, is now AI Blacklisted by default.

- Titanic Knurl Rework:
- Changed "Stack Cooldown" default configuration. (0.15 -> 0.25)
```

**1.22.3**

```
- Defense Nucleus Shared:
- Summon projectiles will only impact against the world now.

- Defense Nucleus Rework:
- Configuration "Summon Count" is now capped at 8 instead of 6 because I said so.
```

**1.22.2**

```
- Added compatability with Moffein-AssistManager, the following changes are supported:
- Bison Steak Rework
- Topaz Brooch
- Hunters Harpoon
- Infusion
- Defense Nucleus Buff (Disabled by default)

- Bison Steak Buff:
- Item description now states that the health amount increases with level to avoid confusion.

- Knockback Fin:
- Renamed "Distance Damage" configuration to "Velocity Damage" to properly reflect what it does.
- Removed "Add Fall Damage" configuration, replaced with "Credit Fall Damage", simply credits fall damage the target takes while launched instead of adding it to the impact.
- This means "Credit Fall Damage" will work even while Impact damage is disabled.
- Will no longer proc when hitting yourself.

- Topaz Brooch Buff:
- Changed "Base Flat Barrier" default configuration. (15 -> 8)
- Changed "Stack Flat Barrier" default configuration. (15 -> 0)
- Changed "Base Percent Barrier" default configuration. (0.005 -> 0.02)
- Changed "Stack Percent Barrier" default configuration. (0.005 -> 0.02)

- Leeching Seed Buff:
- Changed "Proc Healing" and "Base Healing" default configurations. (0.75 -> 1)
```

**1.22.1**

```
- Knockback Fin:
- specified in the config description of "Base Radius" that it disables the Impact damage when set to 0.
- Fixed the knockback only working once when the Impact damage was disabled.

- Unstable Transmitter Rework:
- Allies now get 1s of invincibility upon teleporting.
- Added configurations "Teleport Radius" and "Telefrag Radius" to control the range of ally teleports.
- Added configuration "Ally Owns Damage", allows the explosion to be owned by the ally that teleported instead of the item holder.
- Added configuration "Proc Coefficient", controls the Proc Coefficient of the blast.
- Added configuration "Proc Bands", controls if the blast can proc bands or not.
```

**1.22.0**

```
- Antler Shield Rework:
- Properly marked as a rework in the config.

- Knockback Fin:
- Damage now scales from the target's velocity so it makes more sense with higher stacks against airborne targets.
- Now counts as a debuff only while launched, the cooldown afterwards is not a debuff.
- Added an experimental option that moves all the target's fall damage to the impact damage, added configuration "Add Fall Damage" to enable this behaviour.

- Added a rework for Unstable Transmitter.

- Squid Polyp Buff:
- Fixed Squids not spawning from interacting with Chests, has been broken since Devotion Update.

- Aegis Buff:
- Changed "Base Overheal" default configuration. (0.5 -> 1)
- Changed "Stack Overheal" default configuration. (0.5 -> 0)
- Changed "Base Max Barrier" default configuration. (0.25 -> 1)
- Changed "Stack Max Barrier" default configuration. (0.25 -> 1)
```

**1.21.1**

```
- Knockback Fin:
- Added "Flying Force Mult" configuration, a knockback multiplier against flying enemies.
- Removed "Small Force Mult", "Medium Force Mult" and "Large Force Mult" configurations as I misunderstood how the original effect was coded.
```

**1.21.0**

```
- Updated to work with Seekers of the Storm, still needs more thorough testing.
- Fully uses R2API ContentManagement instead of partially.

- Roll of Pennies Rework:
- Changed "Stack Armor" default configuration. (1 -> 0)
- Changed "Stack Armor Duration" default configuration. (1 -> 2)

- Added changes for Antler Shield.

- Added changes for Knockback Fin.

- Infusion Rework:
- Added checks to prevent gaining level up effects from spawning in with or losing stacks of the item.

- Happiest Mask Rework:
- Changed "Stack Damage" default configuration. (1.5 -> 2)
```

**1.20.4**

```
- Symbiotic Scorpion Rework:
- Fixed an error caused by DoTs inflicted by non-character bodies.
```

**1.20.3**

```
- Defense Nucleus Buff:
- Item is not longer copied by Turrets.

- Defense Nucleus Rework:
- Item is not longer copied by Turrets.
```

**1.20.2**

```
- Newly Hatched Zoea Rework:
- Changed when in the code corruption changes are made to better prevent other mods ignoring changes made.

- Leeching Seed Rework:
- Changed the description to state "Damage over time" instead of "Status damage" for consistency.

- Defense Nucleus Buff:
- Removed "Cooldown" configuration, pretty sure it wasn't being used in the first place.
- The cooldown for summoning Constructs is now 0.5s but goes up to 7s if it suspects you'll cap out.

- Defense Nucleus Rework:
- Changed "Shield Stack Duration" default configuration. (1 -> 2)

- Updated dependancies.
```

**1.20.1**

```
- Ignition Tank Rework:
- Hits are now tracked per enemy.

- Defense Nucleus Buff:
- Improved in-game description slightly.

- Defense Nucleus Rework:
- Fixed the shield not deploying.
- Improved in-game description slightly.
```

**1.20.0**

```
- Added basic error handling for IL changes, be warned if something does break it'll be much less obvious now, but should be easier to debug.

- General Config:
- Added "Tweak Barrier Decay" configuration, adjusts base barrier decay to use Max Health+Shield instead of Max Barrier, this is primarily for Aegis changes.

- Bison Steak:
- Changed "Base HP" default configuration. (20 -> 10)
- Changed "Level HP" default configuration. (2 -> 3)
- Default values have been changed to scale the same as player health.
- Removed "Base Regen Duration" configuration.
- Removed "Stack Regen Duration" configuration.

- Added a rework for Bison Steak that's based on its Fresh Meat version.

- Roll of Pennies Rework:
- Changed "Base Gold" default configuration. (5 -> 3)
- Changed "Stack Armor" default configuration. (0 -> 1)
- Changed "Base Armor Duration" default configuration. (1 -> 2)

- Hunter's Harpoon Buff:
- Buff doesn't have a fading effect, is now a full buff for the entire duration.
- Buff doesn't increase skill cooldown rate, instead it reduces skill cooldown by a flat amount of seconds on kill.
- Changed "Base Duration" default configuration. (1.5 -> 1)
- Changed "Stack Duration" default configuration. (0.75 -> 1)
- Changed "Movement Speed Bonus" default configuration. (0.25 -> 1.25)
- Changed "Cooldown Primary" default configuration. (true -> false)
- Removed "Cooldown Rate Bonus" configuration.
- Added "Cooldown Reduction" configuration. Default: (1)
- Added "Extend Duration" configuration. Default: (true)

- Lepton Daisy Buff:
- Changed "Base Healing" default configuration. (0.15 -> 0.1)

- Old War Stealthkit Buff:
- Stealth is now given as 5 stacks that expire one after another, similar to Hunter's Harpoon.
- Combat and Danger cancels are now only applied while you have 5 stacks of Stealth or more.
- Removed configuration "Cancel Duration" as a result of the above changes.
- Added configuration "Stealth Movement Speed", controls the movement speed bonus from being Stealthed. Default: (0.4)
- Added configuration "Stealth Armor", controls how much armor each stack of Stealth gives. Default: (20)

- Squid Polyp Buff:
- Squid Turret base damage increased from 4 to 5, matching drone damage scaling.
- The knockback on Squid Turret shots now scales down with attack speed, should stop them from pushing everything away at higher stacks.
- Added "Stack Health" configuration, controls how much extra health Squid Turrets get per stack. Default: (2)
- Added "Base Duration" configuration, controls the duration of Squid Turrets at a single stack. Default: (25)
- Changed "Stack Duration" default configuration. (3 -> 5)
- Added "Max Turrets" configuration, controls how many Squid Turrets each player can have, newer turrets will replace old ones. Default: (8)
- Removed "Inactive Removal" configuration, the above configuration is designed to replace its functionality.
- Removed "Stack Armor" configuration.

- Aegis Buff:
- No longer increases armor, instead increases maximum barrier similar to its RoRR's version.
- Added "Base Overheal" and "Stack Overheal" configurations, controls how much barrier to get from overhealing. Default: (0.5)
- Added "Base Max Barrier" and "Stack Max Barrier" configurations, controls the maximum barrier increase. Default: (0.25)

- Happiest Mask Rework:
- Changed "Base Damage" default configuration. (1 -> 2)
- Changed "Stack Damage" default configuration. (1 -> 1.5)
- Changed "Cooldown" default configuration. (31 -> 3)
- Cooldown now starts the moment a minion slot is available instead of after spawning a ghost.

- Added a rework for Symbiotic Scorpion.

- Defense Nucleus and Defense Nucleus Rework:
- Changed "Base Attack Speed" default configuration. (5 -> 3)
- Changed "Base Damage" default configuration. (5 -> 0)
- Changed "Stack Damage" default configuration. (0 -> 5)
- Changed "Shield Base Duration" default configuration. (3.5 -> 5)

- Titanic Knurl Buff:
- Changed "Base HP" default configuration. (40 -> 30)
- Changed "Level HP" default configuration. (4 -> 9)
- Default values have been changed to scale the same as player health.

- Voidsent Flame Buff:
- Has been given the "CannotCopy" item tag for simplicity.
```

**1.19.2**

```
- Death Mark Buff:
- The Death Mark is applied in an earlier hook to (hopefully) prevent the item breaking in some mod setups.
```

**1.19.1**

```
- Wax Quail Buff:
- Fixed the default config values being incorrect.

- Happiest Mask Rework:
- Fixed the ghost not spawning.

- Defense Nucleus:
- Fixed the shared changes configurations still being defaulted to on.
```

**1.19.0**

<details><summary>Notes</summary>I'm unable to bug test multiplayer at this time since RoR2's dedicated server wasn't updated. Be sure to check your configs after this update. Also made some changes to Ignition Tank rework as I wanted to keep the item away from being luck based.</details>

```
- Split up configs into more categories, "General", "Items" and "Artifacts".
- All item changes default to disabled now instead of only reworks.

- Ignition Tank Rework:
- The Explosion is no longer chance based and will always explode every X times status damage is dealt.
- Removed "Explosion Chance" and "Explosion Scale DoT Tickrate" configurations as a result.
- Removed "Explosion Bonus Radius From Target" configuration.
- Added "Explode Ticks" configuration as a result. Default: (10)
- Changed "Explosion Base Damage" default configuration. (2.5 -> 3)
- Changed "Explosion Roll Crits" default configuration. (true -> false)

- Leeching Seed Rework:
- Changed "Leech Life Steal" default configuration. (0.02 -> 0.1)
- Changed "Leech Minimum Life Steal" default configuration. (0.5 -> 1)
- Life steal from the Leech debuff now scales down with time.

- War Horn Buff:
- Changed "Stack Duration" default configuration. (2 -> 3)

- Ben's Raincoat Buff:
- Added a brief grace period after consuming a debuff block which prevents further debuffs without consuming stacks.
- Added configuration "Debuff Grace Time" for the above change. Default Value: (0.25)
- Changed "Stack Block" default configuration. (2 -> 1)
- For reference it would take roughly 27 Raincoats for 100% uptime with the new default configurations.

- Defense Nucleus Buff:
- Changed "Base Attack Speed" default configuration. (6 -> 5)
- Changed "Base Damage" default configuration. (6 -> 5)

- Defense Nucleus Rework:
- Changed "Base Attack Speed" default configuration. (6 -> 5)
- Changed "Base Damage" default configuration. (6 -> 5)

- Planula Rework:
- Changed "Base Damage" default configuration. (1 -> 0.8)
- Changed "Stack Damage" default configuration. (1 -> 0.6)
- Added some visual feedback when it burns enemies.

- Voidsent Flame:
- Changed "Base Radius" default configuration. (10 -> 12)
- Changed "Stack Radius" default configuration. (2 -> 2.4)

- Newly Hatched Zoea Rework:
- Added configurations for controlling its item corruption.

- Added a Buff for Death Mark.

- Added a rework for Roll of Pennies.

- Removed the rework to Infusion and added a Happiest Mask rework that's somewhat similar.
```

**1.18.0**

<details><summary>Notes</summary>I greatly suggest checking the configs in regards to the Ignition Tank rework, there's a few umentioned options that might be worth changing. Also no full bug testing has been done in regards to the recent RoR2 Update, wanted to churn this out before RoRR.</details>

```
- Leeching Seed Rework:
- The Healing from DoTs is now scaled by the DoT's tick rate, faster ticks heal less and slower ticks heal more. (For context most DoTs tick 4 times a second so they will give 1/4th of the intended amount.)
- Added "Base DoT Healing" configuration, controls how much healing each DoT tick gives at single stack. Default Value: (4)
- Added "Stack DoT Healing" configuration, controls how much healing each DoT tick gives for each additional stack. Default Value: (4)
- Changed "Leech Chance" default configuration. (25 -> 20)
- Damage over time ticks from the Leech debuff no longer triggers its life steal effect, so it doesn't double dip with Leeching Seed.
- Healing from the Leech debuff and Leeching Seed are now rolled into a singular instance of healing, for visual clarity and because they're both related to the same item.

- Chronobauble Buff:
- Fixed it applying the slow on hits with a proc coefficient of 0 or less.

- Added a rework for Ignition Tank.
```

**1.17.0**

```
- Added changes for Chronobauble.
```

**1.16.1**

```
- Infusion Rework:
- Blood Clones now no longer run the effects of infusion to prevent infinite loops under certain conditions.

- Newly Hatched Zoea Rework:
- Missiles are now loaded upon activation so that it doesn't fire forever if you recharge missiles faster than you fire them.
- Removed configuration "Restock When Finished".
```

**1.16.0**

```
- Infusion Buff:
- Changed how levels are calculated so "Soft Cap" isn't skewed by "Stack Level".

- Leeching Seed Rework:
- "Leech Minimum Life Steal" no longer scales with level.
- Changed "Leech Minimum Life Steal" default configuration. (0.2 -> 0.5)

- Lost Seer's Lenses:
- Added "Deal Total" configuration, makes it use the total damage instead of the base damage.

- Titanic Knurl Rework:
- Fixed the effect doubling up.

- Planula Rework:
- Changed "Burn Radius" default configuration. (13 -> 15)

- Added a rework to the Newly Hatched Zoea.
```

**1.15.2**

<details><summary>Notes</summary>The way the mod handles its configs has changed greatly, so be ready to reconfigure them. Also default configurations may have changed that is not listed in this update.</details>

```
- Bison Steak:
- Changed pickup text to be consistent with other pickup texts.

- Topaz Brooch Buff:
- Changed "Base Flat Barrier" default configuration. (14 -> 15)
- Changed "Stack Flat Barrier" default configuration. (14 -> 15)

- Infusion Buff:
- Brought back the old infusion changes as per a user's request, the new infusion changes are now listed as a rework.

- Infusion Rework:
- Added "Leash Distance" configuration, gives the clone a custom minion leash distance.
- Clones are automatically killed if their owner no longer exists.

- Leeching Seed Buff:
- Changed "Proc Healing" default configuration. (0.5 -> 0.75)
- Changed "Base Healing" default configuration. (0.5 -> 0.75)

- Leeching Seed Rework:
- Changed "Leech Minimum Life Steal" default configuration. (0.1 -> 0.02)

- Squid Polyp Buff:
- Changed "Inactive Removal" default configuration. (20 -> 30)
- Squid Turrets are now killed from inactive removal instead of having their healing disabled.

- Ben's Raincoat Buff:
- Removed "Improve Cooldown" configuration, is now always in effect when changes are enabled.
```

**1.15.1**

```
- Infusion Buff:
- Fixed changes breaking Cautious Slug.

- Wax Quail Buff:
- Actually uses the default configurations from the previous update.

- Ben's Raincoat Buff:
- Changed "Stack Block" default configuration. (1 -> 2)

- Fixed a few item descriptions that mention base damage to be consistent with vanilla.
```

**1.15.0**

<details><summary>Notes</summary>Completely changed Lost Seer's Lenses effect since the bands mechanic was too complicated for a common item. Also completely changed Infusion since the previous version didn't address the scaling issue at all and there's a few other mods that already improve it.</details>

```
- Infusion Buff:
- Effect has been reworked completely.
- Collecting enough blood from slain enemies creates a clone of yourself.
- Further collection of blood increases the clone's level.

- Old War Stealthkit Buff:
- Removes damage over time effects on activation.
- Changed "Cancel Duration" default configuration. (1.0 -> 0.5)

- Wax Quail Buff:
- Changed "Capped Horizontal Boost" default configuration. (150 -> 240)
- Changed "Capped Air Speed Bonus" default configuration. (1.5 -> 2.8)

- Lost Seer's Lenses:
- Effect has been changed completely.
- Works the same as the vanilla version but instead of an instant kill it deals a very high amount of base damage and works against bosses.

- Titanic Knurl Rework:
- Removed the unmentioned 50% cooldown rate bonus while at low health.
- Changed "Base Damage" default configuration. (7.0 -> 8.0)
- Changed "Stack Damage" default configuration. (4.0 -> 6.0)
- Changed "Attack Distance" default configuration. (50.0 -> 60.0)

- Added a buff and rework to Planula.
```

**1.14.4**

```
- Added changes for Artifact of Spite that are disabled by default.

- Defense Nucleus Buff:
- No longer procs itself when it kills, removed the "Minion Can Proc" configuration as a result.

- Lepton Daisy Buff:
- Fixed various bugs involving heal amounts.
```

**1.14.3**

```
- Updated R2API dependencies.
- Likely broke 10 other things.

- Lost Seer's Lenses:
- Fixed breaking everything if RiskyMod wasn't installed.
- Changed "Proc Coefficient" default configuration. (0 -> 0.1)
```

**1.14.2**

```
- Hunter's Harpoon Buff:
- Added configurations to enable the cooldown effect for Primary, Secondary, Utility and Special skills.

- Lepton Daisy Buff:
- Changed "Base Healing" default configuration. (0.1 -> 0.15)

- Lost Seer's Lenses:
- Rework effect so that it chains to nearby enemies instead of acting like a blast.
- Now ignores hits that have the "Rings" proc mask.
- Fixed crowbar changes from RiskyMod triggering the damage threshold.
- Changed "Base Radius" default configuration. (20 -> 25)
- Changed "Base Damage" default configuration. (0.15 -> 0.1)
- Changed "Stack Damage" default configuration. (0.15 -> 0.1)

- Titanic Knurl Rework:
- Added "Proc Bands" configuration, controls if the stone fist is allowed to proc bands.

- Defense Nucleus Shared:
- Removed "Death Explosion Radius" and "Death Explosion Damage" configurations.
- Alpha Construct Ally no longer create explosions on death.
```

**1.14.1**

```
- Lost Seer's Lenses:
- Removed the automatic crit effect.
- Now triggers on a damage threshold like Runald's and Kjaro's.
- Added "Trigger Threshold" configuration, controls the amount of damage needed to trigger the effect.
```

**1.14.0**

```
- Removed Red Whip Changes.

- Voidsent Flame:
- Added "Base Damage" and "Stack Damage" configurations, controls the damage of the Voidsent Flame explosion.
- Added "Proc Coefficient" configuration, controls the Proc Coefficient of the Voidsent Flame explosion.

- Leeching Seed Rework:
- Leech's minimum healing is now enforced after being multiplied by the proc coefficient.
- Changed "DoT Heal" default configuration. (1 -> 2)
- Changed "Leech Life Steal" default configuration. (0.01 -> 0.02)
- Added "Leech Minimum Life Steal" configuration, controls the minimum amount of healing Leech gives.

- Titanic Knurl Rework:
- Changed "Stack Damage" default configuration. (3.5 -> 4)

- Added a rework for Lost Seer's Lenses.
```

**1.13.4**

```
- Leeching Seed Rework:
- Changed "DoT Heal" default configuration. (1.5 -> 1)
- Changed "Leech Life Steal" default configuration. (0.05 -> 0.01)
- Leech Debuff heals at minimum 20% of the attacker's level. (2 healing at level 10 for example)
- Leech Debuff healing is now affected by Proc Coefficient, and is applied AFTER the minimum healing.

- Lepton Daisy Buff:
- Changed "Base Healing" default configuration. (0.15 -> 0.1)
- Changed "Stack Healing" default configuration. (0.15 -> 0.1)
- Caps at 200% of the target's maximum health instead of 100%.
- Added "Capped Healing" configuration, controls the hyperbolic stacking cap of the healing.

- Wax Quail Buff:
- Changed "Base Horizontal Boost" default configuration. (15 -> 12)
- Changed "Stack Horizontal Boost" default configuration. (5 -> 6)
- Changed "Base Air Speed Bonus" default configuration. (0.14 -> 0.12)
- Changed "Base Vertical Boost" default configuration. (0.3 -> 0.2)
- All effects given now have a limit, stacking is Hyperbolic as a result.
- Added "Capped Horizontal Boost", "Capped Vertical Boost" and "Capped Air Speed Bonus" configurations, they control the stacking limits.
- Aerial speed bonus is no longer multiplied by the sprinting speed multiplier while not sprinting. (Yeah don't ask.)

- Defense Nucleus Buff:
- Changed "Cooldown" default configuration. (1.5 - > 1)
```

**1.13.3**

```
- Titanic Knurl Rework:
- Added "Proc Coefficient" configuration, controls the proc coefficient of the Stone Fist.
- Added "Attack Distance" configuration, controls the maximum targeting distance of the Stone Fist.
- Added "Target Mode" configuration, controls which targeting mode the Stone Fist uses.
- Changed the "weak" targeting to account for the armor stat.
```

**1.13.2**

```
Old War Stealthkit Buff:
- No longer activates if the user is still "Stealthed".
- "danger" and "combat" cancels are no longer tied to the "Stealthed" buff.
- Activation forces the user out of "danger" and "combat" for 1 second.
- Added "Cancel Duration" configuration, controls how long the "danger" and "combat" cancel lasts for.
- Added "Buff Duration" configuration, controls how long the "Stealthed" buff is given for.
- Added "Base Cooldown" configuration, controls the base cooldown between activations.
- Added "Stack Cooldown" configuration, controls the cooldown reduction from additional item stacks.
```

**1.13.1**

```
Leeching Seed Buff:
- Fixed "Normal Heal" configuration not being used.
```

**1.13.0**

_Would appreciate feedback on the Wax Quail changes, including default configurations. Felt Lepton Daisy was bit too weak for how situational it is and also might look into Simulacrum specific changes._

```
Bison Steak Buff:
- Changed "Base HP" default configuration. (25.0 -> 20.0)
- Changed "Level HP" default configuration. (2.5 -> 2.0)

Leeching Seed Buff:
- Healing is received in a single instance instead of two.
- Changed "Normal Heal" default configuration. (1.0 -> 0.5)

Lepton Daisy Buff:
- Changed "Base Healing" default configuration. (0.1 -> 0.15)
- Changed "Stack Healing" default configuration. (0.1 -> 0.15)

Wax Quail Buff:
- Added changes to Wax Quail.
```

**1.12.4**

_This update includes balance changes for the Defense Nucleus Buff. The intent is to be less spammy, reducing the difference between this and the Vanilla version._

```
Infusion Buff:
- No longer triggers a level up when gaining levels from samples.

Lepton Daisy Buff:
- Changed "Base Healing" default configuration. (0.08 -> 0.1)
- Changed "Stack Healing" default configuration. (0.08 -> 0.1)

Squid Polyp Buff:
- Damage and Proc Coefficient updated to reflect Patch 1.2.4's values.

Voidsent Flame Buff:
- Fixed for Patch 1.2.4.

Defense Nucleus Shared:
- Removed the attack speed cap for Defense Nucleus' stacking bonus.

Defense Nucleus Buff:
- Added "Cooldown" configuration, controls the cooldown for spawning constructs from kills.
- Added "Base Damage" configuration, changes the base damage of summoned constructs.
- Added "Stack Damage" configuration, changes the stack damage of summoned constructs.
- Changed "Cooldown"  default configuration. (0.25 -> 1.5)
- Changed "Base Health" default configuration. (0 -> 10)
- Changed "Stack Health" default configuration. (5 -> 10)
- Changed "Base Attack Speed" default configuration. (10 -> 6)
- Changed "Stack Attack Speed" default configuration. (10 -> 0)

Defense Nucleus Rework:
- Added "Base Damage" configuration, changes the base damage of summoned constructs.
- Added "Stack Damage" configuration, changes the stack damage of summoned constructs.
- Changed "Base Attack Speed" default configuration. (10 -> 6)
- Changed "Stack Attack Speed" default configuration. (10 -> 0)
```

**1.12.3**

_Benthic Bloom rework has been removed due to being made into a standalone item in hex3's [item mod](https://thunderstore.io/package/hex3/Hex3Mod/), special thanks to Conq for the original item concept._

```
Benthic Bloom Rework:
- Removed, see update comment.

Red Whip:
- Added changes to Red Whip.

Other:
- Added "General" configuration category.
- Added "Out of Combat Time" configuration, used as an internal reference for the mod.
- Added "Out of Danger Time" configuration, used as an internal reference for the mod.
```

**1.12.2**

```
Titanic Knurl Rework:
- Improved pickup text.

Defense Nucleus Rework:
- Changed "Summon Count" default configuration. (4 -> 3)
- Changed "Shield Base Duration" default configuration. (3s -> 3.5s)
- Changed "Shield Stack Duration" default configuration. (0.75s -> 1s)

Defense Nucleus Shared:
- More checks in place to prevent summoning over the limit.

Infusions:
- Tracker updates more accurately.
```

**1.12.1**

```
Laser Scope:
- Fixed description showing the critical strike chance being 100 times larger than what it actually was.
```

**1.12.0**

```
Lepton Daisy:
- Added changes for Lepton Daisy.

Laser Scope:
- Added changes for Laser Scope.

Hunter's Harpoon:
- Slightly improved description text.

Voidsent Flame:
- Added changes for Voidsent Flame.
```

**1.11.0**

```
Benthic Bloom:
- Added a rework for Benthic Bloom.
```

**1.10.3**

```
Infusion:
- Updated the tracker icon to better match vanilla buff icons.

Leeching Seed Rework:
- Changed "Leech Stack Duration" configuration. (2.5 -> 0)

Old War Stealthkit:
- Updated description.

Titanic Knurl Rework:
- Now prefers enemies that are roughly within its kill range rather than the weakest.
```

**1.10.2**

```
Infusion:
- Added "Tracker" configuration, adds a cosmetic buff to help track samples.

Ben's Raincoat:
- Added changes for Ben's Raincoat.
```

**1.10.1**

```
- Quick fix for the latest patch.
```

**1.10.0**

```
Hunter's Harpoon:
- Added changes for Hunter's Harpoon.

Squid Polyp:
- Went back and made it use a new SkillState to apply the Tar debuff. (I feel this is be better for performance and compatability.)
- Fixed a few random bugs from the previous update's changes.
```

**1.9.0**

_I've made some big changes to how the mod handles the Squid Polyps, please bring any errors or compatibility issues to my attention._

```
Aegis:
- Added changes for Aegis.

War Horn:
- Added changes for War Horn.

Infusion:
- Updated the pickup test to be less confusing.

Squid Polyp:
- Now takes advantage of IL instead of checking and modifying Squid Polyps that spawn in.
- No longer creates a whole new SkillState to modify its primary skill.
- Now changes the damageType on RoR2.Orbs.SquidOrb.Begin instead.
```

**1.8.0**

```
Old War Stealthkit:
- Added changes for Old War Stealthkit.
```

**1.7.3**

_This update is mainly an attempt to resolve Alpha Construct Ally spawning beyond the deployable limit. I also suddenly wanted to try my hand at adding item displays, so Alpha Constructs are now flagged as Mechanical, have fun!_

```
Bison Steak:
- Added "Stack Buff Duration" configuration, controls how long the Regen buff lasts from additional stacks.
- Also renamed a few of the other configurations, go check your config.

Defense Nucleus:
- Now has a brief cooldown for the on kill effect.
- The summoned constructs will now replace the nearest construct within 6m before trying to replace the oldest.
- Changed "Base Attack Speed" default value. (5 -> 10)

Defense Nucleus Rework:
- Changed "Base Attack Speed" default value. (5 -> 10)

Alpha Construct Ally:
- Added "Is Mechanical" configuration, makes it have the Mechanical flag, allowing it to get boosted by Spare Drone Parts and Captain's passive.
- Added "Enable Modded Displays" configuration, enables extra item displays for Spare Drone Parts.
```

**1.7.2**

_This update changes how the Infusion changes work. The item on its own is now weaker, but has better synergy with items that scale with level._

```
Infusion:
- Directly increases level instead of using level stats.
- Default config values have been changed to account for this.
- Changed "Max Stacks" default value. (200 -> 100)
- Changed "Kill Stack" default value. (2 -> 1)
- Changed "Champion Stack" default value. (8 -> 5)
- Changed "Elite Bonus" defaul value. (3 -> 2)
```

**1.7.1**

```
Defense Nucleus:
- Improved logic for the death checks.

Defense Nucleus Rework:
- Added "Summon Count" configuration, controls how many constructs are summoned.
```

**1.7.0**

```
Defense Nucleus:
- Increased the default health and fire rate config values.
- Turrets and other minions now proc their owner's Defense Nucleus instead of their own.

Defense Nucleus Rework:
- Increased the default health and fire rate config values.

Leeching Seed:
- Added a choice between buffing or reworking this item.
```

**1.6.0**

```
Defense Nucleus:
- Added a choice between buffing or reworking this item.
```

**1.5.2**

```
Squid Polyp:
- Fixed them not applying Tar when configured.
```

**1.5.1** 

```
Infusion:
- Fixed changes causing almost everything to break.
```

**1.5.0** 

_This update hasn't been thoroughly tested just as an FYI._

```
Updated for SotV.

Titanic Knurl Rework:
- Default configuration for "Base Damage" changed. (500% -> 700%)
- Default configuration for "Stack Damage" changed. (300% -> 350%)
- Default configuration for "Stack Cooldown" changed. (20% -> 15%)
```

**1.4.1**

```
- Fixed incompatibility with ZetAspects and GoldenCoastPlus.
```

**1.4.0**

```
Titanic Knurl:
- Added a choice between buffing or reworking this item.

Squid Polyp:
- Removed configuration "Attack to Damage", found that this could be a bit game breaking under certain situations.
```

**1.3.0**

_Most of this update changed how the code is structured, so there isn't many changes. A few bugs/issues may have been fixed but I can't say for sure._

```
Bison Steak:
- Added "Buff Duration" configuration for Bison Steak. Enables the Fresh Meat's health regen boost on kill for this item.
- "Level HP" configuration now works as a flat number instead of being a multiplier based on "Base HP".
- Default configuration for "Level HP" changed due to the above (0.1 -> 2.5).

Squid Polyp:
- "Armor" configuration for Squid Poly is now how much armor each stack gives to the Squid Polyp.
- Default configuration for "Armor" changed due to the above (50 -> 10).

Infusion:
- "Champion Stack" for Infusion default configuration is higher (6 -> 8).
- Removed configuration "Normal Stat Gain" for Infusion. Felt completely unnecessary, item functions as if this was enabled.
```

**1.2.0**

```
Bison Steak:
- Health boost from levels reduced (0.2 -> 0.1) as it scaled a bit too quickly.

Infusion:
- Added configuration "Gives To Owner". This controls if orbs from minion kills go to the owner instead.
- Added configuration "Inherit From Owner". This controls if minions with infusions inherit their owner's collected samples.

Squid Polyp:
- Added balance changes for Squid Polyps.

Topaz Brooch:
- Added balance changes for Topaz Brooch.
```

**1.1.0**

```
Infusion:
- Added changes for Infusion.
```

**1.0.0**

```
Public release.
```