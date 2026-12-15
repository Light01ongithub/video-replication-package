# Video Replication Package

Use this guide and its agent skills to study how a reference video tells a story, then produce an **original vertical 3D Short**. The workflow connects narration timing to character poses, camera paths, lighting, captions and export checks.

Start with the [master guide](MASTER_3D_STYLE_REPLICA_AND_FRAMEWORK.md). It includes a reusable production prompt, Three.js examples and measurements from three versions of the same 33.5-second film. You supply the story and reference. Your agent builds the scene and render scripts for each project.

## Start a project

1. Clone the repository and open its root in a coding agent that supports project skills. If your agent does not discover [`.agents/skills`](.agents/skills) automatically, point it directly to the relevant `SKILL.md` files below.
2. Choose a reference you can access and a different, documented story. Write down the physical action, the hidden reason it works and the single image that proves it.
3. Read Part II for the style rules and Part V for the lessons from production. Use the prompt below for a first pass or adapt the longer one in Part III.
4. Preview the hardest interaction at low resolution. Once the action reads clearly, render the whole timeline and run the checks in Parts III and IV.

```sh
git clone https://github.com/Light01ongithub/video-replication-package.git
cd video-replication-package
```

### Starter prompt

```text
Read MASTER_3D_STYLE_REPLICA_AND_FRAMEWORK.md, especially Parts III–V.
Reference = [link or local file]
Original story = [event, source and visual payoff]
Audience and language = [who will watch and narration language]

Study the reference for framing, movement, lighting and timing. Identify
what you could verify directly. Use original scenes, characters and audio.
Build a new project under projects/ using the relevant local skills.
Generate narration timestamps first. Make a beat sheet, then render
a low-resolution preview of the hardest action and the final reaction.
Review the preview, fix contact, framing and caption problems, then
render a 1080×1920, 30 fps MP4. Check the encoded result and record
the settings, measurements and remaining differences.
```

## Choose the tools you need

| Task | Start here |
| --- | --- |
| Sample frames and inspect captions | [Watch](.agents/skills/watch/SKILL.md) |
| Identify production methods shot by shot | [Rea Video](.agents/skills/rea-video/SKILL.md) and its [optional local source](.agents/vendor/rea-video) |
| Plan framing, blocking and camera moves | [Shot Director](.agents/skills/shot-director/SKILL.md) |
| Build the scene and animate the cast | [Three.js fundamentals](.agents/skills/threejs-fundamentals/SKILL.md) and [animation](.agents/skills/threejs-animation/SKILL.md) |
| Refine surface detail and light | [Textures](.agents/skills/threejs-textures/SKILL.md), [lighting](.agents/skills/threejs-lighting/SKILL.md) and [postprocessing](.agents/skills/threejs-postprocessing/SKILL.md) |

The guide can be read on its own. The example production workflow uses Node.js, Three.js r186, a WebGL browser, Playwright for frame capture and FFmpeg with FFprobe for encoding and checks. Watch uses Python 3.10+ and can use yt-dlp for URLs. Run `python .agents/skills/watch/scripts/setup.py --json` to check its local prerequisites. Install only the dependencies your chosen skills require. Review any external transcription or model settings before supplying private material.

## Refine a cut

Keep the narration, duration and export settings fixed while comparing visual changes. Save each version separately. Compare the same timestamps at phone size, then inspect individual frames around a missed beat.

| What you see | What to change | How to judge the result |
| --- | --- | --- |
| The world looks flat | Add a near object, a distinct middle distance and a hazy horizon. Orient grain and wear to the prop. | Track sideways and check parallax. Watch for shimmering textures. |
| Actors feel mechanical | Lead with gaze, add anticipation, pin the hand to the grip and let the body settle. | Mute the preview. Can you tell what the character decided and when? |
| Faces or mechanisms disappear | Adjust the key and fill before grading. Keep glow off white faces. | Compare the darkest and brightest frames with captions on. |
| Camera movement feels constant | Hold the reaction longer and concentrate travel around the reveal. | Inspect the joins at normal speed. Separate camera motion from subject movement. |
| The render looks right but the export feels wrong | Check audio trim, word offsets, frame rate, duration and near-still intervals on the MP4. | Use the FFmpeg and FFprobe commands in Part III. |

## Refine the guide

After each project, record the reference, frame rate, sample size, one observed problem, the change you tried, and what improved or regressed. Add the result to Part V. Compare like measurements at the same resolution and caption mask. Treat a single film’s results as a case study. When a technique works across several stories, update both the Part III prompt and the Part IV checklist so the next project benefits.

## Package scope

This repository contains the master guide, the local skill library and supporting resources. Production folders, rendered videos, extracted video frames, audio tracks and review players stay outside the package. Some bundled third-party examples refer to omitted media. Individual skills and vendored components retain their own license and notice files.
