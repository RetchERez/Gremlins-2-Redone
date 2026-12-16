# Gremlins 2: Redone v1.0

By **RetchERezzed**

A balanced Vanilla+ quality-of-life hack for Gremlins 2: The New Batch (NES). Redone improves airborne controls, weapon access and shopping while preserving the original campaign and challenge. It is not an easy-mode patch.

![Weapon switching and firing gameplay](media/Gremlins_2_Redone_v1.0_Gameplay_Weapons.gif)

Actual Stage 2-1 footage: firing both available weapons and cycling with Select.

## Download

**Final v1.0 build (R67 code, R68 verification).** The older R65 and R67 candidate archives are historical and superseded.

[Download Gremlins 2: Redone v1.0](Gremlins_2_Redone_v1.0_R67_Final.zip) (IPS, BPS, readme and QA notes).

## Features

- Move more freely while attacking in midair without changing the original jump and platform mechanics.
- Press **Select** to cycle weapons already unlocked through normal stage progression. One switch per fresh press, with guards during incompatible actions and all four boss encounters. Native stage entry restores the proper boss weapon.
- Buy multiple items in a single shop visit.
- Prevent wasteful purchases when health, extra lives, balloons or upgrades are at their native caps.
- Restore the correct four-heart maximum after losing a life when the health upgrade is retained.
- Preserve native weapon progression, passwords, stages, enemies, bosses, graphics, music and shop prices. No global damage or drop-rate changes.

## Installation

1. Back up your own clean Gremlins 2: The New Batch (USA) NES ROM (393,232 bytes, including the iNES header).
2. Extract the ZIP and apply **one** patch, preferably BPS, with a compatible ROM patcher.
3. Confirm the patched checksum and begin a fresh game. Do not stack patch formats or reuse unmodified-ROM save states.

| ROM | CRC32 |
|---|---|
| Original USA iNES | `2A85E450` |
| Original payload (without header) | `0ED96F42` |
| Redone v1.0 | `D2A4E6D7` |

Original SHA-256:
`504fddf8e5429c16632662c3a042c71532c692e8651a482208e2868f075dcac9`

Patched SHA-256:
`d879fb81b82ff8cfe5d4d24dbc5bc84e51bdf38942f5abcaa8a654fdbdb9cf56`

## Gameplay screenshots

![Stage 1-1](media/01_stage_1_airborne.png)
![Stage 1-2](media/02_stage_1_2_enemies.png)
![Stage 2-2](media/03_stage_2_platforms.png)
![Stage 3-1](media/04_stage_3_combat.png)
![Shop](media/05_shop.png)
![Stage 5-1](media/06_final_stage_conveyors.png)

## Verification and known limitations

- R66 supplemental firing/rendering QA: all five native default weapons produced pixel-identical original/patched attack footage (96 consecutive frames per weapon). All five weapons also visibly fired after controller-only cycling on Stage 5-1. See [Weapon Rendering QA](Weapon_Rendering_QA.txt). The 120 approved GIF source frames were rechecked against R67 and match exactly.
- R65: all nine native password starts recreated from power-on with exact fixture RAM and save-state hashes.
- Complete weapon cycles, held Select behavior, deterministic regression and mixed-input stress tests verified.
- Native-funds consecutive shop purchases and cap/affordability checks verified. Paired original/patched tests verified upgraded life-loss recovery and targeted airborne movement.
- IPS/BPS rebuild equivalence verified; 258 PRG bytes changed, header and CHR preserved.
- R67 reran the full R65 suite in FCEUX libretro (SVN) 1a4f550d; earlier Mesen 2.2.1 testing retained. Physical hardware untested.
- R68: FCEUX 2.2.2 reproduced the original controller movie across 25,400 observed frames. All 13 native progression transitions reproduced on R67 from original controller-derived checkpoints, twice with identical traces and final state hashes.
- R68: controller-only late-stage checkpoint replays reached Mohawk and the final boss; Mohawk's concluding combat, reward/progression, and the final boss's concluding combat and ending also passed from controller-derived original checkpoints. No RAM writes or forced stage transitions in these tests.
- R67 boss guard: all four boss stages retain their intended native weapon under repeated Select inputs; native boss re-equipping verified. Full earlier late boss victories used assisted-entry fixtures and are labeled as such.
- No confirmed release-blocking patch defect remains. Full natural R67 routing from the starts of 4-2 and 5-1, an uninterrupted patched campaign, and physical hardware remain unverified. Original vanilla TAS inputs diverge on parts of the mod. See [final QA summary](R68_Final_QA.txt).

AI-assisted development and testing. The archive contains patches and documentation only; no ROM, BIOS, emulator or original game assets are distributed.

## Credits

RetchERezzed: project design and modifications.

Original game: Sunsoft.

Walkthrough and research references are included in readme.txt.
