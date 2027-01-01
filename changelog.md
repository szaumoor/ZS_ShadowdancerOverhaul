# Changelog for 1.3.1

Your shadow can now scout ahead, set up a backstab and take a wounded ally's place. If you spent your last Shadowstep getting into a fight, you can draw on the new **Shadow Pool** to get back out.

## Level progression

| Ability | 1.3.0a | 1.3.1 |
| --- | --- | --- |
| Summon Shadow | Level 4 | Level 3 |
| Shadow Call → Shadow Pool | +1 use per day at levels 3, 6, 12 and 18 | +1 use per day at levels 5, 10 and 15 |
| Shadow Evade | +1 use per day at levels 5, 9 and 13 | +1 use per day at levels 6, 10 and 14 |
| Slippery Mind | Level 1 | Level 7 |
| Backstab multiplier | ×2 at level 1, ×3 at 5, ×4 at 9 | ×2 at level 1, ×3 at 7, ×4 at 13 |
| Summon upgrade | Summon Nighthaunt at level 30 | Summon Shadowlord at level 28 |

## Stealth and passive abilities

- **Stealthy** starts at +15 to Hide in Shadows and Move Silently, down from +20. Starting at level 3, both skills gain 5 points every two levels instead of every three. By level 40 that's **+110 to each skill**, up from +85.
- **Natural Evasion** now grants +2 to movement rate, up from +1. The +2 to Armor Class (AC) and +1 to saves stay the same.
- Characters with natural **Infravision** gain +5 to Find Traps. This little nod to Pathfinder benefits every standard race except humans and halflings.
- **Slippery Mind** now grants +1 to saves against Enchantment and Illusion, down from +2. Each round under a harmful mental effect, you have a 50% chance to attempt a Save vs. Breath at −4 to break free. The chance to *attempt* the save rises by 10% at levels 12, 19, 26, 33 and 40. At level 40 you get a roll every round.
- **Shadow Haven** now grants immunity to blindness at level 10. Previously you started with protection against magical darkness and had to wait for One With The Shadow to gain full immunity to blindness. Shadow Haven loses its combat bonuses against spectral creatures.

### Hide in Plain Sight

After taking damage, wait **one round** before using Hide in Plain Sight again. This restriction, inspired by The Artisan's overhaul, applies only to the innate ability. You can still use the regular Stealth button.

New sounds and visual effects make success and failure easier to tell apart. You now need **251 in Hide in Shadows** for guaranteed success.

| Hide in Shadows | Success | Hide in Shadows | Success |
| --- | --- | --- | --- |
| 0–30 | 33% | 101–150 | 90% |
| 31–50 | 50% | 151–200 | 95% |
| 51–75 | 66% | 201–250 | 99% |
| 76–100 | 80% | 251+ | 100% |

At level 10, Shadow Haven protects both Hide in Plain Sight and Shadow Evade from magical detection. Creatures that naturally see through invisibility can still spot you.

## Shadowstep and Shadow Leap

**Shadowstep** now gives fixed combat bonuses at every level. Planeshift increases movement speed by 50% while you're on the Plane of Shadow. Blink loses its brief speed boost. The Rod of Shadowstep uses the revised versions of both jumps.

After either jump, you have about four seconds to land a blow. The first hit that gets through the target's weapon immunities counts as a backstab from any angle unless the target is immune to backstabs. If your multiplier is below ×4, Shadowstep raises it by one for that hit.

Shadowstep also briefly protects you from death by direct damage. Instant-death effects can still kill you.

**Shadow Leap** now recharges every five rounds, down from ten. It briefly disrupts enemy targeting and preserves invisibility. If you were invisible when you jumped, you can backstab from any angle. The bonuses last four seconds, down from six, and end on your first successful hit.

| Combat bonus | Shadowstep | Shadow Leap |
| --- | --- | --- |
| THAC0 and damage | +2 each | +1 each |
| Minimum damage | +1 | — |
| Weapon speed factor | Improves by 5 | Improves by 2 |
| Critical hit chance | +10% | +5% |
| AC and saving throws | +3 AC, +1 to saves | +2 AC, +1 to saves |

## Shadow Pool

**Shadow Call** becomes **Shadow Pool**. You can spend a pool use on either form of Shadowstep or on Shadow Evade and keep the ability's own daily uses in reserve.

| Level | Daily uses | New choices |
| --- | --- | --- |
| 5 | 1 | Phantom Daze, Silent Image, Planeshift and Blink |
| 6 | 1 | Shadow Evade |
| 10 | 2 | Darkness |
| 15 | 3 | Silence |

**Phantom Daze** replaces Shadow Illusion. I drew on Shadow Daze from Neverwinter Nights 2 and The Artisan's take on the ability. A failed Save vs. Spell leaves one enemy helpless for up to five rounds. The victim loses immunity to backstabs and sneak attacks and suffers a 4-point AC penalty. Dexterity drops to 6 if higher. Damage resistances drop by 10%, but damage immunities remain intact.

Each hit gives the victim an 85% chance to attempt another Save vs. Spell at +2 to break free. Every ten shadowdancer levels, that chance drops by 15% and both saves take a cumulative −1 penalty. Constructs, creatures using True Sight and creatures that see through illusions are immune.

- **Silent Image** creates one duplicate plus another every three levels, up to eight. You start with two at level 5. The images last one round per level unless dispelled or destroyed.
- **Darkness** now also spares dragons, celestials and both versions of the Shadowdancer kit.
- **Silence** affects creatures within 15 feet of the chosen point at the moment of casting. A failed Save vs. Spell at −1 per ten shadowdancer levels silences the victim for one round per level. The caster is immune.

I've left the fireballs to the wizards. Shadow Fireball, Delayed Blast Shadow Fireball, Magic Missile and Melf's Acid Arrow are gone. I've also removed Sleep, Blindness, Invisibility, Shadow Door and Minor Globe of Invulnerability.

**Improved Shadow Pool** replaces the **Umbral Call** high-level ability (HLA). Each pick grants another daily use, for a total of six with the default three picks. The first pick unlocks Mass Invisibility and Shadow Shield.

**Shadow Shield** now blocks five physical hits, up from three. It no longer creates mirror images. Use Silent Image for those.

## Shadow Evade and Shadow Form

You keep **Shadow Evade** when you learn **Shadow Form**. I've removed Improved Shadow Evade, the HLA that used to convert all your Evade uses into Shadow Form uses.

- **Shadow Evade** lasts one turn, up from five rounds. Improved Invisibility replaces ordinary invisibility and the separate +2 bonus to saves. Damage resistance starts at 12% at level 6 and rises by 1% per level to **20% at level 14**, down from a maximum of 25%. The AC bonus starts at +1 and improves to +2 at level 10 and +3 at level 14.
- **Shadow Form** also starts at one turn and gains one round every four levels after level 20, reaching 15 rounds at level 40. Its damage resistance drops from 50% to 40%.
- Both abilities now protect against backstabs. Their AC bonuses apply separately against each weapon damage type. Casting either ends the other, and neither stacks with Hardiness, Defensive Stance or Spirit Form.

## Summon Shadow

Your shadow now shares your alignment. It can use Stealth to scout and clear the fog of war. Only one friendly summoned shadow can be active in an area at a time.

**Summoning now permanently increases your maximum HP.** The total bonus is +6 at levels 3–12, +12 at levels 13–21 and +24 from level 22. Summon again to collect an increase. Repeated summons at the same tier give no extra HP, and you keep the bonus if your shadow dies. The bond takes the place of Find Familiar, which shadowdancers can no longer cast.

### New forms and progression

Your shadow used to trail you by one Hit Die. It now matches your level up to 27 Hit Dice. The **Summon Shadowlord** HLA permanently upgrades Summon Shadow and lets your companion keep growing beyond that point. Without it, you keep the Greater Shadow.

| Level | Companion | Weapon | Magic Resistance | New abilities |
| --- | --- | --- | --- | --- |
| 3–9 | Shadow Wisp | +1 | 10% | Invisibility (10-foot radius), Shadow Evade and Umbral Swap |
| 10–15 | Lesser Shadow | +2 | 12% | Blink once every five rounds |
| 16–21 | Shadow | +3 | 15% | Immunity to normal weapons, an off-hand attack and Spectral Touch once per day |
| 22+ | Greater Shadow | +4 | 17% | Immunity to +1 weapons and a second daily Spectral Touch |
| 28+ with the HLA | Shadowlord | +5 | 20% | 22 Dexterity, an extra attack per round and a third daily Spectral Touch |

- The Wisp starts with 100 in Hide in Shadows and Move Silently. Each odd level from 5 onward adds 5 to both. Nearby party members gain +10 to both skills.
- Your shadow regenerates 1 HP every three rounds, plus 1 HP per round while invisible. It gains immunity to Maze, Imprisonment and changes to its ability scores. You can still cast Haste or Bless on it.
- The shadow's main attack deals 1d6 crushing damage plus its weapon bonus. Hitting a living enemy unprotected by Stoneskin restores 1 HP to the shadow. A failed Save vs. Spell can blind the target for two rounds and inflict 1d2 magic damage. If the blindness takes hold, it also suppresses backstab immunity for those two rounds.
- Your shadow can backstab from any angle for double damage. Before level 16, backstabs can drain up to 2 Strength for one turn on a failed Save vs. Death at −4. From level 16, the off-hand attack takes over the Strength drain. Backstabs against living foes then deal an extra 1d6 magic damage that heals your shadow.

<details>
<summary>Companion statistics by level</summary>

The shadow has equal mage and thief levels. The level 3 Wisp starts with 15 HP, base AC 2 and THAC0 19. It has 5 Strength, 17 Dexterity and 5 Intelligence. Its other ability scores start at 10. Its base saving throws are 13 vs. Death, 15 vs. Wands, 14 vs. Polymorph, 16 vs. Breath and 16 vs. Spell.

| Form | HP gained per level | Enemy's Save vs. Spell against blindness |
| --- | --- | --- |
| Shadow Wisp | +5 after level 3 | +3 |
| Lesser Shadow | +4 | +2 |
| Shadow | +3 | +1 |
| Greater Shadow | +2 | No modifier |
| Shadowlord | +2 at level 28, then +2 at odd levels and +1 at even levels | −2 |

Each new form improves AC and saving throws by 2 and THAC0 by 1. THAC0 also improves by 1 every third level. The shadow has an extra +4 AC against missiles and +2 against piercing attacks.

Damage resistances stay the same as the shadow grows. It resists 80% of missile damage, 60% of piercing damage, 50% of slashing and crushing damage, and 25% of fire and magic damage. It's immune to cold, electricity, acid and poison.

</details>

### Companion abilities

- **Umbral Swap** now works once per turn at every tier and can't be interrupted. Even enemies that see through invisibility briefly lose the rescued ally as a target. For two rounds the shadow gains +4 AC against all weapon damage types, +2 THAC0 and one extra attack per round. It also gains 7% damage resistance for the first round. The bonuses to damage, saving throws and critical hit chance are gone.
- **Shadow Evade** replaces **Beshadowed Form** and recharges every 12 rounds. The Wisp's version lasts two rounds and blocks one physical hit. Each new form adds one round and one hit. It grants Improved Invisibility, +4 AC, +1 to saves, 10% extra damage resistance and regeneration of 1 HP every two seconds. Shadowlords also gain 10% Magic Resistance.
- **Blink** replaces **Teleport Without Error**. Just like your own Blink, it lets the shadow backstab from any angle and raises its multiplier by one if it's below ×4.
- **Spectral Touch** replaces **Vampiric Touch**. It drains life and Strength from living targets. Golems are immune. Cast from invisibility to bypass Magic Resistance and stay hidden until the touch lands. Each cast has a 10% chance to deal an extra 2d6 magic damage.

| Form | Magic damage | Strength drained for one turn |
| --- | --- | --- |
| Shadow | 4d6 | 2 |
| Greater Shadow | 5d6 | 3 |
| Shadowlord | 6d6 | 4 |

The damage heals your shadow, with excess healing becoming temporary HP. Strength can't drop below 1. A victim already at 1 Strength loses a level instead.

The old summons' Dispel Magic, See Invisibility, Doom the Living, Drain Life, Shadow Fade and Darkness are gone. You can still cast Darkness through Shadow Pool.

## Other high-level abilities

### One With The Dark

**One With The Shadow** becomes **One With The Dark**. You keep the permanent +2 to casting speed, movement rate and weapon speed, along with backstabs from any angle. Protection from critical misses is now permanent too. Critical hits and backstabs set each other up.

| Trigger | Effect | How often |
| --- | --- | --- |
| Critical hit | Suppress the target's backstab immunity for two rounds. | Once every six rounds |
| Critical hit | Turn invisible and gain +1 to your backstab multiplier for two rounds. | Once per turn |
| Backstab | Gain 10% critical hit chance for four rounds. | Once per turn |

### Shadebound

- Doubles the THAC0, damage, weapon speed and critical hit bonuses of Shadowstep and Shadow Leap. After a Leap, your next eligible hit within four seconds counts as a backstab even if you're visible.
- Increases the extra damage resistance during Shadow Evade and Shadow Form from 3% to 5%. The counterattack now deals 3d6 magic damage, up from 2d6. The Save vs. Spell to halve the damage and avoid the one-round stun changes from −1 to −2.

### Shadow Strike

**Fell Strike** becomes **Shadow Strike** and takes the place of **Assassination**. Shadebound remains the prerequisite. Use Any Item is the only standard thief HLA left.

- For the first ten seconds, every eligible hit counts as a backstab. This replaces the round of maximum damage. You gain +2 THAC0, +2 damage and your choice of backstab effect for one turn.
- **Veiled Strike** becomes **Veiling Strike** and its invisibility effect now has sound feeback to make it clear. Chilling Strike and Enervating Strike remain available.
- Shadow Strike loses the bonus to critical hit chance and the chance to suppress backstab immunity. To get past that immunity, use Phantom Daze, your shadow's blinding touch or a critical hit with One With The Dark.

## Installation and configuration

- Removed component **5000**, the Shaman's Spirit Form tweak. I plan to revisit the Shaman in a separate mod.
- Added two settings to `zs_sd_prefs.txt`. Edit them before installing. Each sets the maximum number of times you can select the corresponding HLA. Both must be at least 1.

| Setting | Default | Effect of each pick |
| --- | --- | --- |
| `zs_shadow_twin_max_uses` | 1 | One daily use of Shadow Twin |
| `zs_improved_shadow_pool_max_uses` | 3 | One additional daily use of Shadow Pool |

## Fixes and presentation

- Fixed Planeshift wasting a use when cast immediately after Blink or another Planeshift.
- Learning Shadebound no longer removes Shadow Leap's defensive bonuses. Leaping while Shadowstep is active grants no extra bonuses.
- Chilling Strike now deals the full bonus against blind targets, adding 2d6+2 cold damage and 2d6+2 magic damage.
- Self-Concealment now applies the configured resistance bonus to magical fire and magical cold as well.
- Improved Slippery Mind's compatibility with the EE Fixpack and corrected inconsistent chances to attempt a save.
- The companion's Shadow Evade now starts its cooldown even if interrupted. Umbral Swap's cooldown can no longer be dispelled.
- Shadow Shield no longer hides the petrification message. The shield offers no protection against petrification.
- Updated the Pits of Despair patch. Nephetel's base Hide in Shadows score changes from 45 to 25.
- In Icewind Dale EE, the mod repairs the malformed header in `#bonecir.spl` before checking spells for True Sight effects.
- Fixed missing or incorrect ability icons in spell descriptions. Blink and Shadow Maze share a new visual effect. Shadow Evade and the summoned shadows also have new animations.
- Fixed a translucency issue with the Icewind Dale shadow animations.
- Rewrote the English ability descriptions and the default Shadowdancer biographies for Baldur's Gate and Icewind Dale.
