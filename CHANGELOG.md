# Changelog

## 0.2.9 (2026-12-20)
- In-game manual: a Controls page with keyboard and controller. The two test keys are keyboard only; with a controller, use the buttons in MCM > Chemistry > Debug.

## 0.2.8 (2026-12-03)
- An in-game manual for Wiki Framework (F1): how a pair is chosen, how to make scenes rarer or turn them off, and every setting with your current values. Without Wiki Framework it does nothing.

## 0.2.7 (2026-11-15)

- **Installs from collections again.** The installer refused when Rapport was installed but not yet ticked, which is how collections install.

## 0.2.6 (2026-11-09)

- **Vulgar Settlers & Visitors, through Rapport.** With VSV installed, Chemistry pairs its visitors and settlers instead, so orientation, personalities, consent and private spots apply. VSV's menu still decides who and when. MCM: Visitors.
- Turn "Visitor scenes through Rapport" off before removing Chemistry, or VSV stays switched off.

## 0.2.5 (2026-11-04)

- **Rarer.** At most one scene every 6 game hours, anywhere (MCM: Between scenes). Before, the
  more people were around, the more often some pair said yes.
- **Raiders are the exception**: they skip that wait and the crowd, and like each other more.
- **Crowds put people off.** Each onlooker past Rapport's crowd tolerance costs a pair, except in
  their own home.
- **Never mid-conversation.** Nobody talking with you, or in the scene you are in, is picked.

## 0.2.4 (2026-10-08)

- **Servitrons are always willing.** Nothing in Chemistry holds one back: not her own
  faithfulness, a persona clash or shyness. Her partner still has their own reasons. Needs
  Rapport 0.2.19 or newer, which brings Servitrons into everyday life; with an older Rapport,
  Chemistry works as before.
- **Installs with a FOMOD** in Vortex or MO2, which checks for Rapport and AAF first.

## 0.2.3 (2026-09-27)

- **Chemistry.esp is a light plugin** and no longer takes a load-order slot. Its one quest sits
  at 0x800, inside a light plugin's range, so nothing else changes.
- **Runs on the Anniversary Edition too**, through Rapport 0.2.3, which is one DLL for 1.10.163
  and AE 1.11.x and now needs Runtime Database. Chemistry itself is scripts only.

## 0.2.2 (2026-09-26)

- **Not during the game's opening.** Chemistry picks nobody from character creation through
  pre-war Sanctuary and Vault 111, and starts when you leave the vault. This fixes the report of
  frozen Vault 111 dwellers pairing up. The rule is Rapport 0.2.2's, so it holds for any mod built
  on Rapport. Alternate starts and MS Skip Prewar Sanctuary work as expected.
- **Start now.** If an unusual alternate start means nothing ever started, the MCM page's
  "Start now" starts Chemistry, Rapport and the mods built on it, in that save. Needs Rapport 0.2.2.

## 0.2.1 (2026-09-25)

**Requires Rapport 0.2.1.** Against an older Rapport, Chemistry stays idle and says why, as before.

- **Your MCM settings always apply.** Chemistry used to read them through MCM's own store, which on
  some loads answered as if nothing was set, so Chemistry ran on its built-in numbers. It now reads the
  settings files itself, through Rapport 0.2.1, and falls back to each built-in value only when neither
  your MCM file nor the shipped one names that setting.
- **Pairs respect orientation.** Rapport 0.2.1 never offers a pair who would not want each other, so
  neither does Chemistry.
- **Your lover is spoken for.** Someone who is your lover through Overture now pays the same
  faithfulness cost as a married NPC when Chemistry pairs them with anyone else, and if it happens
  anyway it's recorded as an affair. On by default, with a switch in MCM (Personas). Needs Rapport
  0.2.1.
- **Your own scene comes first.** While Rapport holds its scene slot for a scene you asked for
  (Overture), Chemistry sits the pass out instead of asking for one it would be refused. With Rapport
  0.2.1, nobody who is talking to you is picked either: Rapport checks again at the moment it asks.
- **A moved slider can no longer switch autonomy off.** Chemistry used to take any saved poll
  interval as proof that MCM had read its settings. With the settings file missing, and only that one
  slider ever moved, every other setting read as "off", and autonomy stopped by itself. The proof is
  now a marker in the settings file that no slider can fake.

## 0.2.0

**Requires Rapport 0.2.0.** Chemistry checks it on load. Against an older Rapport it stays
idle, logs one line per load, and leaves Rapport's own trigger alone. Once Rapport is updated,
the next load brings autonomy back.

- **Relationships decide more.** A pair's bond from Rapport's store adds up to ±0.45, and
  the game's own relationships count before a first scene: a married couple starts close,
  and enemies pay.
- **Personas.** Kindred spirits pair a little more readily, and romantic and vulgar clash.
  In a crowd, vulgar types like an audience and reticent ones hold back. In the open, a
  vulgar one doesn't take it slow.
- **Faithfulness.** Someone married or courting pays for straying, in proportion to how
  faithful they are. When they stray anyway, it is recorded as an affair.
- **MCM menu.** Every tunable, with an on/off switch for autonomy. MCM stays optional.
- **Narrated.** With Rapport's Narrator, every scene Chemistry starts says why, including
  Chemistry's own share of the score.
- **Fixes.**
  - If MCM is installed but Chemistry's settings are missing, the built-in defaults now apply.
    Autonomy used to switch itself off silently.
  - The poll interval can't go below 20 seconds (a setting of 5-15 now reads as 20), because
    a pass can take seconds.
  - A pair is never judged from two different candidate lists read half before and half
    after Rapport refreshed them.
  - After a restart, Rapport's built-in trigger no longer runs alongside Chemistry.
  - A pair can no longer be judged with another pair's crowd count.

## 0.1.0

First release.

NPC autonomy for [Rapport](https://www.nexusmods.com/fallout4/mods/109219): adult NPCs
occasionally start AAF scenes with each other, because they chose to rather than because a
perk was sprayed on them.

Rare and per actor (24 game hours each, not per pair), no global rate and no quota, couples
can emerge but are capped, and whose place it is decides how unhurried the scene gets. A
crowd is prohibitive; two onlookers cost nothing. It stops asking the NPC who always says
no, and every pass explains in the log what it saw and what it decided.
