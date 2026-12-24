<h1 align="center">Learn anything in 3D</h1>

<p align="center"><b>Learn everything by building a little 3D world of it.</b><br>
Pick a subject. An AI builds you a 3D lesson that you can watch like a film and play with like a toy.</p>

<p align="center"><img src="images/lesson.webp" alt="A 3D lesson in motion: the layers of a page come apart, a table comes back box by box, a penguin stands on a calendar, a gate throws out a wrong fact, and cards spread over a globe" width="100%"></p>

<p align="center"><sub>Parts of a finished lesson about how AI finds answers in documents (RAG and vectors). <a href="#the-lesson-in-the-pictures-how-ai-finds-answers-in-your-documents">What you see here</a></sub></p>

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

## The lesson in the pictures: how AI finds answers in your documents

All pictures here come from one real lesson with 28 steps. Its subject is the search behind **RAG** (retrieval-augmented generation). RAG means: before an AI answers, it first looks up the right passages in your own documents, so it doesn't have to answer from memory.

Real documents are often dry, so the lesson uses the handbook of an invented zoo. That is why there is a penguin. One question travels through everything: *"What do the black and white birds get for lunch?"* The handbook never says "black and white birds", and it never says "lunch". How can a computer still find the penguins' feeding times?

**1. Read the page.** For a computer, a PDF has no words, headings or tables. It only has letters, lines and pictures at certain places. The lesson pulls the page apart and builds the table back, box by box.

![A page of a zoo handbook, its text, table lines and picture floating in separate layers](2-build-your-lesson/look/pull-it-apart.png)

**2. Know what is valid.** A rule can start later, be moved or be cancelled. Drag the flags and the penguin to see which rule counts today.

![A calendar in 3D with a green bar, a flag that says "Opens on 1 May" and a penguin that stands on today](2-build-your-lesson/look/move-through-time.png)

**3. Don't trust the AI blindly.** The AI suggests facts from the text. Simple code then looks for the exact quote. Here the AI swapped two digits, 560 instead of 650, and its fact lands on the floor.

![A gate between an AI model and a shelf with three stored facts. A fourth fact lies on the floor, marked "not in the text"](2-build-your-lesson/look/test-it-at-the-gate.png)

**4. Turn meaning into numbers.** The handbook is cut into 65 small cards. A small language model gives each card a list of 384 numbers, called a **vector** or **embedding**. You can imagine it as an arrow. Texts with a similar meaning get arrows that point in a similar direction, even when they share no words. The question becomes an arrow too, and the cards with the smallest angle to it win. The number on each card, for example 0.47, is this closeness (**cosine similarity**).

![A glass globe covered with small cards. Lines show the cards closest to a question](2-build-your-lesson/look/explore-a-landscape.png)

A globe has only 3 directions, not 384, so the picture is a simplified shadow of the real thing. The lesson says so on the same screen. That is what this kit means by honest.

**Your subject will look different.** Steel needs a furnace, not a globe. The kit teaches the AI the method and the look, and it invents new scenes for your subject.

## What is in the kit

| File | What it is for |
|---|---|
| [`1-describe-your-subject/interview-prompt.md`](1-describe-your-subject/interview-prompt.md) | a prompt for any AI chat. It interviews you and writes your subject file |
| [`1-describe-your-subject/subject-form.md`](1-describe-your-subject/subject-form.md) | the same as an empty form |
| [`1-describe-your-subject/examples/`](1-describe-your-subject/examples) | three filled forms: a language model, a home loan, steel |
| [`2-build-your-lesson/build-prompt.md`](2-build-your-lesson/build-prompt.md) | what to give to the coding AI, and what to say when something isn't good yet |
| [`2-build-your-lesson/lesson-kit.md`](2-build-your-lesson/lesson-kit.md) | the guide for the AI: story, scenes, look, honesty, tests. It also contains a small tested engine |
| [`2-build-your-lesson/look/`](2-build-your-lesson/look) | pictures that show the AI the look |
| [`AGENTS.md`](AGENTS.md) | short instructions for an AI that opens this repository |

## Questions

**Which AI do I need?** For step 1, any chat. For step 2, one that can write files, run programs and open a browser. The kit was developed with Claude Code. Others should work too, but they are not tested yet. [Tell us](../../issues/new/choose) how it went.

**What does it cost?** The kit is free. The AI tool has its own price or limits. A full lesson is a big job for an AI, so start with a short one of 8 to 12 steps.

**Does the lesson need the internet?** No. A finished lesson is two files and loads nothing from outside.

**How new is this?** Very. The kit was made from two finished lessons that worked well. Yours may be one of the first with a new subject, so expect a few rounds of "make this clearer".

**Can I trust what it teaches?** Check it, as with everything an AI writes. The kit tells the AI to give sources and to mark what is invented, but it can still be wrong.

## Show us your lesson

Built something? [Open an issue](../../issues/new/choose) with a picture. And if you like the idea, a star helps other curious people find it.

## Licence

[MIT](LICENSE) for everything in this repository: download it, use it and change your own copy. The engine installs other free libraries with their own licences: [three.js](https://threejs.org) (MIT), [GSAP](https://gsap.com/standard-license) (its own free licence), [n8ao](https://github.com/N8python/n8ao) (CC0), [postprocessing](https://github.com/pmndrs/postprocessing) (Zlib), [esbuild](https://esbuild.github.io) (MIT) and the fonts Jost, DM Mono and Source Serif 4 (OFL).
