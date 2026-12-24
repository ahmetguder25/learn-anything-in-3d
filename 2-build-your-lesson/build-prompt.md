# Build prompt

You need an AI that can **write files, run programs and open a browser**. The kit was developed with Claude Code. Other coding tools with the same abilities should work too, but they are not tested yet. It can run on Windows, Mac or Linux. On an iPad, a phone or a Chromebook, use one that runs in the browser, for example [Claude Code on the web](https://claude.ai/code).

## The short way: give it the link

If your AI can read GitHub, this is enough. Attach your `my-subject.md`, or write the subject into the last line.

```text
Read https://github.com/ahmetguder25/learn-anything-in-3d and follow its AGENTS.md.
Build the lesson for the attached my-subject.md in a new folder.
```

## The safe way: attach the files

Download this repository first (green button **Code**, then **Download ZIP**) and unpack it. Attach:

1. your `my-subject.md` from step 1
2. [`lesson-kit.md`](lesson-kit.md)
3. the pictures in the folder [`look`](look). If your AI takes only a few files, [`the-screen.png`](look/the-screen.png) is the most important one.

Then paste this:

```text
Build an interactive 3D lesson.

- my-subject.md says what the lesson is about and what I want.
- lesson-kit.md is your guide. Follow it from top to bottom. It also contains a tested engine: unpack it, don't write it again.
- The pictures show the look I want. Copy the look, not the subject.

Work in a new, separate folder. Don't change my other projects.
Don't start anything that costs extra money without asking me.
Never show an invented number as a real one.
Test it on all screen sizes, look at every step yourself, and tell me what you couldn't test.
It must work on every device. If my-subject.md names a device or a screen size, make it look best there.
At the end, give me a folder that opens on my computer with a double click, and a private web page for my tablet and phone if you can make one.
```

## When it is ready

- **It is boring somewhere?** Say: "Step 7 only tells me something. Let me do something there."
- **Too hard?** Say: "I don't understand step 12. Split it into two steps and start with an example."
- **A scene is confusing?** Say what you see. A screenshot helps a lot.
- **You found a mistake?** Ask for the source of that sentence.
