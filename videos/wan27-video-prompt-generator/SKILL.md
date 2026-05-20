---
name: wan27-video-prompt-generator
description: >
  Generates production-ready Wan 2.7 video prompts from reference images,
  reference videos, and basic creative ideas. Use when a user wants to
  create, clone, or adapt a video using Wan 2.7 — including text-to-video,
  image-to-video, video-extend, and instruction-based video editing workflows.
  Triggers: "make a video of", "clone this video", "animate this image",
  "create a Wan prompt", "video from reference", "I want a video that looks like".
version: 1.0.0
---

# Wan 2.7 Video Prompt Generator — Agent Skill

## Overview

This skill turns a user's basic idea and any reference material (images or
video clips) into a structured, production-ready prompt for **Wan 2.7** —
Alibaba's AI video model. Wan 2.7 supports up to **5,000-character prompts**,
**3 reference images per request**, first-and-last-frame control, native audio
sync, multi-reference subject consistency, and instruction-based video editing.

**Keywords:** wan 2.7, video prompt, image to video, video clone, reference
video, animate image, text to video, AI video generation, cinematic prompt,
video from photo

---

## Agent Workflow

When a user requests a video or provides reference material, follow these steps:

### Step 1 — Identify the Generation Mode

Determine which Wan 2.7 workflow applies:

| Mode | Trigger | What Wan 2.7 Needs |
|---|---|---|
| **Text-to-Video** | Idea only, no references | Strong descriptive prompt |
| **Image-to-Video (I2V)** | 1 reference image | Image as first frame + motion prompt |
| **First & Last Frame** | 2 reference images | Start image + end image + transition prompt |
| **Video Reference** | Reference video clip | Subject/style extraction + new scene prompt |
| **Video Editing** | Existing video + change request | Original video + instruction-based edit prompt |
| **Multi-Reference** | 2–3 reference images | Role-assigned references + unified scene prompt |

---

### Step 2 — Extract Information from the User

Before writing the prompt, gather or infer these details. Ask only what is
missing; do not ask for things visible in uploaded references.

**Required:**
- What is the **main subject** (person, product, scene, creature)?
- What is the **core action or motion**?
- What is the **mood or goal** (ad, narrative, lifestyle, cinematic, social)?

**Infer from references if available:**
- Lighting style and color palette
- Camera framing and angle
- Environment/background context
- Subject identity details (hair, clothing, distinctive features)

**Optional but valuable:**
- Target platform (Instagram Reel, YouTube, ad, pitch deck)
- Duration preference (5 s / 10 s / 15 s — Wan 2.7 max is 15 s)
- Style reference (director, film, aesthetic: e.g. "Terrence Malick", "noir",
  "Wes Anderson pastel")

---

### Step 3 — Assign Reference Roles (Multi-Reference Only)

When 2–3 reference images are provided, assign each a clear role. Never let
one image carry subject identity, style, AND composition simultaneously.

```
Reference A → Subject identity (face, body, product shape)
Reference B → Lighting palette and color grade
Reference C → Environment and atmosphere
```

State these roles explicitly at the top of the generated prompt.

---

### Step 4 — Build the Prompt Using the Core Formula

Assemble the prompt in this exact order:

```
[Subject] + [Action] + [Environment] + [Camera] + [Lighting] + [Style] + [Motion] + [Output Intent]
```

**Formula field definitions:**

| Field | What to Write | Example |
|---|---|---|
| **Subject** | Who/what the viewer focuses on first. Include identity anchors. | `Young woman, short dark hair, cream blazer` |
| **Action** | One clear verb phrase for the main event | `walks through a glass corridor after rain` |
| **Environment** | Location, time of day, physical context | `modern office atrium, late afternoon` |
| **Camera** | One primary camera verb + framing intent | `camera tracks side profile at steady pace` |
| **Lighting** | Key light source, fill level, color temp | `soft overcast key with silver-blue grade` |
| **Style** | One dominant aesthetic — no contradictions | `editorial cinematic realism` |
| **Motion** | Primary motion + secondary environmental motion | `subtle coat movement, rain reflections on floor` |
| **Output Intent** | Intended use and shot role | `output intent: brand fashion sequence opener` |

> **Rule:** One scene per prompt. One camera strategy per prompt. One style
> family per prompt. Split complex ideas into separate prompts.

---

### Step 5 — Apply Mode-Specific Instructions

#### Text-to-Video
- Lead with subject identity, then environment, then action.
- Prompts up to 800 characters work well; up to 5,000 characters supported.
- Specify resolution intent: `720p lifestyle feel` or `1080p commercial grade`.

#### Image-to-Video (Single Reference)
- State explicitly what the image anchors: `[reference image] provides subject
  identity and starting frame composition`.
- Describe the motion FROM that frame, not a re-description of the image.
- Add a last-frame anchor if you want a controlled transition endpoint.

**Template:**
```
[Reference image establishes: subject identity, pose, and opening frame.]
From this position, [action description], camera [movement], [environment
details], [lighting], [style], [secondary motion], output intent: [use case]
```

#### First & Last Frame Control
- Reference A = opening frame identity and composition.
- Reference B = closing frame state or position.
- Describe the JOURNEY between them, not the frames themselves.

**Template:**
```
[Reference A: opening state — subject at rest / in position X]
[Reference B: closing state — subject at rest / in position Y]
Transition: [describe motion arc, camera path, and key story beat between
frames], [lighting], [style], output intent: [intended stitching use]
```

#### Video Cloning / Video Reference Mode
- Extract from the reference video: subject traits, lighting mood, camera
  behavior, pacing.
- Use the extracted traits as locked constants, then describe the new scene.

**Template:**
```
[From reference video] Subject: [describe extracted identity traits].
Camera style: [extracted movement and lens feel].
Lighting: [extracted palette and contrast].
New scene: [subject] now [new action] in [new environment], maintain [list
locked constants], output intent: [new use case]
```

#### Instruction-Based Video Editing
- Lead with what to KEEP unchanged.
- Then state the single edit instruction clearly.
- Wan 2.7 supports up to 3 reference images and 5,000-character edit prompts.

**Template:**
```
Keep unchanged: [list elements — subject identity, background, lighting,
camera angle].
Edit instruction: [single, specific change — color grade, wardrobe swap,
object removal, background replacement, motion speed].
Output intent: [revised use case]
```

#### Multi-Reference Consistency
- Declare reference roles before describing the scene.
- Keep subject descriptors identical across reruns.
- Vary only one dimension per shot (camera angle, mood, framing).

**Template:**
```
Reference A (subject identity): [describe what ref A locks — face, build,
wardrobe, product shape].
Reference B (lighting & palette): [describe what ref B locks — color
temperature, contrast, grade].
Reference C (environment tone): [describe what ref C locks — location mood,
atmosphere].
Scene: [subject] [action] in [environment], [camera], output intent: [use]
```

---

### Step 6 — Apply Prompt Patterns That Improve Output

Always apply these patterns when building the prompt:

- **Anchor identity traits first** — name face details, wardrobe, and
  distinctive physical features before describing action.
- **Use concrete camera verbs** — `push-in`, `orbit`, `track`, `tilt`,
  `dolly left`, `rack focus`. Never use vague terms like "cinematic camera".
- **Define motion hierarchy** — separate primary action from secondary
  environmental motion: `Primary action: X. Secondary motion: Y.`
- **Specify lighting direction** — `soft key from upper-left window, low fill,
  warm practical lamp in background` outperforms `moody lighting`.
- **Lock style with palette cues** — `editorial cinematic realism, muted
  charcoal and amber palette, subtle grain` outperforms `cinematic style`.
- **State output intent** — always end with `output intent: [use case]`.
  Examples: `premium product ad`, `narrative continuity frame`,
  `social media lifestyle reel`, `pre-production mood test`.

---

### Step 7 — Output the Final Prompt

Deliver the result in this format:

```
## Generated Wan 2.7 Prompt

**Mode:** [Text-to-Video / Image-to-Video / First & Last Frame / Video Reference / Video Editing / Multi-Reference]
**Duration:** [5s / 10s / 15s — recommend based on complexity]
**Resolution:** [720p / 1080p]

---

**Reference Role Assignments** *(if applicable)*
- Reference A → [role]
- Reference B → [role]
- Reference C → [role]

---

**Prompt:**

[Full generated prompt here]

---

**Negative guidance** *(optional — add if common failure modes apply)*
Avoid: [blur, overexposure, cluttered background, shaky camera, etc.]

---

**Usage tips:**
- [One specific tip for getting the best result with this prompt]
- [One tip for iteration if the first generation needs adjustment]
```

---

## Prompt Templates by Use Case

### Product Commercial

**Goal:** Premium framing, material readability, repeatable composition.

```
[Product name and material], [surface/pedestal], [camera: start macro →
transition to hero shot], [studio lighting: key type, fill level, rim detail],
[commercial film style], [micro-material motion: droplets / reflections /
rotation degrees], output intent: [brand tier] product commercial frame
```

**Example:**
```
Polished black fragrance bottle with silver cap, resting on reflective
obsidian slab with slow mist drift, studio-black background with soft
specular edge lighting, camera begins front macro then arcs into controlled
3/4 hero shot, luxury brand film style, micro-reflection movement on glass,
output intent: high-end product commercial frame
```

---

### Character Narrative Scene

**Goal:** Stable identity across a story beat.

```
[Character: physical anchors in fixed order — hair / clothing / distinctive
detail], [location and time], [action and emotional beat], [camera: framing
→ push or reveal], [lighting: ambient + practical], [style], output intent:
narrative [shot type] with continuity-safe identity
```

**Example:**
```
Young chef with short dark hair, white apron, small scar above left eyebrow,
enters a dawn-lit kitchen and pauses at a steel counter, camera medium
frontal then gentle push to close-up on hands, cool ambient morning light
with warm practical highlights, grounded cinematic realism, output intent:
narrative transition shot with continuity-safe identity
```

---

### Fashion / Lifestyle

**Goal:** Style-forward motion with controlled elegance.

```
[Model: wardrobe anchor], [environment with texture detail], [camera: single
movement verb + pace], [lighting: key grade + ambient fill], [editorial
style], [secondary fabric/environment motion], output intent: [brand type]
fashion sequence [opener / cutaway / hero shot]
```

**Example:**
```
Model in tailored charcoal coat walks through glass-lined corridor after
rain, reflections visible on stone floor, camera tracks side profile at
steady pace, soft overcast key with silver-blue grade, editorial lifestyle
film style, subtle coat movement in wind, output intent: brand-ready fashion
sequence opener
```

---

### Multi-Shot Sequence

**Goal:** Edit-ready shots with tonal continuity.

```
Shot 1 [framing type]: [scene description].
Shot 2 [framing type]: [scene description].
Shot 3 [framing type]: [scene description].
Keep constant across all shots: [lighting grade, color palette, subject
identity descriptors], output intent: [edit-ready sequence for X]
```

**Example:**
```
Shot 1 wide establish warehouse interior; Shot 2 medium operator at machine;
Shot 3 close-up control panel hand action; keep same cool overhead lighting
and steel-blue grade, output intent: industrial brand documentary sequence
```

---

### Concept / Mood Test

**Goal:** Rapid direction comparison, fixed structure, variant aesthetics.

```
Same [subject + action + camera angle], generate [N] mood variants:
[variant 1 style], [variant 2 style], [variant 3 style]; preserve [locked
visual constants] in every variant, output intent: direction test for
pre-production mood alignment
```

**Example:**
```
Same rooftop violin performance at midnight, same subject pose and camera
angle, generate three mood variants: noir monochrome, neon magenta-blue,
warm amber haze; preserve subject silhouette and instrument details in every
variant, output intent: direction test for pre-production mood alignment
```

---

## Common Mistakes to Avoid

| Mistake | Why It Fails | Fix |
|---|---|---|
| Vague camera language (`"cinematic camera"`) | Model chooses randomly | Use one explicit verb: `push-in`, `orbit`, `track` |
| Stacking contradictory styles | Visual drift across reruns | Pick one style family and reinforce with palette cues |
| No subject priority | Model focuses on background | Name hero subject first, repeat key identity traits |
| Too many scene changes in one prompt | Loses coherence | One prompt = one scene or one planned shot sequence |
| Weak environment description | Flat, generic mood | Add location, time of day, and physical surface details |
| No motion hierarchy | Chaotic, unreadable frame | `Primary action: X. Secondary motion: Y.` |
| Missing output intent | Good-looking but unusable | End every prompt with `output intent: [specific use]` |
| Changing subject descriptors between reruns | Identity drift | Lock descriptors in the same word order every time |
| Overloading one reference image | Visual collision | Separate subject identity, style, and environment refs |

---

## Iterative Prompting Strategy

Use a versioned workflow for client-ready output:

```
V1 — Direction draft: broad scene, test composition and subject
V2 — Structure pass: lock camera verb, add lighting direction
V3 — Consistency pass: fix identity anchors, add motion hierarchy
V4 — Polish pass: refine style cues, add output intent, reduce noise
```

Between versions: **keep what worked, rewrite only the variable you want to
improve** (camera path, motion speed, lighting contrast, subject emphasis).

---

## Technical Limits (Wan 2.7)

| Parameter | Limit |
|---|---|
| Max prompt length | 5,000 characters |
| Max reference images | 3 per request (editing mode) |
| Max video duration | 15 seconds |
| Output resolution | Up to 1080p |
| First & last frame control | Supported |
| Native audio sync | Supported |
| Instruction-based editing | Supported |

---

## Skill Behavior Rules

1. **Never re-describe a reference image** — describe the motion FROM it.
2. **Never use more than one camera verb per shot** — pick the strongest one.
3. **Always end with output intent** — it anchors usability.
4. **When references conflict** — ask the user which role each reference plays
   before building the prompt.
5. **For video cloning** — extract and list locked constants explicitly before
   writing the new scene description.
6. **For editing requests** — list what stays unchanged before writing the edit
   instruction.
