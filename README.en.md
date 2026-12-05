<div align="center">

<img src="docs/banner.jpg" width="100%" alt="limengjingfilm.skill: Know · Feel · Distance · Link">

# limengjingfilm.skill

**Every shot is an answer, never a decoration.**

A directing method for AI video. Decide what the audience must know and feel in this second,<br>then derive camera, light, action, sound and edit from it. When a generation fails, it tells you why and what to change.

![Agent Skill](https://img.shields.io/badge/Agent-Skill-c9a35a?style=for-the-badge)
&nbsp;
![Version](https://img.shields.io/badge/version-1.1.0-2b2b2b?style=for-the-badge)
&nbsp;
![Model agnostic](https://img.shields.io/badge/model--agnostic-Seedance%20·%20Kling%20·%20Jimeng-4a5a63?style=for-the-badge)
&nbsp;
[![MIT](https://img.shields.io/badge/license-MIT-4a7c59?style=for-the-badge)](LICENSE)

[简体中文](README.md) | **English**

[Why it's different](#why-its-different) · [At a glance](#at-a-glance) · [Before and after](#before-and-after) · [Quick start](#quick-start) · [Files](#files) · [Credits](#credits)

</div>

---

> The skill itself is written in Chinese and works best with Chinese prompts. This page explains what it does.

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
- **Emotion matrix**: eleven common emotions, each with its camera, light, colour and sound.
- **Diagnosis table**: work back from what you see on screen to the cause and the fix, plus an eleven-point pre-flight check and a log of real failures.
- **Acting and emotion** (new in v1.1): one line performed across six emotions, half-second micro-beats, a body-tell vocabulary, and three layers of sound.

Also included: fights written as question and answer, a ledger for where every force comes from and goes, a continuity ledger, and an A/B method to tell a model problem from a writing problem.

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

**Without an assistant**: read [SKILL.md](SKILL.md) before you write, then run the eleven questions in the [diagnosis table](references/diagnose.md).

## Files

```text
limengjingfilm.skill/
├── SKILL.md                    Core: four questions, shot card, prompt order, five rules
└── references/
    ├── emotion-matrix.md       Emotion → camera · light · sound
    ├── performance.md          Acting: emotion ladder, micro-beats, body tells, three sound layers
    ├── camera-light.md         Moves, lenses, light, colour, composition
    ├── action.md               Three-part action, fights as dialogue, force ledger, rhythm
    ├── continuity-edit.md      Continuity ledger, shooting for the edit, locking characters, A/B tests
    └── diagnose.md             Symptom table, eleven pre-flight questions, failure log
```

## Credits

This method was rebuilt after studying what many creators have shared publicly. Thanks to Adrian Punk, Alex · Selin, Li Yue, Arvin, 探路AI, Zidan, melies.co's film technique dictionary, and the official Seedance prompt guide.

## License

[MIT](LICENSE). See the [CHANGELOG](CHANGELOG.md) for updates.

<div align="center">
<sub>limengjingfilm · give every shot a reason</sub>
</div>
