# Deterministic Acoustic-to-DAW Orchestration: Closed-Loop Prosody Scoring and Mechanistic Auditing via Zero-Float Base-243 Speech Primitives and MCP

**Authors:** Borealiscodes  
**Repositories:** `Borealiscodes/pq-ableton-bridge` · `Borealiscodes/tinyasr-spqt-pq` · `Borealiscodes/ableton-mcp-server`  
**Status:** Technical Preprint — Turn 1 (`v0.1.0-draft`)  

---

> **Disclaimer:** This document is a conceptual architectural blueprint and technical research roadmap. The systems, workflows, and primitives described herein are designed strictly as deterministic LLM tooling to assist with acoustic auditing, technical orchestration, and engineering scaffolding—never to replace human creativity, musical artistry, or lived storytelling.


## 1. Abstract

Modern AI-assisted audio pipelines suffer from two structural limitations: **cross-hardware floating-point non-determinism** in edge speech models, and **open-loop generative Digital Audio Workstation (DAW) workflows** that manipulate musical arrangements without awareness of vocal prosody or acoustic masking. We introduce **`pq-ableton-bridge`**, a zero-cloud, deterministic orchestration layer coupling **`tinyasr-spqt-pq`**—a zero-floating-point (`FP_OPS = 0`), Base-243 ternary speech recognition and rational ($p/q$) prosody extraction engine—with **`ableton-mcp-server`**, a 97-tool local Model Context Protocol (MCP) interface for Ableton Live 12. 

The bridge operates as a closed, bi-directional control loop:
1. **Forward Loop (DAW $\rightarrow$ Audit):** Ableton Live acts as a programmatic, write-verified acoustic testbed to synthesize calibrated noise floors, spectral shifts, and multi-speaker perturbations, enabling automated white-box mechanistic auditing (Gates M1–M3) of quantized speech models.
2. **Reverse Loop (Prosody $\rightarrow$ Score):** Exact rational Valence-Arousal-Dominance tags (`qt:xx`), AMDF pitch contours, and Q15 energy envelopes extracted by `QuantTern` drive deterministic arrangement markers, offline groove generation, and spectral unmasking inside Live.

By replacing heuristic floating-point audio triggers with exact integer/rational telemetry and per-tick readback-verified DAW mutations, `pq-ableton-bridge` provides a falsifiable, zero-drift foundation for Witness Literature storytelling, adaptive game audio, and edge-AI circuit verification.

---

## 2. Motivation & Problem Statement

### 2.1 Floating-Point Drift and Positional Collapse in Edge Speech Models
Deploying multilingual Automatic Speech Recognition (ASR) and Voice Activity Detection (VAD) on constrained edge hardware typically relies on post-training integer quantization (such as dynamic `INT8`). However, standard quantization introduces subtle rounding drift and **positional slot collapse** (e.g., `Slot-B` bias in candidate token logits), degrading internal decision geometry across different CPU/FPU architectures. While Hessian-compensated Base-243 ternary compression (`2P-Phoenix-2` at `3.20 bpw` with exact $p/q$ Q24 rational scaling) eliminates floating-point instructions entirely (`FP_OPS = 0`), verifying that these quantized circuits preserve baseline FP32 decision geometry requires **reproducible acoustic stress-testing**—generating thousands of controlled signal-to-noise (SNR), formant, and cadence edge cases without manual audio engineering.

### 2.2 Open-Loop Blindness in AI-Assisted DAW Orchestration
Conversely, emerging LLM-to-DAW agents powered by the Model Context Protocol (`ableton-mcp-server`) can programmatically construct tracks, load devices, generate drum/bass grooves, and stage mixes over local loopback sockets. Yet these agents operate largely **acoustically blind**:
* When scoring spoken-word narratives—such as **Witness Literature** testimonies or dynamic **game dialogue**—generative tools lack frame-accurate emotional and spectral telemetry from the speaker's voice.
* Without real-time acoustic feedback (`centroid_hz`, `rms_q15`, and `qt:xx` prosody states), automated arrangements frequently clash with vocal formants, miss emotional inflection points, or rely on non-reproducible cloud APIs that violate local privacy and latency constraints.

---

## 3. Core Thesis & Primary Contributions

**Core Thesis:** *Coupling exact rational ($p/q$) zero-float acoustic telemetry (`FP_OPS = 0`) with write-verified local Model Context Protocol (MCP) DAW primitives establishes a deterministic, bi-directional audio loop—simultaneously enabling automated mechanistic falsification of quantized speech circuits and prosody-driven musical scoring with zero cloud dependencies.*

To realize this thesis, `pq-ableton-bridge` introduces three primary contributions:

1. **Programmatic Acoustic Stress-Rig for Mechanistic Auditing (DAW $\rightarrow$ Audit):**  
   We formalize how Ableton Live's deterministic batch execution (`run_batch`), warp engines (`set_warp_state`), and parameter automation (`create_clip_automation`) can be scripted to generate standardized `en-es-it-pt` torture-test datasets. Rendered stems feed directly into `tinyasr-pq-bench` to evaluate **Gate M1** (layer-wise cosine similarity and terminal exit-twist drift $\Delta\theta$), **Gate M2** (Aitchison `clr` simplex invariance across permuted slots), and **Gate M3** (`PQ-VAD` salience thresholds and real-time integer kernel latency).
2. **Rational Prosody-to-Arrangement Control Loop (Prosody $\rightarrow$ Score):**  
   We define a zero-float translation layer that ingests `QuantTern` JSONL telemetry (`qt:xx` emotion tags, `75..=320 Hz` AMDF pitch, `Q12` warmth, and `Q15` RMS) and compiles it into guarded MCP DAW mutations—mapping narrative beats to `bulk_create_cue_points`, emotional shifts to offline `groove_generate` / `music_plan_production` queries, and vocal spectral peaks to `find_frequency_masking` and `analyze_mix` gain-staging plans.
3. **End-to-End Determinism & Provenance Invariants:**  
   Every artifact passing through the bridge is cryptographically and structurally pinned: model payloads undergo IEEE-802.3 CRC32 and exhaustive `0..=242` Base-243 validation via `g8t.is` hardware-verified capsules, while every Live Set mutation is validated through `ableton-mcp-server`'s write-then-verify readback loop and snapshot diffing (`take_snapshot` / `diff_snapshots_tool`).
# Turn 2: Bi-Directional System Architecture & Data Contracts

**Authors:** Borealiscodes  
**Repositories:** `Borealiscodes/pq-ableton-bridge` · `Borealiscodes/tinyasr-spqt-pq` · `Borealiscodes/ableton-mcp-server`  
**Status:** Technical Preprint — Turn 2 (`v0.1.0-draft`)  

---

## 1. Zero-Cloud Local IPC Topology

To guarantee deterministic execution, zero external network latency, and full data privacy for sensitive spoken-word corpora (such as Witness Literature archives), `pq-ableton-bridge` operates strictly over local inter-process communication (IPC) and loopback sockets:

```text
+-------------------------------------------------------------------+

|                     tinyasr-spqt-pq (Rust)                        |
|  [PQ-VAD <256B] -> [2P-Phoenix-2 Base-243] -> [QuantTern p/q]     |
+-------------------------------------------------------------------+

        | (1) 16kHz PCM16 WAV                  | (2) JSONL Stream
        |     (Audio Stems)                    |     (qt:xx, Q15/Q12)
        v                                      v
+-------------------------------------------------------------------+

|                    pq-bridge-core (Rust / Python)                 |
|  [Audit Evaluator: Gates M1-M3] <---> [Prosody-to-MCP Compiler]   |
+-------------------------------------------------------------------+
        ^ (3) Batched JSON-RPC                 | (4) Guarded Mutations

        |     (Synth & Warp Rig)               |     (Cues, Grooves, Mix)
        v                                      v
+-------------------------------------------------------------------+

|                  ableton-mcp-server (FastMCP)                     |
|  TCP Loopback (127.0.0.1:9888) <---> WebSocket Bridge (:9889)     |
+-------------------------------------------------------------------+
                                  |
                                  v
                     [ Ableton Live 12 Host ]
```

*   **Acoustic Engine (`tinyasr-spqt-pq`):** Runs as a `#![no_std]`-compatible Rust binary emitting zero floating-point machine instructions (`FP_OPS = 0`). It reads 16 kHz mono PCM16 WAV files and emits structured JSONL frames containing transcribed tokens, word boundaries, and exact rational acoustic descriptors.
*   **Translation & Orchestration Layer (`pq-bridge-core`):** A dual-role local daemon. In **Audit Mode**, it dispatches synthesis manifests to Ableton Live and evaluates the resulting audio renders against mechanistic circuit gates. In **Scoring Mode**, it compiles `QuantTern` prosody frames into idempotent MCP tool batches.
*   **DAW Control Plane (`ableton-mcp-server`):** Communicates over `stdio` with the bridge orchestrator, routing session and parameter commands to Live's MIDI Remote Script over local TCP (`127.0.0.1:9888`) and browser/warping commands to the Extension Host over local WebSockets (`127.0.0.1:9889`). No outbound sockets or telemetry endpoints are permitted.

---

## 2. Forward Data Contract: Synthesis & Perturbation Manifest (`DAW -> Audit`)

In the forward direction, `pq-bridge-core` converts a declarative perturbation manifest into batched MCP commands (`run_batch`) to synthesize reproducible acoustic torture tests inside a clean Ableton Live 12 Set.

### 2.1 Perturbation Manifest Schema (Original Example)
Each test case specifies target speech clips, background noise beds, time-stretching modes, and gain/filter automation envelopes:

```json
{
  "rig_id": "m1_snr_sweep_04",
  "speech_stem": "stems/es_witness_012.wav",
  "noise_bed": "beds/cafe_ambience_loop.wav",
  "snr_target_db": -3,
  "warp_semitones": 2
}
```

### 2.2 MCP Execution Sequence
1.  **Preflight & Snapshot:** The orchestrator invokes `get_session_overview` and `take_snapshot` to verify a clean disposable Set before mutating state.
2.  **Batched Scene Construction:** Using `run_batch`, the bridge creates dedicated speech and noise tracks (`create_audio_track`), loads EQ/utility devices (`load_device_to_track`), configures pitch/formant stretching (`set_warp_state`), and writes exact automation envelopes (`create_clip_automation`) to achieve the target signal-to-noise ratio (`snr_target_db`).
3.  **Deterministic Render & Verification:** After rendering the 16 kHz PCM16 output stem, the bridge invokes `tinyasr-pq-bench verify-pqta` to confirm container integrity before running `pqta-eval` to log acoustic drift metrics.

---

## 3. Reverse Data Contract: Prosody Telemetry Stream (`Prosody -> Score`)

In the reverse direction, `tinyasr-pq-bench annotate` processes spoken narration at ~1,946× realtime and streams integer/rational acoustic frames into `pq-bridge-core`.

### 3.1 Prosody Frame Contract (Original Example)
Every active speech segment produces a deterministic JSONL record free of floating-point rounding ambiguity:

```json
{
  "t_ms": 1420,
  "qt_tag": "qt:42",
  "pitch_hz": 148,
  "rms_q15": 2410,
  "centroid_hz": 1620
}
```

### 3.2 Deterministic Rule Mapping (`QuantTern` $\rightarrow$ MCP Primitives)
Rather than relying on stochastic LLM guesses for timing and mix levels, `pq-bridge-core` applies deterministic threshold rules to compile prosody frames into MCP tool calls:

*   **Structural Narrative Markers (`qt_tag` transitions):** When `qt_tag` (encoding exact $p/q$ Valence-Arousal-Dominance coordinates) crosses a configured emotional boundary, the bridge queues a marker and flushes all transitions in a single `bulk_create_cue_points` call—reducing undo steps and context overhead by roughly 10× compared to sequential calls.
*   **Cadence-Matched Groove Synthesis (`pitch_hz` & `qt_tag`):** During sustained low-valence or high-arousal passages, the bridge queries the offline groove engine (`groove_search` and `music_generate_bass` / `music_generate_drum_groove`), previews candidate patterns against empty clip slots, and commits via guarded `groove_apply`.
*   **Spectral Unmasking & Gain Staging (`centroid_hz` & `rms_q15`):** When vocal energy (`rms_q15`) spikes within the `1.2 kHz – 2.8 kHz` intelligibility band (`centroid_hz`), the bridge runs offline `find_frequency_masking` and `analyze_mix` (targeting `-16.0 LUFS`) to compute non-clipping trim values before applying smooth volume dips via `live_fade` or `create_clip_automation`.

---

## 4. End-to-End Determinism & Verification Invariants

To ensure that any experiment or narrative score can be reproduced byte-for-byte across machines, the bridge enforces three strict invariants:

1.  **Zero-Float Arithmetic Boundary:** All acoustic feature extraction (`EarAnalyzer`, AMDF pitch, `Q12` warmth, `Q15` RMS) and Base-243 ternary decoding execute strictly in integer/fixed-point arithmetic (`#![deny(clippy::float_arithmetic)]`), pinned against hardware-verified capsules in `g8t.lock.toml`.
2.  **Container & Checksum Integrity:** Every `.pqta` weight archive undergoes header, body, and per-tensor IEEE-802.3 CRC32 verification alongside exhaustive `0..=242` 5-trit validation prior to inference.
3.  **Write-Then-Verify DAW Transactions:** Every Live Object Model mutation executed through `ableton-mcp-server` is verified on the subsequent UI tick via readback probes (`diff_snapshots_tool`), returning typed error envelopes (`AMBIGUOUS_MATCH`, `VERIFICATION_FAILED`, `CAPABILITY_UNAVAILABLE`) rather than silent partial states.

---

# Turn 3: Experimental Methodology & Falsification Gates

**Authors:** Borealiscodes  
**Repositories:** `Borealiscodes/pq-ableton-bridge` · `Borealiscodes/tinyasr-spqt-pq` · `Borealiscodes/ableton-mcp-server`  
**Status:** Technical Preprint — Turn 3 (`v0.1.0-draft`)  

---

## 1. Falsification Philosophy

Rather than relying solely on aggregate Word Error Rate (WER) or subjective listening tests, `pq-ableton-bridge` enforces **automated CI falsification gates**. Every claim regarding zero-float circuit stability, acoustic noise resilience, and prosody-driven DAW orchestration must pass deterministic, machine-verifiable thresholds across both repositories before a build is certified.

---

## 2. Gate M1 & M2 — Acoustic Perturbation & Simplex Invariance (`DAW -> Audit`)

### 2.1 Programmatic Perturbation Protocol
Using `ableton-mcp-server`'s `run_batch` primitive, the test harness constructs a standardized multi-track acoustic matrix across held-out `en-es-it-pt` evaluation splits (disjoint from the 100-clip `PolyAI/minds14` Hessian calibration set):
*   **SNR Sweep Axis:** Clean speech stems (`0 dB` reference) mixed against stationary room noise and non-stationary ambient beds via `create_clip_automation` at `+12 dB`, `+6 dB`, `0 dB`, `-3 dB`, and `-6 dB`.
*   **Spectral & Pitch Warp Axis:** Formant-preserving and non-formant pitch shifts (`-3`, `0`, `+3` semitones) and tempo warps (`0.90x`, `1.00x`, `1.10x`) applied via `set_warp_state` and `set_clip_properties`.

### 2.2 White-Box Circuit Metrics
Rendered 16 kHz PCM16 stems are passed through `tinyasr-pq-bench pqta-eval` alongside white-box activation probes adapted from `santa-mech-interp` to compare **`2P-Phoenix-2` (`3.20 bpw`, `g=128`)** against upstream `FP32` and dynamic `INT8` baselines:

| Falsification Gate | Measured Quantity | Hypothesis & Pass Criterion |
| :--- | :--- | :--- |
| **Gate M1 (Circuit Fidelity)** | Layer-wise cosine similarity (`ls10_cos`), dB SNR, and terminal exit-twist drift ($\Delta\theta$) across all 270 encoder linear layers. | `2P-Phoenix-2` maintains $\ge 0.88$ mean encoder cosine similarity under clean conditions and exhibits bounded, monotonic $\Delta\theta$ drift under SNR degradation without layer collapse (unlike `1P-SPQT` all-encoder PTQ, which collapses to `0.3594` cos / `97.91%` EN WER). |
| **Gate M2 (Simplex Invariance)** | Centered log-ratio (`clr`) output margins in Aitchison simplex geometry across permuted candidate token slots. | Exact $p/q$ Q24 rational scaling prevents the asymmetric rounding collapse (`Slot-B` positional bias) observed in dynamic `INT8` quantization across all four languages (`en-es-it-pt`). |
| **Gate M3 (Edge Kernel Latency)** | Native zero-float integer/ternary matvec execution time (`PqtaTensor::matvec_q15`) and `FP_OPS == 0` instruction audit. | Emits strictly `0` x86_64/ARM FPU instructions (`--no-default-features --release`) while meeting real-time edge CPU budgets (`RTF < 0.05`). |

---

## 3. `PQ-VAD` Salience & Noise-Floor Calibration

To verify that the `< 256 B` `#![no_std]` `EarAnalyzer` pre-gate maintains its **`2.13x` speedup** (`4,152x` realtime) and **`66.97%` Silero chunk-skip rate** outside quiet studio conditions, the bridge executes a sparse-stream stress test:

1.  **Stream Construction:** Ableton interleaves 15 speech utterances with `20 s` room-tone and game-SFX gaps (`465.2 s` continuous stream, `~68.8%` non-speech).
2.  **Boundary & Onset Audit:** `NoiseDetector` and `MarineSalience` wake events are compared frame-by-frame (`16 ms` frames, `~3.85 µs/frame`) against Silero ONNX ground truth.
3.  **Pass Criterion:** Zero clipped initial phonemes on woken speech segments (`WER` parity within $\pm 0.00\%$ on full-stream evaluation) while skipping $\ge 60\%$ of non-speech chunks.

---

## 4. Prosody-to-Arrangement Coherence & Mix Unmasking (`Prosody -> Score`)

### 4.1 Token, Turn, and Latency Efficiency
Evaluating Witness Literature narratives requires scoring long-form speech without exhausting LLM context windows or introducing UI-tick race conditions in Live:
*   **Batched vs. Sequential Benchmark:** Following `ableton-mcp-server`'s `2026-11-batch-cost.md` methodology, we measure total agent turns, context characters, and Live undo-step fragmentation when compiling `QuantTern` prosody transitions via `run_batch` and `bulk_create_cue_points` versus single-tool invocations (targeting a $\sim 10\times$ reduction in context token overhead).
*   **End-to-End Scoring Latency:** Total wall-clock time from WAV ingestion (`~3.01 ms` per `5.86 s` clip in `QuantTern`) through JSONL rule compilation to write-verified Live Set mutation.

### 4.2 Spectral Unmasking & Gain-Staging Verification
When vocal narration (`rms_q15`, `centroid_hz`) overlaps with generated drum and bass stems (`music_generate_drum_groove`, `music_generate_bass`), the bridge invokes `ableton-mcp-server`'s offline DSP diagnostics before committing audio changes:

*   **Collision Detection (`find_frequency_masking`):** Quantifies spectral overlap (in dB) between backing instruments and the speaker's `centroid_hz` band (`1.2 kHz – 2.8 kHz`) before and after automated EQ/volume ducking.
*   **Loudness & Headroom Compliance (`analyze_mix`):** Verifies that the bridge's suggest-only gain-staging plan achieves the target integrated loudness (`-16.0 LUFS` for spoken-word/game dialogue) with `0` True Peak clipping events across all stems prior to executing guarded `groove_apply` commits.

---

# Turn 4: Roadmap Phase 1 — Repo Scaffolding & Deterministic IPC (Weeks 1–2)

**Authors:** Borealiscodes  
**Repositories:** `Borealiscodes/pq-ableton-bridge` · `Borealiscodes/tinyasr-spqt-pq` · `Borealiscodes/ableton-mcp-server`  
**Status:** Technical Preprint & Roadmap — Turn 4 (`v0.1.0-draft`)  

---

## 1. Phase 1 Objective

Weeks 1 and 2 establish the new bridging repository (`Borealiscodes/pq-ableton-bridge`) as a reproducible, zero-cloud workspace. Rather than duplicating upstream code, the repository pins both forks at verified commits and introduces a thin, strongly typed translation layer between the integer speech engine and the local DAW server.

---

## 2. Repository Layout & Component Boundaries

The workspace separates pure-integer signal parsing in Rust from local DAW session orchestration in Python:

*   **`crates/pq-bridge-core/` (Rust):** A `#![no_std]`-compatible library that reads prosody JSONL streams from the speech annotator and compiles emotional or energy transitions into structured DAW action payloads without using floating-point math.
*   **`python/ableton_harness/` (Python):** A local FastMCP client that manages connections to the DAW server over standard input/output, enforces clean-set preflight checks, and verifies every state change via snapshot comparisons.
*   **`schemas/` (JSON Schema):** Versioned contracts defining acoustic telemetry frames, perturbation rig manifests, and pass/fail gate reports.
*   **`upstream/` (Pinned References):** Git submodules or sparse checkouts pointing to exact verified commits of the speech fork and the DAW server fork.
*   **`scripts/` (Automation):** Self-contained setup, checksum verification, and offline smoke-test runners.

---

## 3. Dependency Pinning & Provenance Setup

To guarantee identical behavior across workstations, Phase 1 locks down every external dependency before writing orchestration logic:

1.  **Speech Engine & Model Verification:**
    *   Pin the Rust workspace to toolchain `1.85` or newer and run the strict lint suite (`--no-default-features` with float arithmetic denied) to confirm zero FPU instructions are emitted.
    *   Verify the flagship 2-plane ternary archive (`33.27 MB` compressed) against its published SHA-256 digest and run the built-in container validator to confirm header/tensor CRC32 checksums and `0..=242` base-243 byte bounds.
2.  **DAW Server & Loopback Verification:**
    *   Install the DAW server wheel into a dedicated local virtual environment and run its diagnostic doctor check to verify that the Remote Script files inside Ableton's User Library match the bundled source hashes.
    *   Run the offline network-isolation test suite to verify that loopback traffic stays strictly bound to `127.0.0.1` (TCP port `9888` and WebSocket port `9889`) with telemetry disabled.

---

## 4. Milestone 1 Deliverable: `smoke_bridge` End-to-End Test

Phase 1 concludes with a one-command smoke test (`scripts/smoke_bridge.py`) that proves round-trip communication on a disposable Ableton Live 12 Set without requiring live microphone input or cloud APIs:

```python
def run_smoke_check(prosody_rows, daw_client):
    before = daw_client.call("take_snapshot", {})
    cues = [{"time": r["t_ms"] / 1000.0, "name": r["qt_tag"]} for r in prosody_rows]
    daw_client.call("bulk_create_cue_points", {"cue_points": cues})
    after = daw_client.call("take_snapshot", {})
    return daw_client.call("diff_snapshots_tool", {"before": before, "after": after})
```

### Acceptance Criteria for Milestone 1
*   **Zero Outbound Traffic:** All sockets remain confined to local loopback interfaces during execution.
*   **Single-Batch Efficiency:** All cue points from a sample `5.86 s` utterance are written in one bulk MCP call rather than sequential single-marker turns, minimizing undo history fragmentation.
*   **Readback Parity:** The post-mutation snapshot diff confirms that every `qt:xx` marker exists at its exact millisecond offset in Live before the script exits with status `0`.

---

# Turn 5: Roadmap Phase 2 — Automated Ableton Stress-Rig for Gates M1–M3 (Weeks 3–4)

**Authors:** Borealiscodes  
**Repositories:** `Borealiscodes/pq-ableton-bridge` · `Borealiscodes/tinyasr-spqt-pq` · `Borealiscodes/ableton-mcp-server`  
**Status:** Technical Preprint & Roadmap — Turn 5 (`v0.1.0-draft`)  

---

## 1. Phase 2 Objective

Weeks 3 and 4 automate the **Forward Loop (`DAW -> Audit`)**. Instead of manually exporting noisy audio files or relying solely on static speech corpora, the bridge uses Ableton Live 12 as a deterministic acoustic synthesizer to generate standardized perturbation suites across English, Spanish, Italian, and Portuguese (`en-es-it-pt`). These rendered stems feed directly into the white-box mechanistic audit gates (**Gates M1–M3**) to verify that zero-float ternary quantization preserves internal decision geometry under realistic acoustic stress.

---

## 2. Programmatic Torture-Test Generator

The test generator (`python/ableton_harness/rig_builder.py`) builds isolated, reproducible acoustic edge cases inside a clean Live Set using batched MCP transactions (`run_batch`):

*   **Multi-Track Acoustic Layering:** Creates dedicated speech and interference tracks (`create_audio_track`), assigns consistent color tags (`set_track_color`), and loads stock EQ and Utility devices (`load_device_to_track`) via chain-order-safe insertion.
*   **Calibrated SNR & Spectral Sweeps:** Reads device parameter lists (`list_device_params`) and writes deterministic volume and filter envelopes (`create_clip_automation`) to step speech-to-noise ratios across `+12 dB`, `+6 dB`, `0 dB`, `-3 dB`, and `-6 dB` without clipping.
*   **Pitch & Cadence Warping:** Toggles clip warping modes (`set_warp_state`) and shifts pitch/tempo properties (`set_clip_properties`) to test whether `QuantTern` AMDF pitch tracking (`75..=320 Hz`) and `2P-Phoenix-2` encoder layers remain invariant to vocal tract and speaking-rate variations.
*   **Silence & Sparse-Stream Interleaving:** Constructs `465 s` continuous streams interleaving speech clips with `20 s` room-tone gaps (`~68.8%` silence) to benchmark `PQ-VAD` (`EarAnalyzer` + `MarineSalience`) chunk-skip rates and onset latency.

---

## 3. Automated CI Falsification Runner

Once the test rig renders 16 kHz mono PCM16 WAV stems, the CI runner (`crates/pq-bridge-core/src/audit_runner.rs`) executes a deterministic verification pipeline and logs structured telemetry into `quality-baseline.json`:

```text
[Rendered 16kHz Stems]
        |
        +---> (1) verify-pqta  --> CRC32 + Base-243 (0..=242) byte audit
        |
        +---> (2) pqta-eval    --> End-to-end WER/CER + PQ-VAD skip rate
        |
        +---> (3) mech-probes  --> Gate M1 (cos / Δθ) + Gate M2 (Aitchison clr)
        |
        +---> (4) asm-audit    --> Gate M3 (verify FP_OPS == 0 + matvec RTF)
```

### Automated Gate Enforcement Rules
*   **Gate M1 (Circuit Fidelity):** Flags a regression if clean-condition encoder cosine similarity drops below `0.88` or if terminal exit-twist drift ($\Delta\theta$) diverges non-monotonically under SNR sweeps.
*   **Gate M2 (Simplex Invariance):** Permutes candidate logit slots across multilingual prompts and verifies via centered log-ratio (`clr`) margins that `2P-Phoenix-2` (`3.20 bpw`, `g=128`) avoids `INT8`-style positional slot collapse (`Slot-B` bias).
*   **Gate M3 (Zero-Float & Latency Ceiling):** Disassembles the compiled release binary (`--no-default-features`) to assert `0` emitted floating-point machine instructions and verifies that integer ternary matrix-vector execution meets real-time CPU latency budgets.

---

## 4. Milestone 2 Deliverable: `pq-bridge audit` CLI

Phase 2 concludes with a single-command audit CLI (`pq-bridge audit --suite m1-m3 --langs en,es,it,pt`) that executes the full Ableton perturbation matrix, evaluates both `2P-Phoenix-2` (`g128`) and `1P-SPQT` hybrid variants against upstream `FP32` and `INT4` baselines, and emits a signed pass/fail report.

### Acceptance Criteria for Milestone 2
*   **Exact Small-Split Parity:** Clean baseline runs reproduce the reference `en-es-it-pt` Word Error Rates (`EN 10.35%`, `ES 14.73%`, `IT 9.77%`, `PT 18.10%`) to the hundredth of a percent.
*   **Zero Undetected Regressions:** Intentional negative ablations (such as all-encoder 1-plane `1.60 bpw` PTQ, which collapses to `97.91%` EN WER) trigger immediate, deterministic `GATE_M1_FAILED` exits.
*   **Reproducible Artifacts:** Every audit run archives its perturbation manifest, snapshot diffs, and SHA-256 checksums so independent reviewers can replicate the exact acoustic conditions on separate hardware.

---

# Turn 6: Roadmap Phase 3 — Narrative Scoring Engine & Preprint Release (Weeks 5–6)

**Authors:** Borealiscodes  
**Repositories:** `Borealiscodes/pq-ableton-bridge` · `Borealiscodes/tinyasr-spqt-pq` · `Borealiscodes/ableton-mcp-server`  
**Status:** Technical Preprint & Roadmap — Turn 6 (`v0.1.0-draft`)  

---

## 1. Phase 3 Objective

Weeks 5 and 6 complete the **Reverse Loop (`Prosody -> Score`)** and freeze all experimental artifacts for public preprint release. Building on the verified IPC layer (Phase 1) and falsification benchmarks (Phase 2), Phase 3 ships an offline narrative-scoring engine tailored for **Witness Literature storytelling** and **adaptive game audio**, culminating in a reproducible `v0.1.0` repository and compiled preprint PDF.

---

## 2. Witness Literature & Game Audio Scoring Loop

The narrative scoring engine (`python/ableton_harness/narrative_scorer.py`) ingests continuous spoken-word recordings—such as oral testimonies, documentary monologues, or character dialogue—and compiles an adaptive musical arrangement inside Ableton Live 12 without cloud dependencies:

1.  **Zero-Float Prosody & Emotion Extraction:**
    *   The audio stream is analyzed at `~1,946×` realtime via `tinyasr-pq-bench annotate`, emitting word timestamps, AMDF pitch (`75..=320 Hz`), spectral centroid, `Q12` warmth, `Q15` RMS energy, and exact rational Valence-Arousal-Dominance tags (`qt:xx`).
2.  **Structural Beat & Motif Mapping:**
    *   Sustained shifts in `qt:xx` emotional state and speaking cadence are grouped into scene segments and written to Live in one atomic batch (`bulk_create_cue_points`, `set_tempo`).
    *   For each narrative segment, the scorer queries the offline Groove Intelligence engine (`groove_search`, `music_generate_drum_groove`, `music_generate_bass`, `music_plan_production`)—using optional user-supplied local groove seeds (`ABLETON_GROOVE_SEED_BUNDLE`) or deterministic fallback generators—and previews candidate clips against empty target slots before committing via guarded `groove_apply`.
3.  **Dialogue-Aware Spectral Unmasking & Gain Staging:**
    *   Before finalizing the arrangement, the scorer runs `find_frequency_masking` and `analyze_mix(target_lufs=-16.0)` across the voiceover and backing tracks.
    *   Whenever vocal `rms_q15` rises within the `1.2 kHz – 2.8 kHz` intelligibility band (`centroid_hz`), the scorer applies the suggest-only gain trim and smooth volume dips (`live_fade` / `create_clip_automation`) so backing instrumentation never masks spoken testimony.

---

## 3. Preprint Compilation & Reproducible Artifact Freeze

To ensure external researchers and audio engineers can verify every claim on independent hardware, Phase 3 packages the paper, benchmarks, and binaries into a deterministic release bundle:

*   **`paper/preprint.pdf` Compilation:**
    *   Integrates the bi-directional architecture diagrams (Turn 2), Gate M1–M3 circuit fidelity and Aitchison `clr` simplex plots adapted from `santa-mech-interp` (Turn 3), full `en-es-it-pt` WER/CER replication tables, `PQ-VAD` latency comparisons (`2.13×` faster than Silero ONNX), and MCP `run_batch` token/latency reduction metrics (`~10×` context savings).
*   **Deterministic Bundle & Provenance Freeze:**
    *   Freezes `g8t.lock.toml` hardware-verified capsule hashes, upstream commit pins (`tinyasr-spqt-pq` and `ableton-mcp-server`), and `quality-baseline.json`.
    *   Builds and smoke-tests the standalone `.mcpb` desktop bundle (`scripts/build_mcpb.py smoke`) to confirm offline initialization and tool discovery without requiring Ableton Live during CI checks.

---

## 4. Milestone 3 Deliverable: `v0.1.0` Public Release

Phase 3 concludes with the tagged `v0.1.0` release of **`Borealiscodes/pq-ableton-bridge`**, shipping:

### Acceptance Criteria for Milestone 3
*   **End-to-End Witness Literature Demo:** A single offline command (`pq-bridge score --wav samples/witness_excerpt.wav`) transforms raw spoken testimony into a cue-marked, groove-scored, `-16.0 LUFS` unmask-balanced Ableton Live 12 Set in under `5 seconds` of wall-clock execution.
*   **Complete Cryptographic Verification:** Every shipped binary, `.pqta.gz` model archive, Remote Script hash, and preprint artifact passes `sha256sum -c SHA256SUMS.txt` cleanly.
*   **Zero-Cloud & Zero-Float Compliance:** Both `cargo test -p pq-bridge-core --no-default-features` and `pytest tests/test_no_outbound_network.py` pass with zero FPU instructions and zero non-loopback network calls.
