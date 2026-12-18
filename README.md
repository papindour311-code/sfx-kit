# sfx-kit — The Chronicles of Aetheria

Sound effects for the AI anime series **The Chronicles of Aetheria**. Story from [`artcraft/canon`](https://github.com/papindour311-code/artcraft/tree/main/canon); pipeline, IDs and specs in [`PRODUCTION_CONVENTIONS.md`](PRODUCTION_CONVENTIONS.md).

## Contents

| Path | What |
|---|---|
| [`catalog/catalog.md`](catalog/catalog.md) | Every recurring sound with its ID and a generation prompt |
| [`catalog/ambiences.md`](catalog/ambiences.md) | Background ambiences for each place |

## Why a catalog

The same sound must always mean the same thing. When Kael senses Aether, viewers should **hear** it before they see it, in episode 3 and in episode 73. So each recurring sound gets one ID and one file, reused everywhere.

## IDs

`{FAMILY}_{NAME}_{variant:02}` — for example `MAG_AETHER_SENSE_01`.

| Family | Meaning |
|---|---|
| `MAG` | Magic |
| `DRG` | Dragons |
| `CRT` | Other creatures |
| `WPN` | Weapons and combat |
| `FOL` | Foley (footsteps, cloth, objects) |
| `UI` | Transitions and accents for the edit |
| `AMB` | Ambiences (see `ambiences.md`) |

## Workflow

1. Generate the sound with its prompt (AI SFX tool) or find it through `openverse-api` (openly licensed).
2. Export WAV 48 kHz, trim silence, name the file by its ID: `MAG_AETHER_SENSE_01.wav`.
3. Keep the audio files in your asset storage (they are too large for git); list where each comes from in the **Source** column.
4. In the edit file (`opencut`), refer to sounds by ID.

## Family-friendly rule

Impacts and creatures can be powerful, but no gore sounds (no flesh, bone breaks or screams of pain).
