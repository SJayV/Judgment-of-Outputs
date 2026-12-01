# Benchmarking Metrics

## 0. Scope
- Purpose: internal model selection
- Composition: benchmark = runner module (§3, produces answers) + JoONAS (§2, §5, judges them)
- Measured: quantitative visual inference on urban images
  - Photos
  - Point-cloud renders
- Compared: 5–10 models (API, local) × 2 prompt variants
  - `plain`: question only
  - `tools`: question + named, callable deterministic tools
- Repeats: 5 per (model, variant, item)
- Assumptions
  - Ground truth exact
  - Single images only
  - Models give point answers only
  - Provider image downscaling and coordinate handling: part of the measured error

## 1. Tasks
- One task = one question template + one answer type + one inferred quantity
- Item = filled placeholders + true answer
- Notation
  - $I$ image
  - $M$ metadata (camera, pose, GSD)
  - $o$ object description
  - $k$ class

| Task | Question template / function | Answer type | Item annotation |
|---|---|---|---|
| `LOC_PT` | "Give the pixel position of {object}." <br> $(I, o) \mapsto (x, y)$ | POINT | object, true point |
| `LOC_BOX` | "Give the bounding box of {object}." <br> $(I, o) \mapsto (x_{\min}, y_{\min}, x_{\max}, y_{\max})$ | BBOX | object, true box |
| `DETECT` | "Give bounding boxes of all {class}." <br> $(I, k) \mapsto \lbrace \mathrm{box}_1, \dots, \mathrm{box}_m \rbrace$ | BBOX_SET | class, all true boxes |
| `COUNT` | "How many {class} are visible?" <br> $(I, k) \mapsto n \in \mathbb{N}_0$ | COUNT | class, true count |
| `PX_DIST` | "What is the pixel distance between {p1} and {p2}?" <br> $(I, p_1, p_2) \mapsto d_{px}$ | SCALAR | two points, truth computed |
| `PX2WORLD` | "What are the world coordinates of pixel {p}?" <br> $(I, M, (x, y)) \mapsto (X, Y, Z)$ | POINT | pixel, truth from metadata / point cloud |
| `WORLD_DIST` | "What is the distance in metres between pixels {p1} and {p2}?" <br> $(I, M, p_1, p_2) \mapsto d_m$ | SCALAR | two pixels, truth from metadata / point cloud |
| `SIZE` | "What is the {dimension} in metres of the object in box {box}?" <br> $(I, M, \mathrm{box}, \mathrm{dim}) \mapsto \ell_m$ | SCALAR | box, dimension, true value |
| `REL` | "Is {object_a} {relation} {object_b}?" <br> $(I, o_a, \mathrm{rel}, o_b) \mapsto \lbrace \mathrm{yes}, \mathrm{no} \rbrace$ | BOOL | objects, relation, true answer |

- Atomic: all inputs given except the inferred quantity
  - Exception `WORLD_DIST`
    - Distance of two `PX2WORLD` results
    - Composite check
    - Read together with `PX2WORLD`
- Item field `scene`
  - Same scene across modalities
  - Use: paired photo vs. render comparison
- Item field `tags` (optional)
  - E.g. `modality: photo | pc_rgb | pc_height | pc_ortho`
  - Use: report breakdown

## 2. Evaluation

### 2.1 Errors
- Notation
  - Items $i = 1 \dots n$
  - Repeats $r = 1 \dots R$
  - Valid answers $N$
  - Prediction $p_{ir}$, truth $g_i$
- Signed error $e_{ir}$
  - SCALAR, COUNT, POINT (vector):
    $$e_{ir} = p_{ir} - g_i$$
  - Log scale, optional per task
    - For: distances, sizes, counts
    - Reading: 0.1 ≈ 10 % off, 0.69 = factor 2
    $$e_{ir} = \ln \frac{p_{ir}}{g_i} \qquad \text{COUNT: } \ln \frac{p_{ir} + 1}{g_i + 1}$$
    - $p_{ir} \le 0$ or $g_i \le 0$ (SCALAR): answer invalid
- Absolute error $d_{ir}$
  - SCALAR, COUNT: $\lvert e_{ir} \rvert$
  - POINT: $\lVert e_{ir} \rVert_2$
  - BOOL: $\mathbf{1}[p_{ir} \neq g_i]$
  - BBOX:
    $$d_{ir} = 1 - \mathrm{IoU}(p_{ir}, g_i), \qquad \mathrm{IoU}(A, B) = \frac{\lvert A \cap B \rvert}{\lvert A \cup B \rvert}$$
  - BBOX_SET: $d_{ir} = 1 - F_{1,ir}$

### 2.2 Error sources
- Total = systematic + random, per repeat:
  $$\frac{1}{n} \sum_i e_{ir}^2 = \bar{e}_{\cdot r}^{\,2} + s_r^2$$
- **Bias**: systematic
  - Constant offset in one direction
  - Correctable afterwards
- **Spread**: random, between questions
  - Scatter around the bias
  - Not correctable
- **Consistency**: random, between runs
  - Scatter on the same question
  - Part of spread
  - Averaging runs helps

### 2.3 Metrics

| Metric | Measures | Answer types |
|---|---|---|
| Median absolute error | total, typical case | all |
| MAE, RMSE | total, incl. gross mistakes | SCALAR, COUNT, POINT |
| Hit rate | total, usability | all |
| Precision, recall, F1 | total, detection | BBOX_SET |
| Bias | systematic | SCALAR, COUNT, POINT, BBOX_SET, BOOL |
| Spread | random, between questions | SCALAR, COUNT, POINT |
| Consistency | random, between runs | all |

- **Median absolute error**
  - Typical error
  - Robust to rare gross mistakes
  $$\mathrm{MdAE} = \operatorname{median}_{i,r} \, d_{ir}$$
- **MAE, RMSE**
  - Average error
  - MAE ≫ MdAE: occasional gross mistakes
  $$\mathrm{MAE} = \frac{1}{N} \sum_{i,r} d_{ir} \qquad \mathrm{RMSE} = \sqrt{\frac{1}{N} \sum_{i,r} d_{ir}^2}$$
- **Hit rate**
  - Share good enough for use
  - τ: tolerance per task
  $$\mathrm{HR} = \frac{1}{N} \sum_{i,r} \mathbf{1}[d_{ir} \le \tau]$$
  - BBOX, BBOX_SET: overlap threshold instead, $\mathbf{1}[\mathrm{IoU}_{ir} \ge t]$ resp. $\mathbf{1}[F_{1,ir} \ge t]$
- **Precision, recall, F1**
  - Matching
    - One-to-one pairs of predicted and true boxes maximizing IoU (Hungarian)
    - Match if IoU ≥ 0.5
    - $m_{ir}$ matches
  - Both empty: $F_1 = 1$
  - Summary: mean over answers
  - Low precision: invented objects
  - Low recall: missed objects
  $$P_{ir} = \frac{m_{ir}}{\lvert p_{ir} \rvert} \qquad R_{ir} = \frac{m_{ir}}{\lvert g_i \rvert} \qquad F_{1,ir} = \frac{2 P_{ir} R_{ir}}{P_{ir} + R_{ir}}$$
- **Bias**
  - Mean signed error
  - 0 = none
  - SCALAR, COUNT, POINT (vector + length):
    $$b = \frac{1}{N} \sum_{i,r} e_{ir}$$
  - BBOX_SET, over- / under-detection:
    $$b = \frac{1}{N} \sum_{i,r} \big( \lvert p_{ir} \rvert - \lvert g_i \rvert \big)$$
  - BOOL, yes-tendency, both terms over the same valid answers:
    $$b = \frac{1}{N} \sum_{i,r} \big( \mathbf{1}[p_{ir} = \mathrm{yes}] - \mathbf{1}[g_i = \mathrm{yes}] \big)$$
- **Spread**
  - SD of errors across items per repeat
  - Mean over repeats
  - POINT: with $\lVert \cdot \rVert_2$
  $$s = \frac{1}{R} \sum_r \sqrt{\frac{1}{n} \sum_i \big( e_{ir} - \bar{e}_{\cdot r} \big)^2}$$
- **Consistency**
  - Scatter of the $R$ answers per item
  - Mean over items
  - SCALAR, COUNT (log scale if set), POINT (with $\lVert \cdot \rVert_2$):
    $$c = \frac{1}{n} \sum_i \sqrt{\frac{1}{R} \sum_r \big( p_{ir} - \bar{p}_{i\cdot} \big)^2}$$
  - BBOX, BBOX_SET, mean pairwise $d$ between runs:
    $$c = \frac{1}{n} \sum_i \frac{2}{R(R-1)} \sum_{r < r'} d(p_{ir}, p_{ir'})$$
  - BOOL, agreement (higher = better):
    $$a = \frac{1}{n} \sum_i \max_v \frac{1}{R} \sum_r \mathbf{1}[p_{ir} = v]$$
- **Operational**
  - Parse rate
    - All metrics from valid answers only
    - Read together with metrics
  - Effort per answer
    - Mean tokens
    - Mean tool calls
    - Mean latency

### 2.4 Confidence intervals
- Meaning
  - Uncertainty from image selection
  - True value $\lambda$: metric on all images / questions of this kind
  - Needed for generalization: comparison between models & model choice
- Bootstrap over images
  - Images $j = 1 \dots J$
  - Rounds $b = 1 \dots B$, $B = 2000$
  - Per round: draw $J$ images with replacement, giving $D^*_b$
  $$\hat{\lambda} = \lambda(D) \qquad \mathrm{CI}_{95} = \big[ q_{0.025}, \, q_{0.975} \big] \text{ of } \lambda(D^*_1), \dots, \lambda(D^*_B)$$
- Paired difference
  - Models A, B or plain vs. tools
  - Same draws for both
  $$\Delta^*_b = \lambda_A(D^*_b) - \lambda_B(D^*_b) \qquad \mathrm{CI}_{95}(\Delta) = \big[ q_{0.025}, \, q_{0.975} \big] \text{ of } \Delta^*_1, \dots, \Delta^*_B$$
- Comparability

```
coverage: intervals from repeated benchmarks with fresh images
                              true value λ
                                   │
benchmark 1          ├─────────────┼──●──────┤
benchmark 2             ├───────●──┼───────┤
benchmark 3    ├───────────●───────┼─┤
benchmark 4                        │   ├──────●──────┤     ← misses λ (≈ 5 %)
benchmark 5        ├──────────●────┼───┤
● estimate λ̂    ├──┤ 95 % interval

paired vs. separate
separate:   model A          ├──────────●──────────┤
            model B      ├──────────●──────────┤          overlap: undecided
paired:     Δ = A − B                │   ├───●───┤        excludes 0: A better
                                     0
```

### 2.5 Report
- Per task: table
  - Rows: model × variant (× tag)
  - Columns
    - n, parse rate
    - MdAE, hit rate, MAE / F1
    - Bias, spread, consistency
    - CIs for all metrics
    - Tokens, tool calls, latency
- Per task: plain vs. tools difference per model, with paired CI
- Per task: plot hit rate vs. mean tokens (quality vs. effort)

## 3. Prompts and Tools
- Identical for all models
- Temperature 0.5
  - Model default where not settable
- Parsing: last `json` block

**Prompt `plain`**
~~~
Image size: {width}x{height} px. Pixel coordinates: origin top-left, x right, y down.
Metadata: {metadata}

Question: {question}

You may reason step by step.
End your response with exactly one ```json block matching this schema:
{answer_schema}
~~~

**Prompt `tools`**
~~~
Image size: {width}x{height} px. Pixel coordinates: origin top-left, x right, y down.
Metadata: {metadata}

Question: {question}

You can call the following deterministic tools. Their results are exact.
Use them where they improve precision; you may call them several times.
- crop(box): image section inside box [x_min, y_min, x_max, y_max]
- zoom(center, factor): enlarged section around center [x, y]
- overlay_grid(step): image with a labelled pixel grid every `step` px
- distance(p1, p2): pixel distance between points [x, y]
- pixel_to_world(x, y): world coordinates [X, Y, Z] of a pixel
- world_distance(p1, p2): distance in metres between two pixels

You may reason step by step.
End your response with exactly one ```json block matching this schema:
{answer_schema}
~~~

- Tools: own functions
  - Called via provider function-calling APIs
  - Local models via OpenAI-compatible server (vLLM, Ollama)
  - No tool support: `plain` only
- Implementation
  - `crop`, `zoom`, `overlay_grid`
    - Pillow
    - Result sent back as image
  - `distance`: NumPy
  - `pixel_to_world`, `world_distance`: own code
    - Renders: depth buffer
    - Photos: camera model + point cloud or ground plane

## 4. Architecture

```mermaid
flowchart LR
  D[items.jsonl + images] --> R[run.py]
  C[config.yaml] --> R
  R --> RJ[runs.jsonl]
  RJ --> E[evaluate.py]
  D --> E
  C --> E
  E --> S[scores.csv + report.html]
```

- Split
  - Runner module: `run.py`, `models.py`, `tools.py`; owns prompts, tasks and answer parsing
  - JoONAS: `evaluate.py`, `types.py`, `stats.py`; realized as the library in §5
- `run.py`
  - All model × variant × item × repeat
  - One line per call
  - Skips existing calls: resumable
- `evaluate.py`
  - Offline
  - Parsing, errors, metrics, CIs
  - Output: `scores.csv` (one row per answer) + report
- Module dependencies
  - `run.py` uses `models.py`, `tools.py`, `types.py`
  - `evaluate.py` uses `types.py`, `stats.py`
- Modules
  - `types.py`: per answer type
    - Schema
    - `parse`
    - `signed_error`, `abs_error`
  - `models.py`
    - `generate(messages, tools) -> Reply`
    - Anthropic, OpenAI, Google, OpenAI-compatible
  - `tools.py`: tool functions + descriptions
  - `stats.py`: metrics, matching, bootstrap, paired differences
- Extension: one entry in file or config

```json
// items.jsonl
{"id": "i042", "image": "img/s07_photo.jpg", "scene": "s07", "task": "COUNT",
 "params": {"class": "cars"}, "truth": 14, "metadata": {...}, "tags": {"modality": "photo"}}
// runs.jsonl
{"item": "i042", "model": "claude-opus", "variant": "tools", "repeat": 3, "raw": "...",
 "tool_calls": 2, "tokens": 2722, "latency_s": 9.8}
```

```yaml
# config.yaml
models:
  - {id: claude-opus, api: anthropic, model: claude-opus-5-5}
  - {id: qwen-local, api: openai_compatible, base_url: http://gpu01:8000/v1, model: ...}
variants: [plain, tools]
repeats: 5
temperature: 0.5
bootstrap: {rounds: 2000, level: 0.95}
tasks:
  LOC_PT:     {tolerance: 10}
  LOC_BOX:    {tolerance: 0.5}
  DETECT:     {tolerance: 0.5, match_iou: 0.5}
  COUNT:      {tolerance: 0, log: true}
  PX_DIST:    {tolerance: 0.1, log: true}
  PX2WORLD:   {tolerance: 1.0}
  WORLD_DIST: {tolerance: 0.1, log: true}
  SIZE:       {tolerance: 0.1, log: true}
  REL:        {tolerance: 0}
report: {split_by: [modality]}
```

## 5. JoONAS
- Module, architecture, stack, feature order: see `AGENTS.md`

### 5.1 Scope
- Input: one observation format (JSONL / CSV), emitted by the runner or our own system
  - Parsing raw answers: producer's responsibility
- Until runner and point-cloud data exist: simulated benchmark data
- Models, variants (`plain` / `tools`): separate datasets, paired via shared items
- Grouping axes: over items (within a repetition), over repetitions (within an item)

### 5.2 Primitives and metrics
- Error primitives, per observation, per output type where meaningful
  - Signed $e$: $p - g$ (BBOX as 4-vector), $\lvert p \rvert - \lvert g \rvert$ for BBOX_SET, log variants of §2.1
  - Absolute $d \ge 0$: $\lvert e \rvert$, $\lVert e \rVert_2$, $1 - \mathrm{IoU}$, $1 - F_1$, mismatch
  - Overlap $\in [0, 1]$: IoU, $F_1$ via Hungarian matching
  - Indicator $\in \lbrace 0, 1 \rbrace$: hit, valid, prediction = yes
- Reductions, minimal set
  - `mean`, `median`, `max`; elementwise `square`, `sqrt`, `center`, `frequencies`
  - Derived: rms = sqrt ∘ mean ∘ square, std = rms ∘ center, share = mean ∘ indicator, mode share = max ∘ frequencies
- Grouping by composition: `per(axis, f)` → array for the next reduction
- Metrics of §2.3 as compositions
  - MdAE = median ∘ $d$, MAE = mean ∘ $d$, RMSE = rms ∘ $d$, HR = share ∘ hit
  - Bias = mean ∘ $e$, spread = mean ∘ per(repetition, std ∘ $e$)
  - Consistency = mean ∘ per(item, std ∘ $p$), agreement = mean ∘ per(item, mode share ∘ $p$)
  - Parse rate = share ∘ valid, effort = mean ∘ measure
- Any metric on any output type providing the required primitive; not applicable → not applied
- Inference as strategy: frequentist (§2.4) first, Bayesian later

### 5.3 Visualization
- Static HTML (Plotly.js), client-side control hub: filters, toggles, hover to underlying observations
- Barebones first: prediction vs. truth scatter + metric table with intervals
- Then per step: distributions, comparisons, regression, ROC / tolerance curves, quality vs. effort, visual encodings, 2D / 3D views

### 5.4 Verification
- Known-answer tests: IoU of given boxes, Hungarian on 3×3, identity of §2.2 per repetition
- Simulation round trip: injected bias / noise recovered, interval coverage ≈ 95 % over seeds
- End to end: simulated data → errors CSV, summary JSON, offline HTML with working hover

## 6. Later
- Tasks
  - Headings, rankings
  - End-to-end, e.g. world position of a named object
  - Multi-image
- Variants
  - Code sandbox
  - Visual prompting (grid drawn on image)
- Evaluation
  - Automatic comparison / ranking
  - Trivial baselines
  - Precision fall-off vs. object size
  - Equivariance
  - Tool-budget sweep