---
name: idncraft-remotion-video-prompt
description: Use when turning a video brief or creative reference into a standalone, copy-ready Remotion implementation prompt with asset inventory, format, timeline, scenes, motion, audio, and fallbacks.
argument-hint: "<VIDEO_BRIEF_OR_REFERENCE> [duration] [aspect-ratio] [resolution] [fps]"
---

# Remotion Video Prompt

Create one detailed, copy-ready prompt instructing an AI coding agent to build a rendered video using Remotion in the recipient's current workspace. This skill generates the prompt only; it does not implement the Remotion project or generate media assets.

## Workflow

1. Parse the user's brief and inspect any supplied references/assets that are available in this session. Extract the goal, audience, platform, duration, aspect ratio, pixel dimensions, frame rate, language, visual direction, script/copy, audio, and delivery format. Infer ordinary omissions conservatively; ask only for decisions that materially change the video.
2. Make an explicit asset inventory before writing the final prompt. Categorize each item as **provided and usable**, **provided but needs processing**, **missing but required**, or **optional**. Record filenames/paths only when actually available, plus intended use, timing, crop, and any known license/source constraints. Never claim an asset exists based on a URL, filename guess, or prior context.
3. Resolve required missing assets before producing a final build prompt. Ask the user to choose among generating/commissioning the asset separately, using a clearly labeled placeholder, or adapting the concept to available assets. Do not ask about optional assets; mark them optional and prescribe a fallback.
4. If asset-generation tools are available and the user requests asset creation, create assets as a separate deliverable first; then inventory the actual generated files and reference those exact files in the Remotion prompt. Do not imply this prompt-writing skill itself creates images, video, fonts, or audio.
5. Generate a self-contained implementation prompt. The destination coding agent may not receive the original references or chat, so inline all relevant creative and production requirements. Do not assume a specific repository, framework setup beyond Remotion, API, paid stock service, or unavailable file.

## Asset Selection and Gaps

The final prompt must contain an asset manifest table with columns: asset ID, role, exact available file/path or `TO CREATE`, required time range, visual/audio specifications, and fallback. Include, as relevant:

- Brand assets: logo, product images, portraits, illustrations, fonts.
- Footage/stills: subject, shot type, orientation, crop/safe area, duration, and transition.
- Audio: voiceover, music, SFX, exact files, start/end, ducking/mix intent, and silence fallback.
- Generated graphics: titles, lower thirds, charts, icons, backgrounds, overlays.

Do not put nonexistent asset paths into the prompt. If an asset must be created by the coding agent, specify a feasible method (CSS, SVG, canvas, procedural graphic, or clearly labeled placeholder) and forbid representing a placeholder as genuine photography/brand media. For external media, require lawful/licensed sources and recording the source; do not invent download URLs.

## Video Build Specification

The final prompt should follow this structure and fill it from evidence/user choices:

1. **Build instruction and video goal**: what to render, intended audience, platform/use, and emotional/message goal.
2. **Production specs**: duration, aspect ratio, exact pixel dimensions, fps, codec/container if known, background/alpha needs, and any platform-safe margins. If omitted, choose a sensible default and explicitly label it as an assumption (typically 1920x1080, 30 fps for landscape; adapt for requested platform).
3. **Creative direction**: visual world, palette, typography, composition, pacing, image treatment, transition language, and what to avoid.
4. **Narration and on-screen copy**: exact supplied script/copy, language, pronunciation notes if supplied; if no script, write concise original copy only when the user asks for copywriting, otherwise use minimal labels or request the missing narration decision if essential.
5. **Timeline and scene breakdown**: scene IDs, start/end time and frame ranges, purpose, visual composition, asset IDs, on-screen text, entrance/exit, transitions, and audio cues. Ensure timing sums to total duration and avoid overlaps unless intentional.
6. **Motion and Remotion implementation notes**: use frame-driven deterministic animation; specify easing, stagger, holds, transition durations, and reusable scene/component suggestions. Label component names as suggestions, not existing project APIs. Avoid wall-clock timing and nondeterministic animation.
7. **Audio plan**: voice/music/SFX layering, start/end, fades, ducking, and muted/no-audio fallback. Do not invent unavailable audio files.
8. **Asset manifest and fallbacks**: include the resolved inventory and exact paths for available assets only.
9. **Acceptance checks**: render the requested composition, verify duration/frame count and dimensions, review representative frames and full playback, check text readability/safe areas, confirm assets resolve, verify audio levels/fades, and run available project checks. Do not claim a render/test passed unless performed.

## Questions and Defaults

Ask a concise question only when a missing required asset or creative decision blocks a coherent prompt. Prefer a single bundled question listing the exact missing items and concise options. If the user says to proceed with placeholders, make placeholders explicit in the build instructions and acceptance criteria. Never stall over routine omissions: infer a reasonable production default, label it, and continue.

## Output Format

Return only one fenced `text` block containing the finished Remotion implementation prompt. No preamble or explanation outside the block.
