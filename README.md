# 📁 narrative_video_engine_implementation.md

## 🎯 Goal

Build a scalable **Narrative Video Engine** that generates high-retention business videos using:

* Structured storytelling
* Data-driven visuals
* Modular scene composition
* Semi-automated pipelines (not full AI generation)

---

# 🧠 CORE PRINCIPLE

> The system does NOT generate videos directly.
> It generates **structured narrative + scene graphs** that render into videos.

```
Idea → Narrative → Blocks → Scene Graph → Assets/Data → Render → Video
```

---

# 🏗️ SYSTEM ARCHITECTURE

## 5 Core Layers

### 1. Ideation Layer

**Purpose:** Generate structured video ideas (NOT scripts)

**Input:**

* Trends
* Topics
* Entity database

**Output:**

```json
{
  "title": "The Rise of Tesla",
  "entities": ["Tesla", "Ford", "Toyota"],
  "angle": "disruption of automotive industry",
  "video_type": "rise_story"
}
```

**Implementation Tasks:**

* Build topic generator (AI-assisted)
* Add filters:

  * "Why X failed"
  * "How X won"
  * "X vs Y"
* Store ideas in `/data/ideas/`

---

### 2. Narrative Compiler Layer (BRAIN)

**Purpose:** Convert idea → structured story

**Rules:**

* NO visuals here
* Only narrative logic

**Output:**

```json
{
  "arc": ["hook", "context", "setup", "inflection", "data", "climax", "resolution", "takeaway"],
  "blocks": [
    { "type": "hook", "text": "One company saw the future..." },
    { "type": "context", "text": "In the early 2000s..." }
  ]
}
```

**Implementation Tasks:**

* Create `NarrativeCompiler` class
* Enforce:

  * Hook < 10 sec
  * At least 1 insight per section
* AI-assisted but requires validation step

---

### 3. Scene Graph Layer (CORE ENGINE)

**Purpose:** Convert narrative → time-based visual instructions

**Output:**

```json
{
  "timeline": [
    { "t": 0, "event": "hook", "duration": 5 },
    { "t": 5, "event": "context_scene", "duration": 10 },
    { "t": 15, "event": "start_chart", "entities": ["Tesla", "Ford"] }
  ]
}
```

**Responsibilities:**

* Timing
* Transitions
* Animation triggers
* Camera logic (future)

**Implementation Tasks:**

* Build `SceneGraphBuilder`
* Define event system:

  * `show_text`
  * `start_chart`
  * `highlight_entity`
  * `play_stock_clip`

---

### 4. Asset + Data Layer

## A. Data Engine

**Purpose:** Provide structured datasets

**Example:**

```json
{
  "Tesla": [1, 2, 5, 10, 20],
  "Ford": [10, 9, 8, 7, 6]
}
```

**Rules:**

* Smooth interpolation
* Highlight top entities
* Align with narrative timing

**Tasks:**

* Build dataset loader
* Add interpolation module

---

## B. Asset Manager

**Purpose:** Fetch + manage visuals

**Sources:**

* Pexels
* Pixabay
* (Optional) premium APIs

**Structure:**

```
/assets/
  /companies/
    /tesla/
    /amazon/
  /generic/
    /city/
    /tech/
    /finance/
```

**Logic:**

```json
{
  "entity": "Tesla",
  "keywords": ["electric car", "factory", "charging"]
}
```

**Tasks:**

* Build keyword extractor
* Build asset fetcher (API-based)
* Cache assets locally
* Tag assets

---

### 5. Render Layer

**Tech Stack:**

* ModernGL → animations, charts
* PIL → text, overlays

**Render Loop:**

```python
for frame in timeline:
    draw_gpu_scene(frame.events)
    overlay_pil_assets(frame.assets)
    export_frame()
```

**Responsibilities:**

* Render charts
* Animate transitions
* Overlay text/logos

---

# 🧩 BLOCK SYSTEM

## Supported Block Types

### 1. Hook Block

* Duration: 5–10s
* Minimal visuals
* High curiosity

---

### 2. Context Block

* Stock footage + narration
* Slow motion

---

### 3. Data Visualization Block

* Bar race / line chart
* Highlight top 3 entities

---

### 4. Event Block

* Year + event highlight
* Pause animation
* Zoom effect

---

### 5. Insight Block (CRITICAL)

* Explains meaning of data
* Must NOT repeat numbers

---

### 6. Visual Context Block

* Reinforces narration
* Clip length: 3–6 seconds

---

# 🎬 TIMELINE RULES

* New visual every 3–8 seconds
* Narrative shift every 10–20 seconds
* Avoid constant motion
* Use pauses for emphasis

---

# 🎨 VISUAL SYSTEM

## Theme Lock:

* Colors (per category)
* Fonts
* Animation curves

## Motion Rules:

* Ease-in-out transitions
* Zoom for insights
* Minimal camera movement

---

# 🤖 AUTOMATION RULES

## ✅ Automate:

* Topic generation
* Script drafts
* JSON conversion
* Data generation
* Voice generation
* Asset suggestions

## ❌ Do NOT fully automate:

* Final script approval
* Insight blocks
* Story angle decisions

---

# 📂 PROJECT STRUCTURE

```
/project
  /core
    ideation.py
    narrative_compiler.py
    scene_graph.py
  /engine
    renderer.py
    animation.py
  /data
    datasets/
    ideas/
  /assets
    (cached media)
  /pipeline
    asset_fetcher.py
    data_engine.py
  /output
    frames/
    videos/
```

---

# 🔁 FULL PIPELINE FLOW

```
[1] Idea Generator
    ↓
[2] Narrative Compiler
    ↓
[3] Scene Graph Builder
    ↓
[4] Asset + Data Resolver
    ↓
[5] Renderer (ModernGL + PIL)
    ↓
[6] Final Video Output
```

---

# ⚠️ ANTI-SLOP RULES

* No visual without narrative purpose
* No random stock clips
* No constant animation
* Each section MUST include insight
* Avoid generic AI phrasing

---

# 🚀 IMPLEMENTATION PHASES

## Phase 1 (Current)

* 2D charts
* Basic scene graph
* Stock overlays

## Phase 2

* Camera system (pseudo-3D)
* Better motion design
* Smarter asset selection

## Phase 3

* Real 3D integration (Blender / Unreal)
* Cinematic environments
* Advanced scene graph

---

# 💡 FINAL SYSTEM IDENTITY

This is NOT:
❌ An AI video generator

This IS:
✅ A narrative simulation engine that renders videos

---

# ✅ NEXT STEPS (FOR AI AGENT)

1. Implement `NarrativeCompiler`
2. Implement `SceneGraphBuilder`
3. Build basic `Renderer` loop
4. Create `AssetFetcher` (Pexels API)
5. Connect pipeline end-to-end
6. Output first test video

---

# 🧠 SUCCESS METRIC

* Viewer retention > visuals quality
* Clear story arc per video
* Reusable templates across videos

---

END OF SPEC
