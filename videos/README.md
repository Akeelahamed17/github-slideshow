# Exercise demo clips

`achilles-prehab.html` expects six ~10-second MP4 clips in this folder. Until a
clip exists, the card shows a "drop file here" placeholder; once the file is
present the `<video>` player takes over automatically.

| File | Exercise | Status |
|------|----------|--------|
| `1-isometric-calf-hold.mp4`   | Isometric calf holds | pending credits |
| `2-heavy-slow-calf-raise.mp4` | Heavy slow calf raises (straight knee) | pending credits |
| `3-seated-calf-raise.mp4`     | Seated / bent-knee calf raises | pending credits |
| `4-eccentric-heel-drop.mp4`   | Eccentric heel drops off a step | ✅ generated (veo3_1_lite, 4s) |
| `5-knee-to-wall.mp4`          | Ankle dorsiflexion (knee-to-wall) | pending credits |
| `6-pogo-hops.mp4`             | Pogo hops | ✅ generated (veo3_1_lite, 4s) |

Two clips (#4, #6) were generated on the free plan's 10 credits (≈4 cr each at
4s). The remaining four need more credits — a full 10-second `kling3_0_turbo`
clip is ~15 credits each, so the other four are ~60 credits.

## Generating the clips with Hypogen (Higgsfield)

The exact text-to-video prompt for each clip is embedded in
`achilles-prehab.html` under each card's "Show video generation prompt"
toggle. Suggested model: `kling3_0_turbo` (fast text-to-video), 10s, 16:9, 720p.

> Note: generation needs a connected Higgsfield/Hypogen account. In the session
> where this file was created, the service returned `User not found`, so the
> clips could not be rendered yet — connect the account, generate, and drop the
> MP4s here using the filenames above.
