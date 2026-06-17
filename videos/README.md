# Exercise demo clips

`achilles-prehab.html` expects six ~10-second MP4 clips in this folder. Until a
clip exists, the card shows a "drop file here" placeholder; once the file is
present the `<video>` player takes over automatically.

| File | Exercise |
|------|----------|
| `1-isometric-calf-hold.mp4`   | Isometric calf holds |
| `2-heavy-slow-calf-raise.mp4` | Heavy slow calf raises (straight knee) |
| `3-seated-calf-raise.mp4`     | Seated / bent-knee calf raises |
| `4-eccentric-heel-drop.mp4`   | Eccentric heel drops off a step |
| `5-knee-to-wall.mp4`          | Ankle dorsiflexion (knee-to-wall) |
| `6-pogo-hops.mp4`             | Pogo hops |

## Generating the clips with Hypogen (Higgsfield)

The exact text-to-video prompt for each clip is embedded in
`achilles-prehab.html` under each card's "Show video generation prompt"
toggle. Suggested model: `kling3_0_turbo` (fast text-to-video), 10s, 16:9, 720p.

> Note: generation needs a connected Higgsfield/Hypogen account. In the session
> where this file was created, the service returned `User not found`, so the
> clips could not be rendered yet — connect the account, generate, and drop the
> MP4s here using the filenames above.
