# Planetary Alignment Orrery

A 3D solar system you can run through time with your hands. Grab a planet, drag it around its orbit, and every other planet moves to where it really was (or will be) on that date.

![Mercury, Earth, Mars and Saturn lined up through the Sun on 4 July 2033](screenshot.png)

**Status: alpha (0.1.0).** It works, it is fun, and the hand tracking still needs tuning. Expect things to change.

**Live demo:** <https://bcrabs.github.io/planetary-alignment-orrery/>

## What it does

- Shows Mercury through Saturn at their real positions around the Sun for any date from 1600 to 2500
- Lets you run time forward or backward, or drag a planet to pick the date
- Spots alignments: three or more planets within 15° of one straight line through the Sun
- Tracks one hand through your webcam, so you can do all of that without touching anything
- Falls back to mouse and touch when there is no camera

## Why I built this

My daughter is fascinated by astronomy and space. One day she asked me how the planets were lined up when she was born, and I wanted to show her instead of just telling her. My first plan, a long time ago, was to build it around a Kinect because of its sensor. But I was never great with graphics or animation, so the idea got tabled. With the tools around today, it finally came together, and I think people could do some really cool things with it. So take it, use it, change it. I'd love to see where it goes.

## Run it

It is one HTML file with no build step.

```sh
git clone https://github.com/bcrabs/planetary-alignment-orrery.git
cd planetary-alignment-orrery
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

Mouse and touch controls work from anywhere. The webcam only works when the page is served over `https` or from `localhost`, because browsers [limit camera access to secure contexts](https://developer.mozilla.org/docs/Web/API/MediaDevices/getUserMedia).

## Controls

### Mouse and keyboard

| Action | Control |
| --- | --- |
| Move a planet (and the date) | Drag the planet along its orbit |
| Scrub time | Mouse wheel (hold Shift for 10x), or drag the time ribbon |
| Step one day | Left / Right arrow (hold Shift for 30 days) |
| Play or pause | Space |
| Turn the view | Drag empty space |
| Zoom | Ctrl + wheel, or pinch on a trackpad |

### Touch

| Action | Control |
| --- | --- |
| Move a planet | Drag it |
| Scrub time | Drag the time ribbon |
| Turn the view | Drag empty space |
| Zoom | Pinch |

### Hand tracking

Turn on hand control, pick a camera, then start tracking.

| Action | Control |
| --- | --- |
| Start or stop tracking | T key, or the Start tracking button |
| Stop tracking | Esc |
| Aim | Move an open hand. The ring follows your palm. |
| Grab a planet | Close your hand (or pinch) over it, move, then open to let go |
| Run time | Close your hand on empty space, then move right (forward) or left (back) |
| Fix a mirrored camera | F key, or the Flip button |

Starting tracking pauses the clock so the planets hold still while you reach for one.

## How it works

- **Positions** come from [Astronomy Engine](https://github.com/cosinekitty/astronomy). Each frame, the current date goes in and every planet's heliocentric position comes out.
- **The scene** is drawn with [three.js](https://threejs.org/). Distances are square-root compressed so Mercury and Saturn fit on one screen. Planet sizes are not to scale.
- **Dragging a planet** turns your cursor into an angle around the Sun, then searches for the nearest date when that planet sits at that angle.
- **Alignments** compare each planet's heliocentric longitude, so planets on opposite sides of the Sun count as lined up too.
- **Hand tracking** uses [MediaPipe Hands](https://github.com/google-ai-edge/mediapipe), which finds 21 points on your hand in each camera frame. The page turns those points into a palm cursor and an open or closed state.

All of the astronomy math sits in one block in `index.html`, between the `CORE-BEGIN` and `CORE-END` comments.

## Privacy

Camera video is processed in your browser and is never uploaded. The page stores two small settings in your browser's local storage: which camera you picked, and whether it is flipped.

The page does load its libraries from [jsDelivr](https://www.jsdelivr.com/) and its fonts from Google Fonts, so those two services see a normal page request. Every script is pinned to an exact version with a Subresource Integrity hash.

## Known limits

- Hand tracking has only been tried on one setup so far. Different cameras, lighting and hands may need different thresholds. They are named constants near the top of the hand-tracking section.
- One hand at a time, and no zoom gesture yet.
- Built and checked in desktop Chrome and Safari. Phone browsers have not been tested yet.
- Uranus and Neptune are not included.

## Built with

| Library | Version | License |
| --- | --- | --- |
| three.js (with OrbitControls) | 0.128.0 | MIT |
| Astronomy Engine | 2.1.19 | MIT |
| MediaPipe Hands | 0.4.1675469240 | Apache-2.0 |

## Contributing

Bug reports and ideas are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Copyright 2026 Brandon Crabtree.

Licensed under the [Apache License 2.0](LICENSE). In short: you can use and change this, but you need to keep the copyright notice and the [NOTICE](NOTICE) file with it, and mark the files you changed.
