# Recorded English dialogue

The ordered tutorial lives in `src/show/tutorial.ts`. Each beat has a stable `id`, temporary English `text`, an optional physical `action`, and optional `practiceAfter` gate. Change the text without changing action IDs. The opening is in `src/show/content.ts`.

Place audio files here and map existing beat IDs in `manifest.json`, for example:

```json
{
  "opening": "/show-audio/opening.mp3",
  "climb-goal": "/show-audio/climb-goal.mp3",
  "key-lure": "/show-audio/key-lure.mp3",
  "gm-answer-0": "/show-audio/gm-built-this.mp3",
  "gm-goodbye": "/show-audio/goodbye.mp3"
}
```

Missing entries use browser English speech with timed captions as fallback. Sentence IDs such as `climb-goal-1` keep captions short; a whole-beat recording displays the entire beat. Only map files that exist.

Move left and move right retain a two-second instruction display. Other lines end when their audio ends. The original ending laugh is already included; the curtain closes after it finishes.

There is no fixed room or total duration. Next Step releases a practice gate or skips speech; it does not cancel a running physical demonstration. With automatic advance enabled, an unattended show continues through practice gates without waiting. Rebuild and repeat the full real-time rehearsal after replacing scripts or recordings; report the actual duration.
