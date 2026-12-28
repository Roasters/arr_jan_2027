# RICA demo

Open index.html with the accompanying files in place. The static demo includes nine models, three relations, a common-onset overlap comparison, and sequential gap sweeps. All scores come from saved runs.

The model and prompt selectors in Audio examples and model scores control the 15 illustrative examples. margins.csv has 270 four-prompt mean caption rows. per_prompt_margins.csv has 1,080 individual-prompt rows. scores.json includes the world orientation and full-precision local scores.

model_results.csv includes all 117 aggregate model-condition rows. The sweep CSVs give within-pair changes, uncertainty, baseline and instruction terms, and transitions between crossover outcomes. Intervals are nominal paired 95% bootstrap intervals over base pairs.

The five listening pairs were selected for signal quality and source diversity before examining model scores. manifest.json and samples.csv describe the fixed-contrast sequential examples. listening_examples.json indexes the comparison clips and source WAV checksums. listening_scores.json contains the scores for these clips in every condition, for all nine models. audio/ contains PCM16 playback copies at their rendered gain. original_audio/ contains the original floating-point samples for the same examples.

Recordings derive from ESC-50 (Karol J. Piczak, 2015). See https://github.com/karolpiczak/ESC-50 for the dataset and recording attribution. source_pairs.jsonl identifies the ten original recording files and their ESC-50 folds. SHA256SUMS covers the files in this package.
