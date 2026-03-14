# FunscriptForge Editor

Beat-driven, multi-source video editor for funscript creators.

## What it does

- **Scene detection** — finds natural split points in video automatically
- **Beat detection** — extracts BPM, downbeats, and onsets from audio
- **Motion analysis** — optical flow + pose estimation to detect motion rhythm from video
- **Multi-source editing** — interlace clips from multiple videos on beat boundaries
- **Spatial cropping** — crop left/center/right thirds or custom regions
- **Funscript generation** — produce a first-draft funscript from the same beat grid
- **Export** — finished video + funscript ready for FunscriptForge

## Signal sources

| Signal | Library | Drives |
|---|---|---|
| Downbeats / phrase boundaries | madmom | Phrase structure |
| Beat tracking | librosa | Cycle / pattern timing |
| Onset detection | librosa / aubio | Individual actions |
| Source separation | demucs | Music vs voice isolation |
| Scene cuts | PySceneDetect | Phrase boundaries (hard rule) |
| Optical flow | OpenCV | Motion magnitude / direction |
| Pose estimation | MediaPipe | Body keypoint velocity |

## Output

- `{name}.device.funscript` — velocity-capped for mechanical devices
- `{name}.estim.funscript` — clean draft for estim, ready for [funscript-tools](https://github.com/edger477/funscript-tools)
- `{name}_edited.mp4` — beat-cut video

## Pipeline

```
The Editor                →    FunscriptForge    →    Escript Player
scene detect                   fix + transform        play + feel
beat-cut video                 device + estim
multi-source edit              export
```

## Status

Early development. Test case: VictoriaOaks (continuous techno, 1:33).

## License

MIT — see LICENSE
