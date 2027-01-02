# Kaelyn's Shadowdancer Overhaul

I always loved the idea of a shadowdancer conceptually, and I will admit that BeamDog's implementation thereof intrigued me quite a bit. I was pretty pleased when I tried using Shadowstep to chain backstabs, but certain bugginess in that spell, along with the cheesiness of how they implemented those abilities and behaviors encouraged me to create my own.

The kit draws mostly on the Forgotten Realms, with a little Pathfinder mixed in. I've always thought single-class thieves deserved to be more powerful, and I've balanced the kit with that in mind. Don't expect a typical Thief experience in terms of power and autonomy.

[Installation](#installation) · [Character creation](#building-your-shadowdancer) · [Level progression](#level-progression) · [Stealth](#stealth-and-passives) · [Shadow jumps](#shadow-jumps) · [Shadow Evade](#shadow-evade) · [Shadow Pool](#shadow-pool) · [Summon Shadow](#summon-shadow) · [High-level abilities](#high-level-abilities) · [Configuration](#configuration) · [Play tips](#play-tips-and-known-issues)

## Installation

The mod supports **Baldur's Gate EE**, **Baldur's Gate II EE**, **Enhanced Edition Trilogy (EET)** and **Icewind Dale EE**. The installer offers English, Italian, and Simplified Chinese.

1. Check the [install order](#compatibility-and-install-order), then extract the release for your platform into the game directory. The `ZS_ShadowdancerOverhaul` folder should sit alongside `chitin.key`.
2. If you want to change the [high-level ability settings](#configuration), edit `ZS_ShadowdancerOverhaul/zs_sd_prefs.txt` before installing.
3. On Windows, run `setup-ZS_ShadowdancerOverhaul.exe`. On macOS or Linux, use WeiDU to install `ZS_ShadowdancerOverhaul/ZS_ShadowdancerOverhaul.tp2` from the game directory using a command such as `weinstall`.

### Which component should I install?

#### 100 · Install the Overhauled Shadowdancer Kit

This is the main component. The installer adds the new kit and removes Beamdog's Shadowdancer from character creation. The new kit has a new specific biography variant for BGEE and another for IWDEE Dale.

#### 5001 · Allow Vanilla Shadowdancers to Use Rogue Rebalancing's HLA Overhaul

This updates the high-level abilities (HLAs) of Beamdog's kit only. To keep that kit in character creation, install Rogue Rebalancing's thief HLA component first, skip 100 and select 5001. It will not make any changes and emit a warning if it finds a file missing.

### Compatibility and install order

If you use any of these mods, install the listed components **before component 100**. The overhaul applies the patches automatically.

| Mod | Component | What the overhaul changes |
| --- | --- | --- |
| Pits of Despair | 0 | Gives Nephetel the new kit and adjusts thief skills. |
| Fade | 93 | Gives Fade the new kit and adjusts thief skills. |
| Convenient EE NPCs | 663 | Updates the Shadowdancer version of Hexxat in BG2EE and EET. |
| Kaelyn's Item Pack | 304 | Lets the Kukri of the Eclipse recognize the new kit. |
| EE Fixpack | 0 | Allows Shadow Shield's protection from instant death to use the Fixpack's death immunity spell state. |
| The War of Bloom and Rot | 0 or 1 | Lets Shadow Dance evade an additional breath weapon in IWDEE. |

## Building your shadowdancer

Choose any **non-lawful alignment**. You need at least **10 Strength**, **15 Dexterity** and **12 Charisma**.

You have 40 thief skill points to spend at level 1 and 15 at each subsequent level. You can't set snares, put points into Set Traps or dual-class. Your bond with your shadow also prevents you from casting Find Familiar.

Your base backstab multiplier is **×2 at levels 1–6**, **×3 at levels 7–12** and **×4 from level 13**. [Shadowstep](#shadow-jumps) temporarily raises ×2 to ×3 or ×3 to ×4. A critical hit with [One With The Dark](#one-with-the-dark) can take you from ×4 to ×5.

### Level progression

You gain one daily use of **Shadowstep** at level 1 and another at every odd level thereafter. **Shadow Pool** and **Shadow Evade** have separate daily uses.

| Level | Your abilities | Your companion |
| --- | --- | --- |
| 1 | Hide in Plain Sight, Shadowstep, Shadow Leap, Stealthy, Natural Evasion and Infravision | — |
| 3 | Summon Shadow once per day | Shadow Wisp. Summoning grants you +6 HP. |
| 5 | Shadow Pool once per day | — |
| 6 | Shadow Evade once per day and through Shadow Pool | — |
| 7 | Slippery Mind and ×3 backstabs | — |
| 10 | Shadow Haven, Darkness in the pool and a second daily use of both Shadow Pool and Shadow Evade | Lesser Shadow learns Blink. |
| 13 | ×4 backstabs | Summoning brings your bonus to +12 HP. |
| 14 | Third Shadow Evade use and 20% damage resistance during Evade | — |
| 15 | Third Shadow Pool use and access to Silence | — |
| 16 | — | Shadow gains an off-hand attack and Spectral Touch. |
| 22 | — | Greater Shadow, gains another use of Spectral Touch. Summoning brings your bonus to +24 HP. |
| 28+ | Optional Summon Shadowlord HLA | Shadowlord replaces Greater Shadow if you take the HLA. Gains another use of Spectral Touch |

### Stealth and passives

**Hide in Plain Sight** is an innate ability, separate from the Stealth button. It lets you vanish for up to 20 seconds even while someone is watching. The attempt is instant and can't be interrupted. **Taking damage disables it for one round.** Your current Hide in Shadows score determines the chance of success.

| Hide in Shadows | Success | Hide in Shadows | Success |
| --- | --- | --- | --- |
| 0–30 | 33% | 101–150 | 90% |
| 31–50 | 50% | 151–200 | 95% |
| 51–75 | 66% | 201–250 | 99% |
| 76–100 | 80% | 251+ | 100% |

The cooldown applies even if you fail. It starts at one turn and falls by one round at level 5 and every five levels thereafter, reaching two rounds at level 40.

Your companion's stealth bonus counts toward these thresholds. With 145 in Hide in Shadows you have a 90% chance to disappear. Bring your shadow close and the score rises to 155, giving you a 95% chance.

- **Stealthy** gives +15 to Hide in Shadows and Move Silently at level 1. Each odd level from 3 onward adds another 5 to both skills.
- **Natural Evasion** improves Armor Class (AC) and movement rate by 2 and all saving throws by 1.
- **Infravision** is available to every shadowdancer. All races except humans and halflings also gain +5 to Find Traps.
- **Slippery Mind** (level 7) gives +1 to saves against Enchantment and Illusion. Each round you spend under a harmful mental effect, you have a 50% chance to attempt a Save vs. Breath at −4 to break free. The chance to **attempt** the save rises by 10% at levels 12, 19, 26, 33 and 40. At level 40 you get a roll every round. You still have to make the save.
- **Shadow Haven** (level 10) grants immunity to blindness, including magical darkness, and restores 1 HP per round while you're invisible. Magical detection can no longer reveal you during Hide in Plain Sight or Shadow Evade. True Sight can still reveal other forms of invisibility, and some creatures see invisible opponents naturally.

## Shadow jumps

**Shadowstep** has two forms. Both are instant, preserve invisibility and leave your action for the round available. Neither can be interrupted. They share the same daily uses. Closing the menu without choosing spends a use.

- **Planeshift** buys you about seven seconds to cross a crowded battlefield while time stands still for everyone else. You move 50% faster, can't be detected or targeted and automatically resist effects that allow a saving throw. You can't attack or cast spells until you return.
- **Blink** takes you straight to a visible spot. Use it when you want to strike immediately.

After either jump, you're briefly invisible and undetectable. You have about **four seconds** to land a blow. The first hit that gets past the enemy's weapon immunities counts as a **backstab from any angle**, even if you jumped in plain sight. Your multiplier rises by one if it's below x4. You still need a successful attack roll against a foe vulnerable to backstabs.

**Shadow Leap** is a short teleport that recharges every **five rounds**. It briefly disrupts enemy targeting and preserves any invisibility you already have. It costs your action for the round and can be interrupted. To backstab from any angle after a Leap, **hide before you jump**. [Shadebound](#shadebound) lets you do it in plain view.

| Combat bonus | Shadowstep | Shadow Leap |
| --- | --- | --- |
| THAC0 and damage | +2 each | +1 each |
| Minimum damage roll | +1 | — |
| Weapon speed factor | Improves by 5 | Improves by 2 |
| Critical hit chance | +10% | +5% |
| Armor Class | +3 | +2 |
| Saving throws | +1 | +1 |

Both jumps give you about four seconds of combat bonuses. Your first hit ends Leap's bonuses and the offensive benefits of Shadowstep. Leaping while Shadowstep is active grants no extra bonuses. Shadowstep also prevents critical misses and briefly keeps direct damage from killing you. Instant-death effects can still kill you.

**Rod of Shadowstep** was also updated to let you use my version of Shadowstep, both Blink and Planeshift variants, with three charges that recharge after a full rest.

## Shadow Evade

For one turn you gain Improved Invisibility, immunity to backstabs, better AC against each weapon damage type and resistance to all damage. Resistance starts at **12% at level 6** and rises by 1% per level to **20% at level 14**. The AC bonus improves from +1 to +2 at level 10 and +3 at level 14.

Shadow Evade is instant and can't be dispelled. At level 10, Shadow Haven also protects its invisibility from magical detection. You keep Shadow Evade when you learn [Shadow Form](#defense-and-control). Casting one ends the other. Neither stacks with Hardiness, Defensive Stance or Spirit Form.

## Shadow Pool

Each daily use lets you cast one ability from the pool. At level 6, for instance, you can cast Shadow Evade once on its own and then spend a pool use to cast it again. Or you can save that use for a Blink when you're out of Shadowsteps.

| Level | Uses per day | New choices added to the pool |
| --- | --- | --- |
| 5 | 1 | Phantom Daze, Silent Image, Blink and Planeshift |
| 6 | 1 | Shadow Evade |
| 10 | 2 | Darkness |
| 15 | 3 | Silence |
| Improved Shadow Pool | 4 on the first pick | Shadow Shield and Mass Invisibility |

### Phantom Daze

On a failed Save vs. Spell, one enemy stands helpless for up to five rounds. The victim loses immunity to backstabs and sneak attacks, suffers a 4-point AC penalty and has Dexterity reduced to 6 if higher. Damage resistances drop by 10%. Damage immunities remain intact.

Each hit gives the victim an **85% chance to attempt another Save vs. Spell** at +2 to break free. Every 10 shadowdancer levels, that chance drops by 15% and both saves take a cumulative −1 penalty.

Constructs, creatures using True Sight and creatures that see through illusions are immune.

### Other pool abilities

- **Silent Image** creates one illusory duplicate plus another every three levels, up to eight. You start with two at level 5. The images can take hits for you and last one round per level unless dispelled.
- **Darkness** blinds enemies in a 15-foot radius, even those with Infravision. Blindness can linger for a round after they leave. Shadowdancers, fiends, celestials, dragons and undead are immune.
- **Silence** affects creatures within 15 feet of the chosen point when you cast it. Anyone except you must save vs. Spell or fall silent for one round per level. Leaving won't restore speech. Creatures that enter later are safe.The penalty associated with the saving throw improves by 1 every 10 shadowdancer levels.

### Improved Shadow Pool

Each time you take this HLA, you gain one daily use of the pool. With the default limit of three picks, that's **six uses per day** in all. The first pick also unlocks two spells.

- **Shadow Shield** lasts two turns and blocks the first five physical hits. It grants Blur (+3 AC and +1 to saves), +20 to both stealth skills and protection against Necromancy, level drain and instant death. Dispel Magic can remove the shield. True Sight can't.
- **Mass Invisibility** grants Improved Invisibility to nearby allies. It lasts 14 rounds through level 29 and gains one round at level 30 and every two levels thereafter, reaching 20 rounds at level 40.

## Summon Shadow

Once per day you can call a spectral companion from the Plane of Shadow that shares your alignment and is soul-bound to you. It arrives invisible and stays for eight hours or until slain. Only one friendly summoned shadow can be active in an area at a time. It doesn't count toward the normal summoning limit.

Your shadow attacks enemies on sight by default. Speak to it to have it fight only in self-defense or wait for orders. Tell it to wait for orders before sending it ahead to scout. That way, it can use Stealth and clear the fog of war without picking a fight.

**Summoning your shadow permanently increases your maximum HP.** The total bonus is **+6 at levels 3–12**, **+12 at 13–21** and **+24 from level 22**. Summon it again after reaching a new tier to collect the increase. Repeated summons in the same tier give no extra HP, and you keep the bonus if your shadow dies. This is effectively a similar effect to Find Familiar, and the reason they can't that cast that spell.

### How your shadow grows

Your companion matches your level up to 27 Hit Dice. From level 28 you can take **Summon Shadowlord** to replace Summon Shadow permanently. You still get one summon per day, but your companion can now grow with you in level indefinitely. Without the upgrade, you keep the Greater Shadow.

The last column gives the enemy's Save vs. Spell modifier against your shadow's blinding touch.

| Your level | Companion | Weapon | Magic Resistance | Enemy's save |
| --- | --- | --- | --- | --- |
| 3–9 | Shadow Wisp | +1 | 10% | +3 |
| 10–15 | Lesser Shadow | +2 | 12% | +2 |
| 16–21 | Shadow | +3 | 15% | +1 |
| 22+ | Greater Shadow | +4 | 17% | No modifier |
| 28+ with the HLA | Shadowlord | +5 | 20% | −2 |

The Wisp starts with 100 in Hide in Shadows and Move Silently. Each odd level from 5 onward adds 5 to both. Nearby party members gain +10 to both skills.

Your shadow regenerates 1 HP every three rounds, plus 1 HP per round while invisible. It's immune to cold, electricity, acid and poison. It can't be blinded, turned, banished, mazed, imprisoned, backstabbed or critically hit.

At level 16 it becomes immune to normal weapons. From level 22 it also ignores +1 weapons. The Shadowlord keeps those immunities, gains another attack per round and has 22 Dexterity.

### Fighting alongside your shadow

The shadow's main attack deals **1d4 crushing damage plus its weapon bonus** and is not affected by Strength (they are in fact immune to stat changes). It restores 1 HP to the shadow when it hits a living foe unprotected by Stoneskin.

A foe that fails a Save vs. Spell takes an extra 1d2 magic damage and can be blinded for two rounds. If the blindness takes hold, it also suppresses backstab immunity for those two rounds. That's a handy way to deal with pesky enemies with immunities.

Your shadow can backstab from any angle for double damage. Before level 16, a backstab can also drain up to 2 Strength for one turn on a failed Save vs. Death at −4. From level 16, a new off-hand attack takes over the Strength drain. Backstabs against living foes now deal an extra 1d6 magic damage, which heals your shadow. Excess healing becomes temporary HP.

### Companion abilities

The Wisp starts with **Invisibility (10-foot radius)**, **Umbral Swap** and its own version of **Shadow Evade**.

- **Umbral Swap** lets your shadow instantly trade places with an ally **once per turn**. The ally stops attacking and turns invisible for two rounds. Even enemies that see through invisibility briefly lose their target. For those two rounds the shadow gains +4 AC against all weapon damage types, +2 THAC0 and **one extra attack per round**. It also gains 7% damage resistance for the first round.
- **Shadow Evade** recharges every 12 rounds. It starts at two rounds and blocks one physical hit. Each evolution adds one round and one more hit. Your shadow also gains Improved Invisibility, +4 AC, +1 to saves, 10% extra damage resistance and regeneration of 1 HP every two seconds. A Shadowlord gains another 10% Magic Resistance.
- **Shadowstep** gives the Lesser Shadow [Blink](#shadow-jumps) at level 10. It can teleport once every five rounds. Its first eligible hit within four seconds counts as a backstab from any angle.

### Spectral Touch

From level 16, your shadow can drain a living creature's life and Strength. The magic damage heals your shadow, with any excess becoming temporary HP. Cast from invisibility to bypass Magic Resistance and stay hidden until the touch lands. Each cast has a 10% chance to deal an extra 2d6 magic damage.

| Companion | Uses per day | Magic damage | Strength drain |
| --- | --- | --- | --- |
| Shadow | 1 | 4d6 | 2 |
| Greater Shadow | 2 | 5d6 | 3 |
| Shadowlord | 3 | 6d6 | 4 |

The Strength drain lasts one turn and can't reduce Strength below 1. A victim already at 1 Strength loses a level instead.

## High-level abilities

**Use Any Item** is the only standard thief HLA you keep. **Shadow Strike** takes the place of Assassination and requires [Shadebound](#shadebound). [Improved Shadow Pool](#improved-shadow-pool) expands your spell choices and [Summon Shadowlord](#how-your-shadow-grows) upgrades your companion at level 28 or later.

### One With The Dark

Casting speed, movement rate and weapon speed factor improve permanently by 2. You can backstab from any angle and never critically miss. Critical hits and backstabs can also set up your next attack.

| Trigger | Benefit | How often |
| --- | --- | --- |
| Critical hit | Suppress the target's backstab immunity for two rounds. | Once every six rounds |
| Critical hit | Turn invisible and gain +1 to your backstab multiplier for two rounds. | Once per turn |
| Backstab | Gain 10% critical hit chance for four rounds. | Once per turn |

### Shadebound

Shadebound doubles the THAC0, damage, weapon speed and critical hit bonuses of [Shadowstep and Shadow Leap](#shadow-jumps). After a Leap, your first eligible hit within four seconds counts as a backstab even if you're visible. You keep Leap's defensive bonuses too.

While Shadow Evade or Shadow Form is active, you gain an extra +1 to movement rate, 10% Magic Resistance and 5% damage resistance.

Each hit against you has a 5% chance to trigger a counterattack that also restores the full duration of Shadow Evade or Shadow Form. **This can happen only once every three rounds.** The attacker takes 3d6 magic damage and is stunned for one round. A Save vs. Spell at −2 halves the damage and prevents the stun.

### Shadow Strike

**Requires Shadebound.** For one turn you gain +2 THAC0, +2 damage and one of the effects below on every backstab. For the **first 10 seconds**, every eligible hit is a backstab. Choose one strike each time you cast. A new choice replaces the old one, and closing the menu without choosing spends the use.

- **Veiling Strike** blinds the target for four rounds unless it saves vs. Spell at −4. Each backstab has a 30% chance to turn you invisible for two rounds, rising to 60% if the target is already blind.
- **Chilling Strike** adds 1d6+1 cold and 1d6+1 magic damage, rising to 2d6+2 of each against blinded targets. Each backstab has a 20% chance to force a Save vs. Death (−2 if blind). Failure means a one-round stun or two rounds of Slow.
- **Enervating Strike** halves the target's Strength and movement rate for eight rounds on a failed Save vs. Death at −2. A second backstab during that time forces another Save vs. Death at −2. If the target fails again, it deals minimum physical damage and suffers penalties of 5 to THAC0, 2 to AC and 1 to saves. All penalties expire together.

**Facing an enemy immune to backstabs?** Try [Phantom Daze](#phantom-daze), your shadow's blinding touch or a critical hit with One With The Dark. Once the immunity drops, activate Shadow Strike to make the most of those ten seconds.

### Defense and control

- **Shadow Form** grants Improved Invisibility, immunity to backstabs, +4 AC against each weapon damage type, 40% damage resistance and regeneration of 1 HP per second. Divination spells can't reveal you, and Dispel Magic can't end the effect. It lasts one turn plus a round every four levels after level 20, reaching 15 rounds at level 40.
- **Shadow Dance** lets you dodge attacks such as dragon breath, Fireball and Skull Trap for five rounds. You gain immunity to missiles, +6 AC, +3 to saves and +4 movement rate. You also turn invisible for three seconds each round. Dispel Magic and Breach can't end the dance.
- **Self-Concealment** gives +1 AC and 4% resistance to all damage per rank by default. You can take it three times.
- **Shadow Maze** traps enemies within 7 feet of you for 5–14 rounds unless they save vs. Spell at −4. The penalty increases by 1 at level 28 and every eight levels thereafter.
- **Shadow Twin** creates a controllable copy for two turns with 60% of your level and HP and the abilities appropriate to that level. It can't make another twin or summon a shadow. You can select this HLA once by default.

## Configuration

Edit the numbers in `ZS_ShadowdancerOverhaul/zs_sd_prefs.txt` before installing component 100. Keep the quotation marks and leave `zs_debug` at `0`.

| Setting | Default | Effect |
| --- | --- | --- |
| `zs_sd_selfconcealment_dr` | `4` | Percentage of damage resistance per rank of Self-Concealment. Choose 1–10. The default gives 12% at three ranks. |
| `zs_shadow_twin_max_uses` | `1` | Maximum number of times you can select Shadow Twin. Each pick grants one daily use. |
| `zs_improved_shadow_pool_max_uses` | `3` | Maximum number of times you can select Improved Shadow Pool. Each pick adds one daily use to the pool. |

Both selection limits must be at least 1. Raising a limit lets you spend more HLA picks on that ability.

## Play tips and known issues

- **Avoid Ctrl+R while an ability is recharging.** It can remove the timer that restores the ability. This affects both you and your summoned shadow.
- **Planeshift** uses Time Stop. You can chain uses to wait out hostile effects. The engine can also allow a guaranteed hit just as the Talk button returns at the end of Planeshift.
- When it comes to **Hide in Plain Sight**, getting hit disables the ability, in the sense that it immediately returns to your character upon casting without taking effect. The first time within 1 round, you'll get a console message stating they are disabled. In order to prevent excessive spam if you're getting hit a ton, this message has a 5-second cooldown, but every hit refreshes this cooldown.

## Credits

- Everyone on Discord who offered insights and suggestions
- MephistoSatanDevil for the Simplified Chinese translation
- zenblack for the icons
- SAULER for testing and reporting issues
- Beamdog for introducing me to the Shadowdancer. It's still my favorite kit conceptually. This mod is my way of making it my favorite to play, too.
