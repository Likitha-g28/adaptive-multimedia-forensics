# Adaptive Multimedia Forensics

An ongoing research project exploring an explainable, multi-agent approach to detecting AI-generated and manipulated media.

## Project Overview

This project investigates how multiple specialised analysis agents can work together to assess whether a media file may be AI-generated or manipulated. Rather than relying on a single detection model, the proposed approach combines evidence from different checks and aims to make the resulting assessment easier to interpret.

The project focuses on analysing images, video and audio, with an emphasis on understanding how individual agents contribute to the overall assessment.

## Research Objectives

- Explore a multi-agent approach to multimedia authenticity analysis.
- Combine evidence from different types of media analysis.
- Make system decisions more interpretable by presenting agent-level evidence.
- Study how the overall result changes when an individual agent is unavailable or excluded.
- Investigate the reliability and stability of detection under changes such as recompression or re-sharing.
- Examine how well the approach generalises to media from generators not used during development.

## Approach

The system is being developed around several complementary analysis components, which may include:

- Semantic analysis:examining high-level visual or semantic inconsistencies.
- Spatial analysis: identifying suspicious regions within an image or video frame.
- Temporal analysis: examining consistency across video frames.
- Audio analysis: assessing audio characteristics and potential signs of manipulation.
- Metadata analysis:considering available file metadata as supporting evidence.

The outputs of available components are intended to be combined into an overall assessment. The project also investigates explainability, including how individual components influence the final result.

## Repository Contents

The repository may include the following components as development progresses:

- `notebooks/` — experiments, evaluation and analysis.
- `pipeline.py` — entry point for the detection pipeline.
- `xai.py` — explanation and report-generation components.
- `data/` — data manifests and reference information, where sharing is permitted.

Only files that are appropriate for public release are included in this repository. The research implementation and experimental work are still in progress.

## Development Status

**In progress.** The system and its evaluation are under active development. Features, experiments and results may change as the research progresses. This repository is intended to provide an overview of the project and selected public materials; it does not represent a completed research release.

## Technologies

The project uses Python. Specific frameworks, libraries and model components will be documented here as the implementation is finalised.

## Notes

- Do not assume that every analysis component or feature described above is already implemented.
- Any datasets or third-party resources used in the project remain subject to their respective access and usage terms.
- Unpublished research details and materials that are not approved for public release are not included.
