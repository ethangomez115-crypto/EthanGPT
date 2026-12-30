# EthanGPT Roadmap

This roadmap describes intended work, not completed features. Items should be checked off only after implementation and verification.

## Current project direction

EthanGPT is an educational, phone-friendly experiment. Its documented offline language model is a count-based N-gram model. It should not be described as a neural transformer or compared with large language models as if it had equivalent capabilities.

## Near term

- [ ] Add automated tests for byte-pair tokenizer encode/decode behaviour.
- [ ] Add tests for N-gram training, checkpoint save/load, and deterministic inference.
- [ ] Document dataset format, preprocessing, and reproducible training steps.
- [ ] Add clear error messages for missing or malformed model files.
- [ ] Add a small, redistributable sample corpus with source and license notes.
- [ ] Document Android/Python parity checks for tokenizer test vectors.

## Medium term

- [ ] Add a benchmark script reporting runtime, memory use, and corpus size.
- [ ] Add model evaluation examples with clearly stated limitations.
- [ ] Improve accessibility and usability of the chat interface.
- [ ] Add a safe import/export format for user-created training text.
- [ ] Add CI checks for Python tests and formatting.

## Longer term research

- [ ] Explore a genuinely neural, small transformer as a separate experimental backend.
- [ ] Compare model quality and resource use against the current N-gram baseline.
- [ ] Investigate quantization and memory-efficient inference for Android.
- [ ] Publish reproducible experiment notes and results.

## Definition of done

A roadmap item is complete only when the code or documentation is present, the relevant checks have been run, and the README accurately describes the result.