<div align="center">

<img src="docs/banner.jpg" width="100%" alt="limengjingfilm.skill: Know · Feel · Distance · Link">

# limengjingfilm.skill

**Shoot a real live-action film with AI. You bring the idea; it gets it filmed.**

No need to know shot sizes, lighting or fight choreography. Describe your scene in plain words and it works like a professional crew,<br>turning the idea into precise prompts a video model can actually follow. Drama and action both covered; when a take fails, it tells you why and what to change.

![Agent Skill](https://img.shields.io/badge/Agent-Skill-c9a35a?style=for-the-badge)
&nbsp;
![Version](https://img.shields.io/badge/version-2.1.0-2b2b2b?style=for-the-badge)
&nbsp;
![Model agnostic](https://img.shields.io/badge/model--agnostic-Seedance%20·%20Kling%20·%20Jimeng-4a5a63?style=for-the-badge)
&nbsp;
[![MIT](https://img.shields.io/badge/license-MIT-4a7c59?style=for-the-badge)](LICENSE)

[简体中文](README.md) | **English**

[What it does for you](#what-it-does-for-you) · [Why it's different](#why-its-different) · [At a glance](#at-a-glance) · [Seven departments](#seven-departments) · [Before and after](#before-and-after) · [Quick start](#quick-start) · [Files](#files)

</div>

---

> The skill itself is written in Chinese and works best with Chinese prompts. This page explains what it does.

## What it does for you

| Where you are | How it helps |
| :--- | :--- |
| You can see the scene but can't write a pro prompt | Give it one plain sentence; it works through director, camera, lighting, acting, fight and editing, and hands back a prompt you can paste |
| You wrote "cinematic, epic, intense" and got nothing | A built-in translator turns feelings into where the light comes from, where the camera stops, which beat lands the hit, when the sound arrives |
| You want drama: a confession, a goodbye, a breakdown, a standoff | Emotion ladders, half-second micro-beats, body tells, dialogue coverage and the 180° line |
| You want action: fists, swords, one against many, power clashes | Fight setup card, 15-second skeleton, rhythm coordinates, safe and unsafe camera positions, an executable move library, effect lifecycles |
| Your takes are always almost right, so you just re-roll | Seventy-plus "symptom → cause → fix" rows: find the cause first |

## Why it's different

Most AI video prompts stack adjectives: "cinematic, blockbuster look, tense atmosphere, slow push-in". The model reads them and has nothing it can actually film.

limengjingfilm works the other way round:

| | The usual prompt | limengjingfilm |
| :--- | :--- | :--- |
| Starting point | The style you want | What the audience must **know** and **feel** right now |
| Camera | A list of move names | Each move says from where to where, how fast, and **where it stops** |
| Light and sound | Written separately | The emotion matrix points camera, light and sound **at one feeling** |
| When it fails | Re-roll the seed | Look up the symptom, **fix the cause**, then generate |

## At a glance

<img src="docs/flow-en.png" width="100%" alt="Four Questions → Shot Card → Emotion Matrix → Final Prompt → Diagnose">

**Four tools of its own**

- **Know · Feel · Distance · Link**: answer these before writing any shot. No answer to "Know" means cut the shot; no answer to "Link" means the edit will jump.
- **Shot card**: beat, frame, move, actor, light, sound, link. Seven fields, or no draft.
- **Emotion matrix**: twenty-four emotions, each with its camera, light (direction, hardness, colour, shadow ratio, source) and sound.
- **Diagnosis table**: seventy-plus "symptom → cause → fix" rows, a twelve-point pre-flight check, and a log of real failures.

## Seven departments

| Department | What you get |
| :--- | :--- |
| 🎬 Director | Blocking, shot size as information, dialogue coverage and the 180° line, ten composition rules, 15-second pacing |
| 🎥 Camera | Four camera axes, distance and focal length written as a pair, seven things every move must state, nine commonly confused moves, trigger points for compound moves, fallbacks when the model can't do it |
| 💡 Lighting and colour | A one-line light formula, one key light only, hardness and ratio, nine face patterns, opposing colours, a three-variable way to take any look apart |
| 🎭 Acting | One line across six emotions, half-second micro-beats, body tells, real-world imperfections |
| 🥋 Fight choreography | Fight setup card, 15-second skeleton and time-cost table, seven-beat writing, rhythm modes and slow-motion budgets, capacity limits, camera blacklist, executable move library, effect life cycle |
| ✂️ Editing | Continuity ledger, eight cut types, what to generate versus what to do in post, speed-ramp discipline, locking faces and sets, last-frame continuation |
| 🎨 Production design | Any look broken into nine mixable variables, twenty-two genres at a glance |

Plus a **424-entry film technique dictionary**: definition, when to use, when not to, look-alikes, how to prompt it, and what usually goes wrong.

## Before and after

One logline: **On a rainy night she pushes open the door of the old house and finds the person waiting for her is dead.**

<table>
<tr>
<th width="50%">Before: stacked adjectives</th>
<th width="50%">After: derived from the four questions</th>
</tr>
<tr>
<td valign="top">

```text
Cinematic, rainy night, a woman pushes
open the door of an old house and finds
a body on the floor, very shocked,
tense horror atmosphere, slow push-in,
blockbuster lighting, 4K ultra HD.
```

<sub>The model only gets mood labels: she freezes and "acts shocked", the camera drifts, and light comes from everywhere.</sub>

</td>
<td valign="top">

```text
[Shot 1 · 0–4s · unease]
Locked camera from inside, long lens.
A cold white flash of lightning cuts
through the door gap into the dark room.
The door opens a hand's width; half her
wet face shows. Stop just before she
steps over the threshold.
Sound: a clock ticking inside first,
rain muffled by the door.

[Shot 2 · 4–9s · suspense]
Her point of view, slow push down a dim
hallway, stopping at the living-room
door: a chair facing away, a still hand
hanging over its back.
Sound: the ticking grows closer;
everything else drops out.

[Shot 3 · 9–15s · trapped]
Frontal close-up, normal lens. Her
umbrella slips from her hand; she steps
back half a pace into the door frame
and stops breathing. Camera holds.
Lightning lights half her face; the
other half stays in black.
Sound: the dull thud of the umbrella,
then half a beat of silence.
```

</td>
</tr>
</table>

Each shot does one thing, every move has a stop, every light has a source, and sound pulls you in before the picture does. The full derivation is in [SKILL.md](SKILL.md).

Now a fight: **two swordsmen clash on the steps of an old temple.**

<table>
<tr>
<th width="50%">Before: summary words</th>
<th width="50%">After: fight choreographer and DP split the work</th>
</tr>
<tr>
<td valign="top">

```text
Two swordsmen fight fiercely at an old
temple, sharp moves, flashing blades,
360-degree orbit, one of them wins,
slow-motion close-up, epic look.
```

<sub>The opening poses, the moves blur, the orbit swaps faces, slow motion becomes a three-second freeze, and the ending is a victory photo.</sub>

</td>
<td valign="top">

```text
0–1.5s Medium close-up · 45° eye level ·
24mm ground-skimming track · following
both waists. A reaches the steps and
slashes at B's waist; B blocks upright,
sparks only where the edges meet, and
B is knocked back half a step.
1.5–5s Close-up · side, eye level · 35mm ·
small push with each strike. A: cut →
backhand diagonal → thrust to chest;
B: parry → turn aside → duck and stab at
A's ribs, pinned by A's returning blade,
both arms shaking.
...
12–15s Medium · locked side-on profile.
B flicks A's sword away; it lands on the
steps inside frame, bounces once, stops.
A backs off two steps, still finding his
balance. Hard cut as B's next strike
leaves the hand.
```

</td>
</tr>
</table>

## Quick start

**1. Install**

Give this to any AI assistant that supports Skills (Codex, Claude Code and others):

```text
Install the Skill in this GitHub repository:
https://github.com/cdlimengjing/limengjingfilm.skill
SKILL.md is at the repository root. Install it as limengjingfilm.
```

Or copy the whole folder into your assistant's skills directory.

**2. Hand it a scene**

```text
Use limengjingfilm.
Write a 15-second rainy-night scene in an old house:
she opens the door and finds the person waiting for her is dead.
Vertical, cold palette, output a copy-ready prompt only.
```

**3. Bring the result back**

If a generation misses, say "check it against the diagnosis table". It finds the cause from the symptom and gives you the fix instead of telling you to re-roll.

**Without an assistant**: read [SKILL.md](SKILL.md) before you write, then run the twelve questions in the [diagnosis table](references/diagnose.md).

## Files

```text
limengjingfilm.skill/
├── SKILL.md                    Core: four questions, crew map, workflow, shot card, seven rules
├── references/                 Read by department
│   ├── directing.md            Director: blocking, shot size, coverage, composition, pacing
│   ├── camera.md               Camera: axes, lenses, writing moves, look-alikes, fallbacks
│   ├── light-color.md          Lighting and colour: formula, face patterns, three variables
│   ├── emotion-matrix.md       Emotion → camera · light · sound
│   ├── performance.md          Acting: emotion ladder, micro-beats, body tells
│   ├── action.md               Fights: setup card, 15s skeleton, cost table, rhythm modes
│   ├── action-camera.md        Fight camera: shot specs, blacklist, close-quarters
│   ├── action-moves.md         Fight moves: move library, defence, effects, examples
│   ├── continuity-edit.md      Editing: ledger, cut types, post vs generation, models
│   ├── genre-looks.md          Looks: nine variables, genres
│   └── diagnose.md             QC: symptoms, twelve questions, failure log
└── lexicon/                    424-entry film technique dictionary
    ├── camera-movement.md      Camera movement 86
    ├── frame-angle-lens.md     Framing · angles · composition · lenses 93
    ├── light-color-atmos.md    Lighting · colour · atmosphere 73
    ├── time-edit-fx.md         Time · editing · optical effects 101
    └── genre-looks.md          Genres · viral looks 71
```

## License

[MIT](LICENSE). See the [CHANGELOG](CHANGELOG.md) for updates.

<div align="center">
<sub>limengjingfilm · give every shot a reason</sub>
</div>
