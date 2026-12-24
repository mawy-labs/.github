# Research & Evaluation Standards

Mawy Labs publishes open speech and language research for Turkmen. We care more about honest, reproducible evidence than impressive-sounding numbers.

## Sealed held-out evaluation

- **Never tune on test or sealed audio.** No training, prompt design, checkpoint or hyperparameter selection, threshold tuning, or early stopping on held-out/sealed test sets. Use a separate validation split for decisions.
- **No cherry-picking.** Report all evaluated clips and speakers according to the predefined protocol. Never headline results by selecting only studio clips, clean subsets, or flattering speakers.
- **Keep sealed sets sealed.** Do not release sealed evaluation audio in public repos, and do not repeatedly query a sealed benchmark with new variants until you find a win — repeated test-set evaluation overfits the benchmark.
- **Disclose overlap.** If a test source may overlap with training data — including base-model pre-training data such as Common Voice or web audio — say so explicitly and interpret those numbers with care.

## Reporting results

- Report **WER** and **CER** together, and state the **text normalization** used (Unicode normalization, casing, punctuation/symbol handling, numerals, etc.).
- State the **split/source name, clip count, and speaker count** when available. Prefer per-source breakdowns over a single blended number.
- Include **confidence intervals** where possible (for example, a paired bootstrap over clips or speakers) and note the sample size they are computed over.
- Report **decoding settings** alongside the numbers: beam size, prompts/task tokens, temperature, and length or repetition settings.
- Do not compare across papers, models, or languages unless normalization, splits, and decoding are comparable. If they differ, say so.

## Reproducibility checklist

For any reported result or released model, provide as much of the following as applies:

- **Data manifest:** dataset name/version, source URLs or HF repo, split definition (ideally speaker-disjoint), filtering, and the exact clip list or hash where possible.
- **Seeds:** random seeds for training and sampling, and whether runs were repeated.
- **Checkpoint and version:** base model and revision, trained checkpoint tag, merge or quantization step.
- **Decoding parameters:** beam, temperature, prompts, normalization, VAD/segmentation settings.
- **Hardware and runtime:** GPU/CPU used, precision/quantization (FP16, INT8, 4-bit), batch size, inference engine and version (e.g., PyTorch vs CTranslate2).
- **Evaluation code:** a link to the script or notebook so others can rerun it.

## Honest reporting

- State **failure modes and limitations**: noisy or overlapping speech, dialect and accent coverage, speaker imbalance, code-switching, long audio, hallucination, and so on.
- **Negative results are welcome.** A clear "this didn't work, and here is why" is a valuable contribution.
- Call out **base-model contamination** explicitly. For example, Whisper or OmniASR base models may have seen Common Voice or web audio during pre-training, so scores on those sources may not reflect truly unseen data.
- Separate **measured** numbers from expectations. Prefer "our best result so far in our tested setting" over blanket claims.
- Do not claim "first", "state of the art", or benchmark superiority without a documented, fair comparison and evidence.

## Model and dataset card standards

Every published model or dataset should document:

- **License:** for the release, plus all inherited terms from base models and source datasets.
- **Base model:** exact upstream name and revision, its license, and what was changed.
- **Provenance:** data sources, consent/licensing basis, collection and processing pipeline, filtering, and de-identification.
- **Gated access:** how to request access, what terms apply, and why the gate exists.
- **Limitations:** supported languages and dialects, domain gaps, known biases, hardware constraints, and possible misuse.
- **Evaluation summary:** the held-out tests run, per-source WER/CER or task metrics, and caveats.
- **Rights:** a pointer to [DATA_RIGHTS.md](https://github.com/mawy-labs/.github/blob/main/DATA_RIGHTS.md); nothing is published without clear rights.

Maintainers may ask for revisions or decline claims that cannot be backed by evidence or reproducible evaluation.
