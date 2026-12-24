<h1 align="center">Learn anything in 3D</h1>

<p align="center"><b>Learn everything by building a little 3D world of it.</b><br>
Pick a subject. An AI builds you a 3D lesson that you can watch like a film and play with like a toy.</p>

<p align="center"><img src="images/lesson.webp" alt="A 3D lesson in motion: the layers of a page come apart, a table comes back box by box, a penguin stands on a calendar, a gate throws out a wrong fact, and cards spread over a globe" width="100%"></p>

<p align="center"><sub><b>This is only one example.</b> Your lesson will be about your own subject, with its own scenes.<br>The one in the film explains how AI finds answers in documents. <a href="about-the-example.md">More about it</a></sub></p>

How is steel made? How does a home loan work? What happens inside a language model? What does your own machine, factory or app really do?

This is a kit of prompts, instructions and pictures. You fill in what you want to understand, give the files to an AI that can write code, and get your own interactive lesson for tablet, computer and phone. **You don't need to be a programmer.**

## How it works

**1. Describe your subject.** Copy the [interview prompt](1-describe-your-subject/interview-prompt.md) into any AI chat. It asks you a few easy questions and writes your `my-subject.md`. You can also fill in the [form](1-describe-your-subject/subject-form.md) yourself.

**2. Let an AI build it.** Give your `my-subject.md` and this kit to a coding AI. The [build prompt](2-build-your-lesson/build-prompt.md) tells you which files and what to write.

**3. Play.** Press Play, or stop anywhere and turn, drag, tap and break things.

### In a hurry?

If your coding AI can read GitHub, paste this and change the last line:

```text
Read https://github.com/ahmetguder25/learn-anything-in-3d and follow its AGENTS.md.
Build a lesson in a new folder.
SUBJECT: How a violin makes sound
```

## What makes these lessons different

- **One real thing travels.** You follow one drop, one part, one letter or one payment through the whole process.
- **You see what is hidden.** A panel shows what the machine really gets: the number, the rule, the result.
- **You can break it.** Switch a check off and watch the quiet damage. This teaches more than ten explanations.
- **Real rules behind every slider.** What a browser can calculate is calculated live.
- **It is honest.** Real, simplified and invented things are marked.

## A look inside

Four kinds of scenes from the example lesson. The AI invents new ones that fit your subject.

<table>
<tr>
<td width="50%" valign="top"><a href="2-build-your-lesson/look/pull-it-apart.png"><img src="images/pull-it-apart.webp" alt="A page of a zoo handbook, its text, table lines and picture floating in separate layers" width="100%"></a><br><b>Pull it apart</b><br>A slider separates the layers. This could also be an engine, a house wall or a cell.</td>
<td width="50%" valign="top"><a href="2-build-your-lesson/look/move-through-time.png"><img src="images/move-through-time.webp" alt="A calendar in 3D with a green bar, a flag that says Opens on 1 May and a penguin that stands on today" width="100%"></a><br><b>Move through time</b><br>Drag things along a calendar. This could also be a loan, a season or a recipe.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="2-build-your-lesson/look/test-it-at-the-gate.png"><img src="images/test-it-at-the-gate.webp" alt="A gate between an AI model and a shelf with three stored facts. A fourth fact lies on the floor" width="100%"></a><br><b>Test it at the gate</b><br>A check lets good things pass and throws bad ones out. This could also be a quality test or airport security.</td>
<td width="50%" valign="top"><a href="2-build-your-lesson/look/explore-a-landscape.png"><img src="images/explore-a-landscape.webp" alt="A glass globe covered with small cards. Lines show the cards closest to a question" width="100%"></a><br><b>Explore a landscape</b><br>Things that belong together live close together. This could also be stars, languages or music.</td>
</tr>
</table>

Click a picture to see it in full size. What the penguin is doing there: [about the example](about-the-example.md).

## Where does it work?

A lesson is a web page, made to fit every screen. You can name your device or screen size in the form, but you don't have to.

| Device | Tested? |
|---|---|
| iPad, 13 inch | Yes, a full lesson on a real one |
| Linux, with Chromium (the engine of Chrome and Edge), Firefox and WebKit (the engine of Safari) | Yes |
| iPhone, Android phone and tablet | At their screen sizes, in simulated Chromium. Not on real ones yet |
| Windows, Mac | Should work in any current browser. Not tested yet |

To **build** a lesson you need a coding AI. It can run on Windows, Mac or Linux. On a tablet or phone, use one that runs in the browser.

Something looks wrong on your device? [Tell us](../../issues/new/choose), with a screenshot.

## What is in the kit

| File | What it is for |
|---|---|
| [`1-describe-your-subject/interview-prompt.md`](1-describe-your-subject/interview-prompt.md) | a prompt for any AI chat. It interviews you and writes your subject file |
| [`1-describe-your-subject/subject-form.md`](1-describe-your-subject/subject-form.md) | the same as an empty form |
| [`1-describe-your-subject/examples/`](1-describe-your-subject/examples) | three filled forms: a language model, a home loan, steel |
| [`2-build-your-lesson/build-prompt.md`](2-build-your-lesson/build-prompt.md) | what to give to the coding AI, and what to say when something isn't good yet |
| [`2-build-your-lesson/lesson-kit.md`](2-build-your-lesson/lesson-kit.md) | the guide for the AI: story, scenes, look, honesty, tests. It also contains a small tested engine |
| [`2-build-your-lesson/look/`](2-build-your-lesson/look) | pictures that show the AI the look |
| [`about-the-example.md`](about-the-example.md) | what the pictures show, and why there is a penguin |
| [`AGENTS.md`](AGENTS.md) | short instructions for an AI that opens this repository |

## Questions

**Which AI do I need?** For step 1, any chat. For step 2, one that can write files, run programs and open a browser. The kit was developed with Claude Code. Others should work too, but they are not tested yet. [Tell us](../../issues/new/choose) how it went.

**What does it cost?** The kit is free. The AI tool has its own price or limits. A full lesson is a big job for an AI, so start with a short one of 8 to 12 steps.

**Does the lesson need the internet?** No. A finished lesson is two files and loads nothing from outside. On a computer you open it with a double click. A tablet or phone needs it as a web page.

**How new is this?** Very. The kit was made from two finished lessons that worked well. Yours may be one of the first with a new subject, so expect a few rounds of "make this clearer".

**Can I trust what it teaches?** Check it, as with everything an AI writes. The kit tells the AI to give sources and to mark what is invented, but it can still be wrong.

## Show us your lesson

Built something? [Open an issue](../../issues/new/choose) with a picture. And if you like the idea, a star helps other curious people find it.

## Licence

[MIT](LICENSE) for everything in this repository: download it, use it and change your own copy. The engine installs other free libraries with their own licences: [three.js](https://threejs.org) (MIT), [GSAP](https://gsap.com/standard-license) (its own free licence), [n8ao](https://github.com/N8python/n8ao) (CC0), [postprocessing](https://github.com/pmndrs/postprocessing) (Zlib), [esbuild](https://esbuild.github.io) (MIT) and the fonts Jost, DM Mono and Source Serif 4 (OFL).
