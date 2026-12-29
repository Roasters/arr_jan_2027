# Salience Is Not Grounding: RICA demo

**When an audio-language model correctly describes "the louder sound", did it follow the instruction, or did it already favor the loud sound?**

This interactive page lets you listen to the test clips behind the Relational Instruction Control Audit (RICA) and see how nine open-weight audio-language models scored them.

## The idea

Each example has two clips, called **worlds**. Both contain the same two sounds, but their roles are swapped. For instance:

| | Louder sound | Quieter sound |
| --- | --- | --- |
| One world | a helicopter | ocean waves |
| Other world | ocean waves | a helicopter |

We keep one caption fixed, such as "a helicopter", and measure how likely the model finds it in each world under two opposite instructions:

- **"Describe the sound that is louder than the other sound."** The caption should score higher in the world where the helicopter is louder.
- **"Describe the sound that is quieter than the other sound."** The caption should score higher in the world where the helicopter is quieter.

A model that follows the instruction switches its preferred world when the instruction is reversed. A model that simply favors the prominent sound prefers the same world both times, so it is right once and wrong once.

The demo covers three relations:

| Relation | Opposite instructions | Difference between the sounds |
| --- | --- | --- |
| Loudness | louder / quieter | 12 dB |
| Duration | longer / shorter | 1.6 s (2.4 s and 0.8 s) |
| Order | first / last | which sound comes first |

Loudness and duration also come in two variations: **overlap**, where both sounds start together, and **gap sweeps**, where the difference is made smaller or larger.

## Using the demo

Download or clone the whole repository and open `index.html` in a browser. Keep the other files in place so that the audio can play. Nothing needs to be installed, and no model runs in the page: all scores were computed beforehand.

1. Go to **Audio examples and model scores** and choose a model.
2. Play both worlds of an example at the same volume. Try to tell which sound has which role, then open **Reveal expected targets** to check.
3. Choose the caption to score and see whether the model prefers the correct world under each instruction.
4. For loudness and duration, change **Condition** to hear and compare the overlap and gap-sweep versions of the same sounds.

The tables at the top of the page show results over the full set of 108 sound pairs, not just the five pairs you can listen to.

## Reading the scores

| Symbol | Meaning |
| --- | --- |
| `m+` | Preference for the correct world under the first instruction of the pair (louder, longer, first). Above zero is correct. |
| `m−` | The same for the opposite instruction (quieter, shorter, last). Above zero is correct. |
| `C` | Strict crossover: 1 if both `m+` and `m−` are above zero, otherwise 0. |
| `G` | `m+` + `m−`: how far reversing the instruction moves the preference in the intended direction. |
| `b` | The preference the model already has when it is only asked to caption the audio. |
| `ρ+`, `ρ−` | How much each instruction shifts the preference toward its correct world. |

These are linked by `m+ = b + ρ+` and `m− = −b + ρ−`.

**Example.** Choose SALMONN, Loudness example 1, and the caption "a helicopter":

- Asked for the louder sound, `m+` = +0.65, which is correct.
- Asked for the quieter sound, `m−` = −0.43, which is wrong.
- The instruction did help (`ρ−` = +0.25), but not enough to overcome the model's initial preference for the louder helicopter (`b` = +0.68). The page labels this **Same world preferred**, and `C` = 0.

Scores are differences in log likelihood, in nats per caption token. They are not probabilities or confidence values. By default, they are averaged over four wordings of each instruction.

The tables also report **direct A/B accuracy**. Here the model hears one clip and is asked which of the two named sounds fits the instruction. This checks whether it can tell the sounds' roles apart at all.

## Files

You only need these if you want to look at the data behind the page.

**Audio**

| Path | Contents |
| --- | --- |
| `audio/` | All clips played on the page (16-bit WAV) |
| `original_audio/` | Original floating-point WAVs for the main loudness, duration, and order examples |

**Scores for the listening examples**

| Path | Contents |
| --- | --- |
| `margins.csv` | Scores for the 15 main examples, averaged over the four instruction wordings |
| `per_prompt_margins.csv` | The same scores for each wording separately |
| `scores.json` | The same scores at full precision, including the raw values for each world |
| `listening_scores.json` | Scores for the loudness and duration clips in every condition, including overlap and gap sweeps |

**Results over all 108 sound pairs**

| Path | Contents |
| --- | --- |
| `model_results.csv` | Results for every model and condition |
| `gap_decomposition.csv`, `gap_decomposition.pdf` | How `b`, `ρ+`, `ρ−`, and `G` change with the gap, as a table and as plots |
| `paired_scale_changes.csv` | Change from the smallest gap to each larger gap, with 95% intervals |
| `gap_crossover_transitions.csv` | Captions that gained or lost strict crossover between the smallest and largest gaps |

The intervals are paired bootstrap intervals over sound pairs, without correction for multiple comparisons.

**Descriptions of the examples**

| Path | Contents |
| --- | --- |
| `manifest.json`, `samples.csv` | Sounds, roles, instructions, and audio paths for the main examples |
| `listening_examples.json` | Index of the loudness and duration clips in every condition |
| `source_pairs.jsonl` | The ESC-50 recordings used in each example |
| `SHA256SUMS` | Checksums; run `shasum -a 256 -c SHA256SUMS` to verify the files |

## About the audio

The five listening pairs were chosen for signal quality and variety of sounds, without looking at model scores.

All recordings come from [ESC-50](https://github.com/karolpiczak/ESC-50) (Karol J. Piczak, 2015). See that repository for license terms and the attribution of individual recordings.
