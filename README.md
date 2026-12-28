# SHHHIP IT

Your audience has **90 seconds** to ship a Christmas release in this browser game. Get louder and quieter together to follow the gold wave, clap through a merge conflict, and stay silent for the final five seconds. One giggle at 99% can break the build.

Built for the [Codex Xmas Hackathon](https://luma.com/shipmas-with-codexsg) on 22 December 2026 and published on ChatGPT Sites.

**[Play SHHHIP IT](https://shhhip-it.jjir0.chatgpt.site/)** in your browser. Audio stays on your device. Choose **Manual mode** to play without a microphone.

![A sleeping engineer beside a Christmas tree. The gold target starts at 55%, the blue volume dot at 0%, and the clock at 90 seconds.](docs/SHHHIP-IT-gallery.png)

## Run a Demo

- **With a crowd**, share one screen and choose **Play with mic**. Allow microphone access and stay quiet for two seconds while the game measures background noise.
- **On your own**, choose **Manual mode** and press `5`. The blue dot moves to 50%, inside the gold band around the opening 55% target. The progress bar advances at full speed.

### Controls

Match the blue dot to the gold square. In manual mode, drag the slider or use the arrow keys to adjust the level. Look to the right of the white line to see the next five seconds.

| Cue | What the Room Does | Manual Mode |
| --- | --- | --- |
| Freeze | Stay quiet until the countdown ends. | Press `Space` to mute. |
| Clap | Clap three times with gaps. | Press `C` three times. |
| Dark mode | Pause, then make one sound. | Press `D`. |

**Reach 99% with more than seven seconds left.** The final checkpoint gives you two seconds to settle, then five seconds to stay silent. The clock keeps running.

## Microphone Behaviour

The game [measures volume locally](app/dist/mic.mjs) without recording or uploading audio. The [game loop](app/dist/app.mjs) smooths the signal as you follow the wave but uses the direct reading at checkpoints so brief claps register. Any sound that crosses the threshold can count as a clap.

## Tech Stack

| Purpose | Technology |
| --- | --- |
| Interface | HTML and CSS |
| Scoring and timing | JavaScript |
| Microphone access | `getUserMedia()` |
| Volume measurement | Web Audio API |
| Wave display | Canvas API |

## Run Locally

Use Git and Python 3. No build step is required.

```sh
git clone https://github.com/jiroprudencio/shhhip-it.git
cd shhhip-it
python -m http.server 4205 --bind 127.0.0.1 --directory app/dist
```

Open [the local game](http://127.0.0.1:4205/). Run `node --test` from the repository root with Node.js 24 to check scoring, timing, and microphone handling.

## Further Reading

- [Contributing and browser checks](CONTRIBUTING.md)
- [Release checks and known limitations](REVIEW.md)
