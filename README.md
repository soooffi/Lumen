# Lumen — VLM-Based Multi-Agent System for Pill Recognition in Elderly Care

Recognizing medications directly on their **original commercial packaging**, using a
multimodal Vision Language Model constrained by a persistent spatial context map, on
low-cost edge hardware.

This repository hosts the research paper behind the project.

📄 **[Read the paper (PDF)](./Paper .pdf)**

Authors: **Sofia Grumelli**, **Anthony Gerardo Giuliano** — Politecnico di Milano

---

## Abstract

We present a multi-agent system for supporting medication management in elderly care,
combining low-cost edge acquisition (an ESP32-S3 with an embedded camera and a proximity
sensor, under 10 EUR), a persistent spatial context map, and a LangGraph-orchestrated
workflow of specialized cognitive agents built around a multimodal Vision Language Model
(Gemini 2.5 Flash). The system recognizes medications directly on their original commercial
packaging — with no dispenser and no repackaging — and communicates recognition certainty
to the patient through an empirically calibrated LED indicator. On real acquisitions,
constraining the VLM to the closed set defined by the context map raises identification
accuracy from [53.6%] to [75.0%] (against [7.1%] for a Tesseract OCR baseline), and a
safety-oriented confidence threshold, validated by cross-validation, yields a reliable
region with no misidentifications.


---

## Why it's different

Existing approaches each miss part of the problem:

- **Smart dispensers** require decanting every drug into dedicated trays and become
  obsolete the moment therapy changes.
- **Reminder apps** record what the patient *confirms*, not what actually happened.
- **Camera-based pill recognition** works on individual tablets extracted from the
  packaging, not on the original box the patient actually handles.

Lumen observes **the retrieval event itself** — which box left the container, and when —
on the original packaging, with a closed-set context map that makes recognition reliable.

## System overview

A three-layer architecture, each layer matched to the computing power available and to the
sensitivity of the data it handles:

- **Edge layer — senses & acts.** A motion sensor detects a retrieval event; an embedded
  camera captures a frame burst. Event-driven, not continuous recording.
- **Orchestration layer — decides.** Four specialized agents run as a fixed LangGraph state
  graph over one shared typed state: **Vision** (identify), **Position** (locate),
  **Schedule** (verify against the therapy plan), **Safety** (assign a risk level with a
  written motivation).
- **Cloud layer — heavy vision.** A Vision Language Model reads the packaging, supported by
  the persistent spatial context map; an LED makes uncertainty visible to the patient.

## Key ideas

- **Spatial context map.** A 3×3 grid plus stacking depth turns an open-world problem
  ("which of thousands of medicines is this?") into a closed-set one ("which of the few
  boxes in this container is this?"), improving accuracy with no model change.
- **Calibrated trust.** In medication, a confident wrong answer is worse than no answer.
  Every reading carries a confidence score; the trust threshold is fixed from data, and
  below it the system returns UNKNOWN rather than an invented name.

## Tech stack

`ESP32-S3` · `OV2640 camera` · `PIR sensor` · `Status LED` · `Python` · `LangGraph` ·
`Gemini 2.5 Flash`

## Status

Working prototype, validated on real acquisitions of original commercial packaging.
This is a proof of concept; the full multi-agent pipeline and additional container layouts
are being validated end to end, and on-device (edge) visual reasoning is in development.


