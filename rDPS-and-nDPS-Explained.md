# rDPS and nDPS

This page explains how the tool separates a player's real damage into personal damage and credited contribution damage. It is written for users reading logs, overlays, and encounter summaries, not for developers.

The short version:

- **DPS** is the player's real observed damage divided by fight duration.
- **nDPS** is the player's own credited damage divided by fight duration. It removes damage credited to other players, but it keeps all damage credited to the player themselves.
- **rDPS** is the player's own credited damage plus the damage they contributed to other players, divided by fight duration.
- Contribution credit is assigned from real hit damage. The stat model decides how to split that real hit; it does not replace the hit with a simulated damage number.

---

## Glossary

| Term | Meaning |
|---|---|
| **Observed damage** | The real damage number reported for a hit after basic hit normalization such as overkill and shield handling. |
| **DPS** | Observed damage divided by fight duration. This is the raw damage view. |
| **Contribution** | A portion of somebody's observed hit credited to another player or entity because that provider supplied a damage-increasing buff, debuff, stat, or effect. |
| **Self-only damage** | The portion of a player's observed damage credited to that same player. This is the numerator for nDPS. |
| **nDPS** | Normalized/self-only DPS: self-only damage divided by fight duration. |
| **rDPS** | Raid-contribution DPS: self-only damage plus contribution given to other players, divided by fight duration. |
| **Contribution received** | Damage removed from your observed damage and credited to somebody else. |
| **Contribution given** | Damage credited to you from other players' observed hits. |
| **Provider** | The player or entity that supplied the credited contribution. Examples include support identity, attack-power buffs, brand, crit synergy, defense reduction, and other damage-increasing effects. |
| **Receiver** | The player whose hit actually dealt the observed damage. |
| **Source group** | A user-facing contribution bucket such as attack power, identity, brand, crit, defense reduction, or another named effect group. |

---

## User-facing formulas

Let:

- `T` = fight duration in seconds.
- `D_i` = observed damage dealt by player `i`.
- `S_i` = player `i`'s self-only damage.
- `G_i` = total contribution damage player `i` gave to other players.
- `R_i` = total contribution damage player `i` received from other players.

Then:

```text
DPS_i  = D_i / T
nDPS_i = S_i / T
rDPS_i = (S_i + G_i) / T
```

The receiver-side split is:

```text
D_i = S_i + R_i
```

The relationship between rDPS and nDPS is:

```text
rDPS_i = nDPS_i + (G_i / T)
```

A player can have:

- **DPS > nDPS** when other players helped their damage.
- **rDPS > DPS** when they gave more damage to others than they received.
- **rDPS < DPS** when they received more external contribution than they gave.
- **rDPS approximately equal to nDPS** when they neither gave nor received much credited contribution.

<details>
<summary>Fine print: why raid total should stay stable</summary>

Across the same tracked party, rDPS is intended to redistribute damage, not create new raid damage. Damage removed from a receiver is credited to a provider. In a fully tracked party with complete stats, the sum of players' rDPS damage should be close to the sum of observed damage. Small differences can appear from rounding, missing stats, untracked entities, or effects that are visible as uptime but do not become contribution-bearing stats.

</details>

---

## What happens on every hit

For each damage event, the tool follows this high-level process.

1. **Normalize the observed damage.**
   - The hit starts from the real damage number.
   - Overkill is removed if the target's HP went below zero.
   - Shield damage is included when the hit reports it.

2. **Resolve the real skill for display and skill totals.**
   - When the tool can identify a better matching player skill for the hit, it uses that skill for grouping and presentation.
   - This does not change the real damage number.

3. **Build the receiver's stat state at the moment of the hit.**
   - The receiver's base stats are copied.
   - Current player buffs are applied.
   - Current target buffs and debuffs are applied.
   - Skill tripods, combat effects, Ark Passive effects, class-specific effects, identity state, and dynamic effects are evaluated when relevant.

4. **Compute a final attack-power-like value.**
   - This value is not used as the displayed damage.
   - It is used to answer: "how much did each provider increase this hit?"

5. **Remove each provider and measure the loss.**
   - The model temporarily removes one provider's contribution-bearing stats.
   - It recalculates the final value without that provider.
   - The provider's damage-increase factor is derived from the difference.

6. **Split the real hit.**
   - The real hit damage is divided into a self-only base piece plus contribution pieces.
   - When multiple providers multiply each other, a Shapley-style split shares the interaction instead of giving it all to one provider.

7. **Apply the split to encounter totals.**
   - The receiver keeps the self-only portion of the hit.
   - Each provider receives credit for the portion attributed to their contribution.

---

## DPS, nDPS, and rDPS by example

Suppose Alice deals 100,000,000 observed damage during a 100-second fight.

The contribution model determines:

- 75,000,000 of Alice's observed damage is Alice's self-only damage.
- 15,000,000 is credited to Bard's buffs.
- 10,000,000 is credited to Bob's brand.

Alice's displayed values would be:

```text
DPS   = 100,000,000 / 100 = 1,000,000
nDPS  =  75,000,000 / 100 =   750,000
```

Alice received 25,000,000 contribution damage.

Now suppose Alice also contributed 12,000,000 damage to other players. Her rDPS is:

```text
rDPS = (75,000,000 + 12,000,000) / 100 = 870,000
```

Bard and Bob each receive rDPS credit for the damage they contributed to Alice.

---

## Final damage model used for attribution

The tool does not fully simulate the hidden server damage formula. Instead, it computes a final attack-power-like value that is consistent enough to answer:

> If this provider's contribution-bearing stats were removed, how much weaker would this hit have been?

That final value is built from the player's base stats, the hit context, and the active effects.

### Base attack power

The base attack power component is:

```text
base_ap = sqrt(weapon_power * (1 + weapon_power_percent) * effective_main_stat / 6)
```

where:

```text
effective_main_stat = main_stat * (1 + main_stat_percent)
```

The selected main stat is the largest of Strength, Dexterity, and Intelligence. After the square-root base is computed, a base attack-power multiplier can increase it:

```text
base_ap_after_base_multiplier = base_ap * (1 + base_attack_power_percent)
```

The attack power value that enters the final multiplier chain is then:

```text
attack_power_pre_multiplier = base_ap_after_base_multiplier
                            + self_attack_power_addends
                            + external_attack_power_addends
```

### Multiplicative final chain

For ordinary buff-affected hits, the final value is the attack-power value multiplied by a chain of damage buckets. Conceptually:

```text
final_value = attack_power_pre_multiplier
            * (1 + evolution_damage)
            * (1 + attack_power_rate)
            * (1 + self_identity_or_skill_sub_rate_1)
            * (1 + support_identity_or_skill_sub_rate_2)
            * (1 + self_attack_power_sub_rate_1)
            * (1 + external_attack_power_sub_rate_2)
            * (1 + outgoing_damage_amp)
            * (1 + skill_damage_amplify)
            * (1 + additional_damage_or_skill_damage_rate)
            * (1 + attribute_damage_rate_for_this_hit)
            * (1 + combat_effect_damage_bucket)
            * (1 + move_speed_to_damage_rate)
            * (1 + crit_rate_to_damage_rate)
            * (1 + attribute_amplification_for_this_hit)
            * physical_or_magical_defense_break_bucket
            * front_or_back_attack_bucket
            * critical_expectation_or_actual_crit_bucket
```

The exact buckets used depend on the hit:

- Physical hits use physical defense-break and physical critical-damage amplification buckets.
- Magical hits use magical defense-break and magical critical-damage amplification buckets.
- Back attacks use back-attack amplification.
- Front attacks use front-attack amplification.
- Attribute hits use the matching Fire/Ice/Electricity/Earth/Dark/Holy buckets.
- Non-crit-capable hits skip crit expectation.
- Hyper Awakening hits use the Hyper Awakening damage path instead of the normal buff path.

<details>
<summary>Fine print: additive vs multiplicative buckets</summary>

Most buckets first add together all values inside that bucket, then the bucket multiplies the chain as `1 + bucket_value`. For example, two ordinary additive-damage values of 5% and 7% form a 12% bucket, not `1.05 * 1.07`.

One important exception is the combat-effect damage bucket: multiple values inside that bucket multiply each other. Two combat-effect damage values of 3% and 5% form `(1.03 * 1.05) - 1 = 8.15%`, then that resulting bucket participates in the final chain.

</details>

---

## Critical hits and crit synergy

Contribution attribution uses expected critical damage for crit-capable skills. This is important because a single hit either crits or does not crit, but crit-rate synergies should be credited by their expected value, not by whether the specific hit happened to crit.

For crit-capable hits, the model computes:

```text
crit_rate_used = clamp(total_crit_rate, 0, crit_rate_cap)
```

Then:

```text
full_crit_multiplier = (1 + crit_damage_rate)
                     * (1 + critical_damage_rate_2)
                     * (1 + physical_or_magical_crit_damage_amp)
```

And the expected crit bucket is:

```text
expected_crit_multiplier = 1 + crit_rate_used * (full_crit_multiplier - 1)
```

This makes crit-rate contribution stable over time:

- A crit synergy gets credit even on a non-critical hit, because it increased expected damage.
- A crit synergy does not receive the entire value of a lucky critical hit, because it only increased the chance of that critical hit.
- Crit damage synergies are also valued through the expected critical damage bucket when attribution is calculated.

The tool also tracks several crit-related summaries for analysis, including no-crit damage, all-crit damage, average-crit damage, raw crit-rate-adjusted damage, and capped crit-rate-adjusted damage.

<details>
<summary>Fine print: capped crit and overcap conversions</summary>

Crit rate is clamped before expected crit damage is added. If the player is already at the relevant crit cap, additional crit-rate contribution may receive little or no direct crit-rate credit. Some class or Ark Passive effects convert crit rate or overcapped crit rate into another damage bucket; in those cases, the value can still appear through that converted bucket rather than through the normal expected-crit bucket.

</details>

---

## How contribution factors are calculated

For each provider entity `e`, the tool measures the provider's personal damage-increase factor on the receiver's hit.

Let:

- `F_all` = final attribution value with everyone included.
- `F_without_e` = final attribution value after removing provider `e`'s contribution-bearing stats.

The provider's multiplicative increase factor is:

```text
factor_e = (F_all - F_without_e) / F_without_e
```

Equivalently:

```text
F_all = F_without_e * (1 + factor_e)
```

This `factor_e` is not directly the final damage share when several providers are active. It is the input to the Shapley split described below.

### Why the denominator is `F_without_e`

Using `F_without_e` answers: "How much did this provider increase damage relative to the world where that provider was absent?" This captures multiplicative buffs naturally.

Example:

- Without a brand, a hit would be worth 100.
- With the brand, the same hit is worth 110.

The brand's factor is:

```text
(110 - 100) / 100 = 0.10
```

So the brand is a 10% multiplicative increase in that hit context.

---

## How multiple providers are split: Shapley-style attribution

When only one provider contributes, the split is simple:

```text
self_damage = observed_damage / (1 + factor)
provider_damage = observed_damage - self_damage
```

When multiple providers contribute, their effects interact. If one provider gives 10% and another gives 20%, the combined result is not 30%; it is:

```text
(1 + 0.10) * (1 + 0.20) - 1 = 32%
```

The extra 2% interaction exists because the buffs multiply each other. The tool splits that interaction fairly using a Shapley-style formula.

Let:

- `D` = observed damage for the hit.
- `N` = set of non-zero provider factors.
- `n` = number of providers.
- `f_i` = multiplicative factor for provider `i`.
- `P(S) = product(1 + f_j)` for all providers `j` in subset `S`.

The self-only base piece is:

```text
base = D / product(1 + f_j) for all j in N
```

Provider `i` receives:

```text
share_i = base * f_i * sum over S subset of N without i:
          P(S) * |S|! * (n - |S| - 1)! / n!
```

The final split is:

```text
D = base + sum(share_i)
```

### Example: 10% brand and 20% attack-power support

Observed hit:

```text
D = 1,000,000
```

Provider factors:

```text
brand = 0.10
attack_power_support = 0.20
```

Base/self-only damage:

```text
base = 1,000,000 / (1.10 * 1.20)
     = 757,575.76
```

The Shapley split gives approximately:

```text
brand_share          =  83,333.33
attack_power_share   = 159,090.91
self_only_base       = 757,575.76
```

Total:

```text
757,575.76 + 83,333.33 + 159,090.91 = 1,000,000
```

The attack-power provider receives more credit because its measured factor was larger, but both providers share the multiplicative interaction instead of assigning it entirely to one side.

<details>
<summary>Fine print: zero factors and rounding</summary>

Zero-valued factors are removed before the Shapley split. The formula is exact for the factor list passed into the splitter, but final damage is shown as integer damage, so tiny fractional differences can appear.

</details>

---

## nDPS in detail

nDPS is the receiver's own credited damage after removing contribution credited to other players. It is not a "no buffs" parse. All damage that remains self-owned still counts.

For a player `i`:

```text
self_only_damage_i = self-attributed portion of player i's observed damage
nDPS_i = self_only_damage_i / fight_duration
```

The self-attributed portion includes the player's own damage and the value of effects credited to that same player, including:

- the player's own self buffs;
- the player's own debuffs or amplifications on the boss;
- Atropine Potion and similar self-applied offensive effects;
- Dark Grenade, boss-side damage multipliers, and similar target debuffs are counted as the attacker’s own self damage in nDPS; other target debuffs only affect rDPS when the attribution model credits their value to another player.

nDPS only removes contribution shares credited to other providers. If another player supplied a buff, debuff, synergy, or damage-increasing stat that the model credits to them, that portion leaves the receiver's nDPS and becomes part of the provider's rDPS credit.

If a player receives a lot of support, their nDPS can be much lower than their observed DPS. This is expected: nDPS asks "how much of this player's damage was credited to the player themselves after contribution sharing?"

nDPS is useful for:

- Comparing personal output after external buff credit is removed.
- Understanding how much of a DPS player's raw number came from their own build, uptime, and execution.
- Seeing whether a high raw DPS number was heavily support-amplified.

nDPS is not useful for:

- Judging a support's raid value. Supports typically give damage to others, so their value is better reflected by rDPS and contribution-given views.
- Replacing raw DPS. Raw DPS remains the real damage dealt to the boss.

<details>
<summary>Fine print: when self-only damage can be missing or incomplete</summary>

Self-only damage depends on the tool being able to build a calculated stat state for the receiver. If the receiver's stats are missing, stale, or not yet available, the contribution split can be incomplete. In those cases, observed DPS may still be correct while nDPS/rDPS attribution is less reliable.

</details>

---

## rDPS in detail

rDPS starts from the player's own self-only damage and adds the damage they contributed to other players.

For player `i`:

```text
contribution_given_i = sum of player i's credited shares inside other players' damage splits
rDPS_i = (self_only_damage_i + contribution_given_i) / fight_duration
```

A support's rDPS can be much higher than their raw DPS because most of their raid value appears as contribution to other players' hits.

A DPS player's rDPS can also differ from raw DPS because they may provide synergy, brand-like effects, crit synergy, defense reduction, directional amplification, or other party damage effects.

### What counts as contribution given?

A provider receives contribution credit when their owned stat modification appears in the receiver's final attribution model and removing that provider reduces the receiver's final value.

Common examples:

- Attack power buffs.
- Identity damage buffs.
- Brand or skill-damage amplification debuffs on the target.
- Crit-rate and crit-damage synergies.
- Defense-break style effects represented in the attribution model.
- Directional attack amplifications.
- Attribute amplifications.
- Combat effects that modify damage, crit, crit damage, or evolution damage.
- Dynamic class/Ark Passive effects when they are represented as contribution-bearing stats.

---

## What the major support buckets do

### Attack power buffs

Support attack-power buffs are evaluated from the support's own base attack power and support scaling.

Conceptually:

```text
support_ap_buff_value = support_base_ap * buff_percent * support_scaling
```

The resulting flat attack power is added to the receiver as an external attack-power addend.

Scaling can include:

- The support's base attack power.
- Support-specific attack power amplification modifiers.
- Skill or gem multipliers for the buffing skill.
- Hypothetical support stat adjustments used by efficiency calculations.

### Identity damage buffs

Support identity buffs add damage-rate style stats to the receiver. Their value can scale with:

- The support's Specialization-derived identity scaling.
- The support's identity-buff power stat.
- Relevant skill/gem multipliers.
- The identity skill group used by the buff.

The model treats these as external stat modifications owned by the support, so they can be credited to that support during rDPS splitting.

### Brand / marking

Brand-like effects are evaluated on the target. When the target has a qualifying skill-damage amplification status effect from a provider in the same party, the receiver gains a skill-damage amplification stat owned by that provider.

Brand value can scale with:

- The provider's brand power stat.
- Skill/gem multipliers attached to the source skill.
- The buff's own status effect values.

### Hyper-type support buffs

Certain support buff groups are treated as Hyper-type contribution. They can be separated from ordinary player-buff or target-debuff contribution categories when detailed attribution metadata is available.

<details>
<summary>Fine print: unique groups and priority</summary>

When multiple active buffs share a unique group, only one effective buff from that group is evaluated. The current approximation prefers the lower status effect id, but this is most likely not always correct. Treat overlapping unique-group results as approximate, especially when two versions of a support buff, identity variant, or target debuff coexist briefly.

Support-owned stat modifications also have a lower numeric source priority than default sources. This priority is used for deterministic ordering and can matter in capped or composite calculations, because cap-limited transformations must decide which source consumes limited room first.

</details>

---

## Stat interactions that matter for contribution

### Additive buckets

Most stats are accumulated additively inside their own bucket. If two sources add 5% and 7% to the same additive bucket, the bucket becomes 12%.

Examples of additive buckets include:

- Evolution damage.
- Attack power rate.
- Skill damage rate / additional damage.
- Crit rate.
- Crit damage rate.
- Identity damage buckets.
- Brand / skill damage amplification.
- Attribute damage rates.
- Front/back attack amplification.

### Multiplicative bucket chaining

After each bucket is summed, most buckets multiply the final value as `1 + bucket`. This means separate buckets interact multiplicatively.

Example:

```text
10% brand and 20% attack power bucket => 1.10 * 1.20 = 1.32
```

The 2% interaction is shared through the Shapley split.

### Combat-effect damage bucket

Combat effects that modify generic damage are special: multiple values inside the same combat-effect bucket multiply each other before the bucket joins the final chain.

Example:

```text
3% combat-effect damage and 5% combat-effect damage
=> (1.03 * 1.05) - 1 = 8.15% bucket value
```

### Main stat and weapon power

Main stat and weapon power interact through a square root:

```text
base_ap = sqrt(weapon_power * effective_main_stat / 6)
```

This means a flat increase to weapon power or main stat has diminishing marginal value as the relevant stat grows, and contribution from those stats is context-sensitive.

### Attack-power addends vs attack-power rates

Flat attack-power addends are added before multiplicative rate buckets. Attack-power rates multiply the result after the flat addends are included.

This means a flat support AP buff and an attack-power-rate buff interact multiplicatively, and that interaction is shared by the contribution split.

### Move speed and attack speed conversions

Some passives convert movement speed or attack speed into damage, crit, crit damage, or evolution damage. These conversions are cap-aware. If the conversion is treated as self-owned, it remains part of the receiver's nDPS rather than being credited to whoever supplied the speed.

### Crit-rate-to-damage conversions

Some effects convert crit rate into a damage bucket. The model carries those conversions into the final attribution value. Depending on ownership rules, the resulting damage may preserve the source of the original crit-rate provider or be treated as self-owned.

<details>
<summary>Fine print: composite stat ownership</summary>

Composite stats are stats derived from other stats, such as "move speed becomes damage" or "crit rate becomes damage." Some composite conversions preserve the source of the original stat, which lets another provider receive contribution. Others are treated as self-owned because the conversion is considered part of the receiver's own class, engraving, Ark Passive, or effect logic.

Self-owned conversion examples in the current model include:

- **Weather Artist Storm**: movement speed converted into crit rate.
- **Weather Artist Storm**: attack speed converted into crit damage.
- **Supersonic Breakthrough / Sonic Boom**: movement speed and attack speed converted into evolution damage, including its overcap handling.
- **Raid Captain / Troop Leader**: movement speed converted into damage.
- **MP Furnace / Mana Incinerator**: skill mana cost converted into evolution damage.

These conversions still increase the player's own nDPS when they affect a hit, but they do not give rDPS credit to another player merely because that other player supplied part of the input stat.

</details>

---

## Detailed contribution breakdowns

The top-level rDPS split is by provider: who received credit from a hit. Detailed breakdowns can further explain why that credit happened, such as attack power, identity, brand, crit, defense reduction, attribute amplification, or a class-specific effect.

Use detailed breakdowns to answer questions like:

- "Was most of this support's value from attack power or identity?"
- "How much did brand contribute compared with the AP buff?"
- "Was crit synergy meaningful for this player?"
- "Did this effect matter on the hits that actually landed?"

<details>
<summary>Fine print: detailed totals</summary>

Detailed source totals can differ slightly from the top-level player total because attribution may involve additional per-stat allocation and integer conversion. The top-level player split is the canonical basis for nDPS and rDPS.

</details>

---

## Accuracy and limitations

### Complete stats are required

rDPS and nDPS attribution requires the receiver's calculated stats and enough provider metadata to know who owns each modification. If inspect data, skill data, or buff owner snapshots are missing, observed DPS can still be correct while contribution attribution is incomplete.

### Attribution is model-based

The game reports final damage, not "who caused which percent." The tool uses the best available stat model to split the real damage. This is more accurate than uptime-only accounting, but it is still an attribution model.

### Buff uptime is not the same as contribution

A hit can be counted as happening under a buff even if that buff does not produce a contribution share in the split. Uptime tells you "the effect was present." Contribution tells you "the effect mathematically increased the modeled final value and was credited."

### Crit RNG is smoothed

Crit synergy is credited by expected value. This prevents one lucky crit from assigning too much value to a crit-rate provider and prevents one unlucky non-crit from assigning zero value to that provider.

### Caps can hide contribution

If a stat is capped, extra value beyond the cap may receive little or no direct credit unless some other mechanic converts the overcap into a different damage bucket.

### Rounding can create tiny differences

Contribution shares are computed as real-valued proportions and shown as integer damage. Small fractional parts can be lost. This is normal and should not be interpreted as missing damage.

### Untracked or non-party entities

Only tracked providers can receive contribution credit. If an effect comes from an untracked entity or the owner cannot be resolved, the damage may remain self-attributed or appear incomplete in detailed breakdowns.

---

## Practical interpretation guide

### For DPS players

- Use **DPS** to see real damage dealt to the boss.
- Use **nDPS** to estimate your own credited output after removing credited support/synergy value from other players.
- Use **rDPS** to include your contribution to others.
- If DPS is much higher than nDPS, you benefited heavily from other players' contributions.
- If rDPS is higher than DPS, you provided more credited raid value than you received.

### For supports

- Raw DPS is usually not a good value measure.
- rDPS better reflects your offensive raid value because it includes damage you gave to other players.
- Detailed breakdowns can separate attack power, identity, brand, Hyper-type contribution, and other sources when metadata is available.
- Uptime views are still useful, but contribution views answer a different question: "how much damage did this actually add?"

### For comparing players

Use the right metric for the question:

| Question | Best metric |
|---|---|
| Who dealt the most real boss damage? | DPS / observed damage |
| Who produced the most personal damage after external credit is removed? | nDPS / self-only damage |
| Who produced the most total raid damage value? | rDPS |
| Which support source added the most damage? | Detailed contribution breakdown |
| Was a buff active often enough? | Uptime / under-buff damage |

---

## FAQ

### Why is my nDPS lower than my DPS?

Because part of your observed damage was credited to other players' buffs, debuffs, or synergies. Raw DPS shows real damage dealt. nDPS removes credited external contribution, but it still includes your own self-owned buffs, debuffs, consumables, and effects.

### Why can a support have high rDPS but low DPS?

Because rDPS includes damage that the support caused other players to deal. A support's own attacks may be low, but their buffs and debuffs can add large amounts of damage to teammates.

### Why does contribution not equal buff uptime?

Buff uptime only says an effect was present. Contribution depends on whether the effect increased the modeled final value of actual hits, how large those hits were, whether the stat was capped, whether the hit could benefit from it, and how it interacted with other active effects.

### Why does crit synergy get credit on non-crits?

Because the model uses expected critical damage. A crit-rate buff increases expected damage whether or not a specific hit crits.

### Why did a buff receive little credit even though it was active?

Possible reasons:

- The affected stat was capped.
- The hit type could not benefit from that stat.
- The buff overlapped with another buff in the same unique group.
- The provider or receiver stats were incomplete.
- The effect was tracked as uptime but not converted into a contribution-bearing stat.
- The hit was Hyper Awakening or otherwise not affected by normal buffs.

### Why do detailed source totals sometimes differ slightly from top-level contribution?

Detailed source totals can involve additional per-stat allocation and integer conversion. The top-level player split is the canonical nDPS/rDPS basis. Detailed groups are for explanation and analysis.

---

## Minimal mental model

A good way to remember the whole system is:

```text
Raw DPS answers: "How much damage did you deal?"
nDPS answers:   "How much of your damage was credited to you?"
rDPS answers:   "How much raid damage value was credited to you?"
```

Or, in damage terms:

```text
observed_damage = self_only_damage + contribution_received
rDPS_damage     = self_only_damage + contribution_given
nDPS_damage     = self_only_damage
```

Everything else in the system exists to answer one hard question as fairly as possible:

> When several buffs and stats multiply each other, who should receive credit for the damage?

The answer used here is a Shapley-style split over measured provider damage-increase factors, applied to real observed damage.
