---
name: "isoform-premium-talking-head-edit"
description: "Edit a recorded talking-head video into Isoform's premium short-form style: word-synced two-tier captions, say-it-see-it tiles and mockups, card and dark scenes, CTA ending."
---

# Isoform premium talking-head edit

Use this skill whenever the user sends a recording of themselves speaking to camera (a reel, short, or vertical clip) and wants it edited in the Isoform style. The style was decoded from the user's reference video. The core idea: **every spoken idea is shown the moment it is said**. A word appears as a caption, and the thing it means appears as a tile, number, logo, screenshot or mock-up.

Do not rewrite the script. Edit what was said. If a word in the recording differs from the script, the recording wins.

## Inputs to collect (ask once, only for what is missing)

- The original video file (vertical 9:16 preferred, not a messaging-app compressed copy if a better one exists).
- The script or a note of changed words (optional, the audio is the source of truth).
- Brand assets: Isoform logo, accent colour, client logos or screenshots the script mentions (Queen's Closet, SS Architect, Architect Company, the travel agency), the handle to show in the CTA, the comment keyword.
- Missing assets are replaced by clean placeholder tiles with the name in text. Never invent screenshots, results or numbers. Any [bracketed] fact in a script that was not filled in is left out of the video or shown as a plain text tile, and flagged to the user.

## Output spec

- 1080 x 1920, 30 fps, H.264 + AAC, vertical 9:16, loudness around -14 LUFS, true peak under -1 dBTP.
- Keep the original voice track. Clean it lightly (noise reduction, gentle compression). Remove dead air: cut pauses longer than about 0.35 s and filler (um, uh) unless it is the hook.
- Deliver the final .mp4 plus a short note: what layouts were used, any facts or assets that were missing, and any words that were hard to hear.

## The five rules

1. **Say it, see it.** Each phrase gets a visual on the same beat: a number gets a tile or counter, a negative gets a crossed-out tile, a brand or client name gets its name or logo tile, a process gets a step pill or timer, a website gets a browser mock-up.
2. **Two-tier word-by-word captions.** Small white words carry the sentence; one chosen word per phrase drops in bigger, in the accent colour.
3. **Choose accent words deliberately.** Brand and client names, numbers and time, contrast or emotion words (crazy, solo, free, never, only), the key noun of the offer, and the comment keyword in the CTA. Roughly one accent per 2 to 4 seconds. Emotional words use an italic serif; names, numbers and nouns use bold sans.
4. **Change the layout every 3 to 5 seconds.** Never hold the same frame longer than about 5 s.
5. **Small context pills.** A frosted rounded chip at top-centre names the topic (for example "Isoform", "Building solo", "Not a registered company yet", "+ Follow for more updates").

## Look and feel

| Element | Spec |
| --- | --- |
| Palette | Warm cream background (about #EDE8DF), near-black text (#141414), one coral accent (about #D4694A; replace with Isoform's accent once the user provides it). Dark scene: near-black (#0B0B0B) with a faint accent-coloured dot grid. Max 3 colours plus white. |
| Type | Body words: Inter or Geist, medium weight. Emotional accent words: Instrument Serif italic (or similar high-contrast italic serif). Never more than these two families. |
| Caption position | Lower-left aligned, around 62 to 70 percent down the frame, inside the safe area (keep 120 px from each side and 250 px from the bottom). In card scenes the caption sits just above the face card. |
| Caption motion | Each word fades and lifts in (about 6 frames, slight upward ease) on the frame it is spoken. Earlier words in the same line dim to about 55 percent as new words arrive. A small secondary line may stack under the accent word to hold the rest of the phrase. The whole phrase fades out together at the pause. |
| Pills | Frosted glass rounded rectangle, 14 px radius or full pill, soft shadow, small icon plus label, top-centre at about 6 percent from the top. Fade and scale in over 8 frames. |
| Tiles | Rounded squares (about 24 px radius), frosted white with soft shadow, big number or icon in the centre, tiny label underneath. Pop in one at a time with a spring (slight overshoot). Maximum 3 on screen at once. |
| Counters | Numbers roll up to the target over 0.6 to 1.0 s with easing, then settle (for example 931 to 1,000, or 26,475 to 49,451 to 50,000+). |
| Negatives | Tile with a red hand-drawn cross over it for "no X" phrases. |
| Proof | Browser frame or email screenshot floats in with a small scale-up, slow zoom to the key area, and a hand-drawn red circle around the key number or word. For a call to action on a site, show a cursor moving and clicking the button. |
| Process or time | A step or timer pill that fills as each step is said (for example 0:00, 0:22, 1:15, 2:00 with a tick). |
| Face | Close, eye-level. Add subtle punch-ins (about 106 to 115 percent) on emphasis lines, alternating with the base framing, so that the face never feels static. Re-crop so the eyes stay in the upper third and the face is not hidden by captions. |
| Transitions | Short cross-dissolve or scale morph (6 to 10 frames). The face morphs smoothly between full-screen and the rounded card. No whooshes or glitch effects. |
| Audio | Voice only, plus very subtle soft clicks or pops (low volume) on tile and pill arrivals. No music unless the user asks, and if used, keep it 18 to 20 dB under the voice. |

## Layout templates (use in roughly this order)

- **A. Hook:** full-screen face, slow punch-in, two-tier captions, top pill. Used for the first 3 seconds and for emotional or surprising lines.
- **B. Cream card:** cream background, face shrinks into a rounded card at bottom-centre with soft shadow, a logo or topic header at top, and tiles popping in above the card, with captions between tiles and card. Used for lists, numbers, steps and comparisons.
- **C. Dark stat:** near-black background with dot grid, large rolling counter, small label, face card at bottom. Used for one big number or result.
- **D. Browser proof:** cream or dark background with a browser or email mock-up, zoom, red circle, cursor click, face card below. Used for client work, screens, checklists.
- **E. CTA:** full-screen face, a "Comment" label with the keyword inside a white pill with accent-coloured text, the word "follow" in accent, top pill "+ Follow for more updates". Last 3 to 4 seconds.

Typical order: A, B, A, D or C, A, E. Match the layout to the content of the sentence, not to a fixed schedule.

## Workflow

1. **Inspect** the file (duration, resolution, fps, audio). Extract the audio.
2. **Get word-level timing.** Prefer a local speech-to-text tool that outputs word timestamps (check what is installed, for example whisper or faster-whisper, and install if the network allows). If none works, ask the user for an auto-caption export (SRT or JSON with word times) from their phone editor, and say so plainly. Do not fake word timing by guessing.
3. **Clean the cut:** remove long pauses and fillers, keep natural breathing between sentences, and keep sentences intact.
4. **Beat plan:** split the transcript into phrases (one idea each, 1.5 to 4 s). For each phrase write: layout (A to E), accent word(s), visual (tile, counter, cross, pill, mock-up) and its start time. Save this plan as a short table in the work folder and show it to the user in the final note.
5. **Build.** Use whatever rendering path the session supports (for example Remotion or an HTML or canvas renderer driven by a JSON beat plan plus ffmpeg, or a motion tool if one is available). Build the five templates once, then drive them from the beat plan so every video looks identical in structure.
6. **Render** the video, then check it:
   - Extract frames at 2 per second and view them as contact sheets. Check that captions are on-beat with the voice, that no caption or pill overlaps the face or goes outside the safe area, that tiles never exceed 3, and that no frame is held longer than about 5 s.
   - Check the audio level and that there are no clicks at cuts.
   - Check spelling of all brand and client names against the user's script.
7. **Deliver** the .mp4 and the beat plan note. Offer a revision pass on accent words, layout order or pacing.

## Do not

- Do not copy another brand's logos, screenshots or wording from the reference video. Use the user's own brand and clients, and placeholder tiles when assets are missing.
- Do not add claims, numbers, client results or testimonials that are not in the recording or provided by the user.
- Do not overcrowd: one idea per phrase, one accent per phrase, at most 3 tiles on screen.
- Do not use default template looks (stock transitions, emoji stickers, neon glows, heavy drop shadows).
- Do not alter the speaker's meaning when cutting.

## Quality bar (final check before sending)

- [ ] Every number, name and offer spoken is also shown on screen.
- [ ] Accent words are the meaningful ones, not random.
- [ ] The layout changes at least every 5 s and fits the content.
- [ ] Captions are readable on a phone and inside the safe area.
- [ ] The CTA keyword matches what the speaker says.
- [ ] Loudness and levels are consistent; no dead air at the start or end.
- [ ] The look is the same across every video in the series.