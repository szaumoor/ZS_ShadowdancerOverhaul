# Changelog

## Fixes

- More seamless compatibility with the fixpack ✅
- Fixed a fairly critical problem where Planeshift couldn't be cast successfully immediately after Blink or a previous Planeshift, leading to wasting the ability ✅
- Fixed a problem where various abilities didn't have an icon in the spell description window due to a quirk in the engine, where spell icon files must end in the letter "b", thus only those that did were visible (or showed the right icon) ✅
- Reduced the potential (unintended) cheese for people that use this kit with Argent77 multiclass kit mod and try to stack Shadow Evade or Shadow Form with Hardiness or Defensive Stance, such that they can never work together. You're in a lactose-intolerant diet with me to the extent that I can help it. I'm not sorry. As such, none of those abilities will allow the others to work concurrently. ✅
- Ensured Beshadowed Form by shadows do in fact activate the cooldown regardless of whether they're interrupted or not ✅
- Fixed Shadow Shield preventing the string "Petrified" despite not protecting from Petrification but only "regular" death magic effects and other instant death effects ✅
- Shadow Leap's minor defensive bonuses are no longer lost when unlocking Shadebound HLA ✅
- Shadow Swap's cooldown could be dispellable at a certain level ✅

## Modifications

### One With The Shadow

- Renamed to One With The Dark ✅
- I was never satisfied with what I had added to critical hits in order to strip backstab immunity. I kept that much, but I reorganized it and created an interplay between critical hits and backstabs. These are the new effects: ✅
  - Casting speed, movement rate, and weapon speed factor each improve permanently by 2. (Same as before) ✅
  - Can backstab from any angle and never suffer a critical miss. ✅
  - Once every 6 rounds, a critical hit strips the target of backstab immunity for 2 rounds. ✅
  - Once per turn, a critical hit grants invisibility and +1 to your backstab multiplier for 2 rounds. ✅
  - Once per turn, a backstab increases your critical hit chance by 10% for 4 rounds. ✅
- It no longer grants immunity to blindness (keep reading) ✅

### Shadow Twin

- Added a configuration option to define the limit of uses. Default is 1, i.e. Shadow Twin can only be selected once. ✅

### Passives

- Stealthy bonus +5 bonus now applies every odd level, instead of every three levels which was a bit stingy. This applies 19 times until level 40, which means hiding skills get by the end a 95 point increase. ✅
- Stealthy initial bonus reduced to +15 ✅
- Slippery Mind is now gained at level 7 instead of at level 1 and now grants only +1 to saves vs. enchantment and illusion ✅
- Slippery Mind's chances to *attempt* to resist mind-affecting states now scale by 10% at levels 12 and every seventh level thereafter until 100% at level 40. ✅
- Inspired by Pathfinder, Infravision passive now grants a minor +5 Find Traps bonus if the race selected already has Infravision (i.e. anything other than human or halfling). This is an alternate to "extending" the range of darkvision. Effectively this means all races except humans and halflings get this. ✅
- Shadow Haven no longer provides combat bonuses when fighting "shadow" creatures ✅
- Shadow Haven now grants Immunity to blindness (and magical darkness by extension), instead of having darkness immunity from the beginning, and outright immunity at HLA levels, which is a bit too late for it to be likely useful. As a consequence, immunity to blindness is removed from One with the Shadow. ✅
- Backstab multiplier progression is now slower: ✅
  - 1-6: 2x ✅
  - 7-12: 3x ✅
  - 13+: 4x ✅
  - This is somewhat compensated by the new mechanism in Shadowstep for backstab multipliers, where multiplier is always increased by 1 as long as the multiplier is under 4x, but giving it a juicier boost for early game (see below) ✅

### Hide in Plain Sight (HIPS)

- Now it will have no effect within one round of the shadowdancer being hit. This is a small counterbalance to reduce the possibility of cheese somewhat. This is inspired by a feature The Artisan added to his own overhaul of the kit, but relies on the special ability and not the Stealth button. This encourages using separate resources to hide if the shadowdancer has just been hit. ✅
- The invisibility granted by it becomes undispellable at level 10, only broken if it runs out after 20 seconds, or the shadowdancer does something hostile. Those that see through such things would also see them, as usual.✅
- Slight rework of the chances based on Hide in the Shadows skill to HIPS in the following manner: ✅
  - 0–30: 33% chance of success ✅
  - 31–50: 50% chance of success ✅
  - 51–75: 66% chance of success ✅
  - 76–100: 80% chance of success ✅
  - 101–150: 90% chance of success ✅
  - 151–200: 95% chance of success ✅
  - 200–250: 99% chance of success ✅
  - 251+: 100% chance of success ✅
- Made the sounds and visual effects of H@1010 = ~Allow vanilla shadowdancers to use Rogue Rebalancing's HLA overhaul~
ide in Plain Sight more obvious and distinct so it's easier to tell it has worked, due to the possibility it doesn't work sometimes ✅

### Shadow Call & Umbral Call (HLA)

- Shadow Call is now called **Shadow Pool**. Improved version is also called Shadow Pool. I'll refer to the ability henceforth as such. ✅
- Shadow Pool uses can now be consumed to cast the self-contained abilities of **Shadowstep** and **Shadow Evade** as desired ✅
- New abilities are added to the Shadow Pool: ✅
  - **Silent Image**: The shadowdancer gains the ability to conjure... silent images. Which means essentially they can use it as Mirror Image, starting out with 1 illusory duplicate, and gaining another every three levels up to 8. Duration is 1 round per level, until the level cap. ✅
  - **Phantom Daze**: Similar to the ability "Shadow Daze" in NWN2 (I want to limit the use of the word "Shadow" somewhat, can you blame me?) for shadowdancers (somewhat inspired by The Artisan's take on it): if Save vs. Spell fails, causes feeblemindedness in order to make them unable to fight back. They take 10% more damage (if not immune to damage type), Dexterity is lowered to 6 (if current DEX is higher), Armor Class is reduced by 4, and backstab immunity is suppressed. They can snap out of it when they are hit, but only if they Save vs. Spell at +2 (saving throws improve every ten levels, and their chances to actually try to snap out of it also decrease). ✅
  - **Silence**: Creates a 15 ft. area of Silence as per the Cleric spell. ✅
- **Shadow Shield** (HLA): Removed Mirror Image effect, as it already overlaps with the new ability **Silent Image** ✅
- **Darkness**: Improved description. No longer affects celestials, dragons, and shadowdancers (vanilla or otherwise). Previously only fiends are undead were immune. ✅
- Removed these abilities: Magic Missile, Shadow Fireball, Delayed Blast Shadow Fireball, Shadow Door, Invisibility, Melf's Acid Arrow. Rationale is that I'm no longer on board with giving them straightforward damaging spells (best for casters) and invisibility types are covered by **Shadow Evade**. The focus is now on control, evasion, and hiding ✅
- Uses of Shadow Pool are now gained at level 5, 10, and 15. ✅
- **Umbral Call** is now simply called **Improved Shadow Pool** and grants with it another use of the ability, and access to the same abilities as before: Mass Invisibility, and Shadow Shield. ✅
- Added configuration option to be allowed to pick Improved Shadow Pool more than once (3 default), adding one more use each time ✅

### Shadow Evade / Shadow Form (HLA)

- Reduced baseline damage resistance of Shadow Form to 40% ✅
- Reduced baseline damage resistance of Shadow Evade to 12%, and the increments are now of 1% per level until 20% at level 13, maxing out at 20% ✅
- Shadow Evade is now gained at level 6, and further uses are gained at levels 10 and 14 ✅
- Shadow Evade and Shadow Form now grant immunity to backstabs for its duration. ✅
- Shadow Evade now grants Improved Invisibility, which becomes undetectable through gaining the passive benefit Shadow Haven. ✅
- Armor Class granted by Shadow Evade / Form no longer modifies base Armor Class, but the Armor Class vs. every damage type ✅
- Shadow Form no longer replaces Shadow Evade. They both now reliably cancel each other out and remains as a backup damage resistance ability. As such there's no longer an HLA to replace the 3 uses of Shadow Evade with 3 uses of Shadow Form. ✅
- Shadow Form duration is now doubled (1 turn) and increases in duration every four levels after level 20, until it reaches 15 rounds, matching Hardiness for warriors ✅
- Shadow Evade duration is now doubled (1 turn) ✅
- Added improved and more unique animation for Shadow Evade ✅

### Shadebound (HLA)

- Shadebound now increases damage resistance of Shadow Form and Shadow Evade by 5% ✅
- Shadebound retributive invisibility while in Shadow Evade/Form damage increased to 3d6, saving throw penalty is at -2 now to avoid stun and half of the damage. ✅
- Shadebound doubles the offensive benefits of Shadowstep and Shadow Leap (see details on their section). For Shadow Leap it also guarantees the next attack is a backstab regardless of angle or invisibility, similar to the default state of Shadowstep. ✅

### Shadow Jumps

Changelog line 97 should name Phantom Daze and One With The Dark. Shadebound unlocks Shadow Strike. One With The Dark strips backstab immunity on a critical hit. @131 omits the one-turn duration of the chosen effect. The automatic backstabs last only the first 10 seconds. Chilling Strike's blinded version rolls 2d6+1 per damage type, so only the dice double

- Shadowstep bonuses no longer scale, and standardized to: +2 THAC0, +2 Damage, +10% critical hit chances, +1 Attack Minimum Damage, +5 Speed Factor, +50% movement Speed. Blink variant no longer provides movement speed briefly. The HLA Shadebound now *doubles* all these bonuses. It also now guarantees one backstab, instead of removing angle requirements. ✅
- Shadowstep increases backstab multiplier by 1 while the backstab multiplier is less than 4x, giving a boost only in early game. This affects Shadows (see below) ✅
- Shadow Leap now grants half of the combat bonuses of Shadowstep: +1 THAC0, +1 Damage, +5% Critical Hit Chances, +2 Speed Factor (rounded down) and allows the next backstab to be performed in any angle (but requiring invisibility). The HLA Shadebound now *doubles* all these bonuses and removes also the angle requirements for the next backstab when cast. It's also castable once per 5 rounds instead of once per turn, and forces enemies to change targets as a downstream effect of a very brief effect that makes it impossible to target the shadowdancer directly. ✅
- Shadow Leap's brief bonus is now 4 seconds instead of 6, mirroring Shadowstep (Blink) ✅
- Added improved and more unique animation for Shadowstep (Blink) ✅
- Shadowstep now briefly prevents death by direct damage for an instant after the teleportation (or movement through SP) is over. In practical terms it means that for about 1 second after it, their current health cannot go below 1. The timing is tight but it could save them, for example, when facing an inevitable imminent highly damaging effect, especially if it's directly targeted at them. This however does not include instant death effects that do not permit a saving throw such as Power Word Kill. ✅

### Fell Strike (HLA)

- Renamed to Shadow Strike ✅
- This HLA now completely **replaces Assassination**, providing 10 seconds of automatic backstabs instead of maximum damage, on top of the usual backstab effects for 1 turn. ✅
- It no longer boosts critical hit chances. ✅
- It also does not provide with the means to remove backstab immunity. The shadowdancer already have **three** ways to do that: **Phantasmal Daze**, **shadow summon attacks**, and **Shadebound** (critical hits remove it temporarily) ✅
- Veiled Strike renamed to Veiling Strike ✅

### Shadow Maze (HLA)

- Mazed targets use the new animation for shadowstep (blink) to signify the mazing. ✅

### Shadow Summons

- Overhauled the shadow summons. ✅
  - Abstracted away the shadow types in the tiers. I was never fully satisfied with this, because it seems "too much" for a shadowdancer and more suited for a caster. It's now more generic in design, behaving more like a support member for the caster, and not a foe to be reckoned with. ✅
  - They can clear the fog of war, like any other party member ✅
  - They are all now considered Mage/Thieves with equal HD on both classes, but can only use the Hide in Shadows ability, and all have 100 skill in Hiding, which increases by 5 points every odd level (5,7,9). The mage part only exists so issues with scaling of spells and the cast button are not a problem by default ✅
  - Armor Class always has a +4 bonus vs. missile and +2 vs. piercing with a base AC of 0. The base AC improves by 2 upon gaining the next tier of evolution ✅
  - Regenerates much faster by default (1 HP per 3 rounds, plus 1 HP per round if actively invisible) but does not scale anymore.
  - Their level is the same as the shadowdancer's ✅
  - Starts out with a THAC0 of 19, which improves by 1 on levels that are multiples of 3, and when becoming the next tier of shadow. Their weapon also always has a +1 bonus to to-hit, which improves as well with the next tier of shadow, along with enchantment level ✅
  - It takes no damage from poison, cold, electricity, or acid, takes 20% from missile, 40% from piercing, 75% from fire and magic, and 50% of the rest. Also have a baseline 10% Magic Resistance. Damage resistances no longer scale, they're just the default. ✅
  - Starts out with these saving throws, which improve upon reaching the next tier by 2: 13 (death), 15 (rod), 14 (polymorph), 16 (breath), 16 (spell) ✅
  - Completely immune to anything that changes their statistics (strength, intelligence…), and as a result, they can never be killed by stat-decreasing abilities. On the flipside, they can never be buffed either, in this respect, but can be buffed with other effects such as Haste or Bless ✅
  - Deals 1d6 crushing/slashing damage, which inflicts Blindness and backstab immunity nullification for 12 seconds (the latter only if Blindness was successful) if a Save vs. Spell at +3 is failed. It can backstab with its natural weapon for double damage, which unlocks the possibility of draining Strength by 2 (Save vs. Death at -4, it can't kill). Dice size of the damage rolls of this weapon increase by +1 with each tier. The shadow also heals 1 HP each time it succeeds hitting a living target that isn't stoneskinned ✅
  - Only gains immunity to normal weapons when it becomes a "proper" Shadow at level 16. ✅
  - It also passively increases Hiding skill by 10 points of party members in its visual range. ✅
  - Statistics: 5 STR (weapon is unaffected by STR) and INT, 17 DEX, and 10 for the rest at the outset, first tier. ✅
  - It's also immune to Maze and Imprisonment now (and every variation of these effects, e.g. Spiritual Lock, Trap the Soul, etc) ✅
  - The tiers: ✅
    - **Shadow Wisp** (3–9). It uses a translucent, blackened animation of a small air elemental. HP increase by 5 each level. They can cast Invisibility 10 ft., Shadow Evade, and Umbral Swap. ✅
    - **Lesser Shadow** (10–15). Uses the animation of a Lich Black painted blacker, more translucent, and blurred. They learn to cast Shadowstep (Blink) once per 5 rounds. HP increases by 4 each level. Magic resist increases to 12. Blindness on hit saving throw penalty becomes +2 ✅
    - **Shadow** (SD levels 16–21). Uses the animation of the BG shadows. HP increase by 3 each level. Backstabs are no longer required to drain strength, gaining now an off-hand weapon (no penalties for off-hand attacks) that has that effect, which as a consequence, also increases their APR to 2. Magic resist increases to 15. Blindness on hit saving throw penalty becomes +1 ✅
    - **Greater Shadow** (22–27). Uses the animation of the smaller IWD Shadow. They are immune to up to +1 weapons. HP increase by 2 per level. Magic resist increases to 17. Blindness on hit saving throw modifier becomes +0 ✅
    - **Shadowlord** (unlock with **HLA only**): Uses the IWD animation for BIG Shadow. HP increase by 1 each level. Immune to +2 weapons (like Planetars, for example). Magic resist increases to 20. Several of their special abilities are more powerful. Blindness on hit saving throw modifier becomes -2 ✅
- Overhauled the shadow abilities:
  - **Vampiric Touch**: Renamed to Spectral Touch. Does not break invisibility until it hits the target. Bypasses magic resistance if cast from invisibility. 5% chance of dealing extra 2d6 damage (critical hit of sorts). It also reduces Strength by 2, similar to their own touch using their weapons with the difference that it allows no saving throw (it cannot kill regardless) Strength drained increases to 3 when it becomes a Greater Shadow, and 4, if it becomes Shadowlord. ✅
  - **Umbral Swap**: Reduced the number of benefits on the shadow, leaving only THAC0, Armor Class, and APR (2 rounds). 7% universal damage resistance is also granted but only for 1 round. Armor Class bonus increased to 4, and divided in damage types instead of base AC. It's also no longer interruptible. Finally, it now also forces enemies to stop targeting the ally and reassess who to target, even if they can see through invisibility. ✅
  - **Teleport Without Error**: Deleted and replaced with the Shadowdancer ability of **Shadowstep** (**Blink**), which behaves identically to the shadowdancer ability of the same name. It can be cast once per 5 rounds. ✅
  - **Dispel Magic**: Deleted. I felt it was beyond the niche of the Shadowdancer to add ways to dispel magic. ✅
  - **See Invisibility**: Deleted. Mostly unimportant considering the extant ability of the Shadowdancer to Detect Illusions, which already does more than this ability. ✅
  - **Doom the Living**: Deleted. Felt excessive to have a Finger of Death sort of spell, even at high levels. I decided to focus on reliability and durability of the summon, instead of abilities that are too powerful. ✅
  - **Drain Life**: Deleted. Too inconsequential for my taste and the creature has enough ways to regenerate HP as it is. ✅
  - **Shadow Fade** (and subspells for invisibility): Deleted. Mostly unnecessary considering it can use now Hide in the Shadows, Shadowstep, and Shadow Evade (Beshadowed Form), all of which provide temporary invisibility. ✅
  - **Darkness**: Deleted. This is now part of the Shadowdancer's **Shadow Pool** of abilities. ✅
  - **Beshadowed Form**: Renamed to **Shadow Evade**, which functions differently from the Shadowdancer version: ✅
    - Cooldown standardized to 12 rounds (72 seconds) ✅
    - Duration starts out at 2 rounds (12 seconds), each shadow tier adds one round (6 seconds) ✅
    - Regeneration halved to 1 HP per 2 seconds, as a counterbalance for the scaling of duration ✅
    - Adds 10% universal damage resistance to the existing resistances, and Shadowlords (HLA) also add +10% Magic Resistance ✅
    - Blocks the first physical attack (stoneskin). Each Shadow tier adds another layer. ✅
    - +4 AC ✅
    - Added a +1 bonus to Saving Throws for the duration, stacking with Impr Invisibility ✅
- Summoning them for the first time now acts somewhat like **Find Familiar**, in that you get the equivalent in HP bonus as what you get when you summon a familiar in BGEE or BG2EE. In BGEE, you get 6 HP, in BG2 you get 12, and in ToB, you get 24. This, however, entirely depends on level, and not what campaign you're playing, so if the shadow is summoned at levels 1-12, you get 6 HP, if it's summoned at levels 13-21 you get 6+6 HP, and at levels above 21, you get 6+6+12 HP. No penalties if the shadow dies though. It just gets sent back home. ✅
- As a consequence, the shadowdancer can no longer Find Familiar by any means. ✅

### Other stuff

- Removed Spirit Form component as I don't want to maintain it, and a mod to overhaul the Shaman is in the works anyway.
