# video-editing

Claude skills used for video editing. Each folder under `skills/` is one skill (a `SKILL.md` plus any references, scripts and templates it uses). To use one, copy its folder into `~/.claude/skills/` (or a project's `.claude/skills/`).

| Skill | What it does | Source / licence |
| --- | --- | --- |
| [isoform-premium-talking-head-edit](skills/isoform-premium-talking-head-edit/SKILL.md) | Edits a talking-head recording into the Isoform premium short-form style: word-synced two-tier captions, say-it-see-it tiles, card and dark scenes, CTA ending. | Isoform (own skill) |
| [eyes](skills/eyes/SKILL.md) | Watches and analyses videos: indexes a video, searches what was said or shown with timestamps, and measures a reference's editing style (pacing, captions, audio, colour). Needs the claude-eyes tool installed. | [claude-eyes](skills/eyes/LICENSE), MIT, © 2026 Moritz Kremb |
| [earshot](skills/earshot/SKILL.md) | Makes interface sounds and foley for games, animations and videos when no recording is at hand. Needs the earshot tool installed. | [earshot](skills/earshot/LICENSE), MIT, © 2026 Leon Lin |
| [real-sound](skills/real-sound/SKILL.md) | Builds a realistic soundtrack for code-made videos (Remotion and similar) from licensed recordings: cue design, mixing, mastering, licence audit. | [earshot](skills/real-sound/LICENSE), MIT, © 2026 Leon Lin |
| [moneyprinterturbo-video](skills/moneyprinterturbo-video/SKILL.md) | Creates a finished video from a topic or script with MoneyPrinterTurbo (voice-over, stock footage, subtitles). Needs MoneyPrinterTurbo installed. | [MoneyPrinterTurbo](skills/moneyprinterturbo-video/LICENSE), MIT, © 2024 Harry |

The third-party skills are copied unchanged from their open-source projects, and each folder keeps that project's licence.
