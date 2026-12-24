# Lesson kit: the guide for the AI

This file tells an AI how to build an interactive 3D lesson about any subject. People don't have to read it. Give it to your coding AI together with your `my-subject.md` and the pictures in `look/`, as described in [build-prompt.md](build-prompt.md).

The first part is the guide. The second part is a small tested engine that the AI unpacks from this file.

---

# Instructions for the AI

You are building an interactive 3D lesson. The person's `my-subject.md` says what it is about and how they want it. Its lines have names such as SUBJECT, LENGTH and MUST NOT APPEAR. For every line that is empty or missing, use these defaults:

| Line | Default |
|---|---|
| WHO IT IS FOR | one curious person, not an expert, who wants the real logic and the real math |
| ONE REAL EXAMPLE TO FOLLOW | you choose |
| MY SOURCES | find good ones yourself |
| WHERE IT CAN GO WRONG | find real cases |
| LENGTH | normal: 20 to 28 steps (short: 8 to 12, long: 30 to 35) |
| LANGUAGE | simple English |
| DEVICES | all of them: Windows, Mac, Linux, iPad, iPhone, Android |
| SCREEN SIZE | every size |
| LOOK | bright studio, never dark |
| MUST NOT APPEAR | private names, addresses, keys, passwords |
| SHOW ME THE PLAN FIRST | yes: show only the list of steps and wait. If nobody can answer you, go on |

If there is no `my-subject.md`, take the subject from the person's message. Ask a question only if you can't start without the answer. Numbers under "Notes for the builder" are a start, not a proof: check them, above all those marked "please check".

**The pictures.** The folder `look/` shows a finished lesson about another subject: how an AI finds answers in documents (RAG and vectors), with an invented zoo as its example. Look at every picture that you got, one by one and in full size. Copy the layout, the light and the level of care. Don't copy the subject or its scenes. If you got no pictures, go on: the text and the engine are enough.

| Picture | Look at |
|---|---|
| `the-screen.png` | the parts of the screen, with numbers (section 5) |
| `pull-it-apart.png` | layers that a slider separates |
| `move-through-time.png` | a time wall with things to drag |
| `test-it-at-the-gate.png` | a gate with a check, a shelf and a refused piece |
| `follow-the-links.png` | a web of things that point to each other |
| `explore-a-landscape.png` | a globe where near things belong together |
| `on-a-tablet.png` | the same lesson on a tablet that is held upright |

## 1. The idea in eight sentences

1. **One real thing travels.** Pick one concrete object and follow it through the whole process, from the first station to the last. Never explain "the process in general".
2. **One question pulls.** Ask it in step 1 and answer it near the end. The visitor should want to know.
3. **Show what can't be seen.** The best moments show what the machine, the cell, the clerk or the code really gets: the number, the pressure, the mark, the rule.
4. **One step, one idea, one thing to do.** If a step needs the word "also", make two steps.
5. **A real rule stands behind every control.** A slider changes a value in the real formula, and the scene, the number and the sentence all follow. Never fake a reaction.
6. **Let it break.** Give the visitor a switch that removes a check, and let them see the damage. This teaches more than ten explanations.
7. **It is a film and a toy.** Play runs the whole lesson without a touch. Every step can also be stopped, turned and tried.
8. **It is honest.** The visitor can always tell what is real, what is simplified and what is invented.

## 2. Understand the subject first

Don't draw anything yet. Read the sources, and search for good ones if you may. Then write a fact sheet for yourself (`facts.md`):

- **Stations:** what goes in, what happens, what comes out, who or what does it, how long it takes.
- **Numbers:** at least one real number for each station, with its unit and its source.
- **Rules and formulas:** the ones that really decide something, with one example worked out by hand.
- **The checks:** where something is measured, compared or refused.
- **Failures:** what goes wrong in real life, why, how people notice it, and what fixes it.
- **Common mistakes:** what most people believe about this subject that isn't true.
- **Open points:** what you couldn't confirm. These may not appear as facts.

If the subject is the visitor's own work, factory, data or software, look at the real thing and use its real names and numbers. Read only. Change nothing there.

## 3. Find the story

Choose these six things before you write any step:

| Part | Ask yourself |
|---|---|
| The traveller | Which one object can go through every station and stay recognisable? Give it one colour that nothing else has. |
| The question | What would a curious person ask about it? |
| The hidden thing | What do the machines or people inside see that nobody outside sees? |
| The surprise | Which fact makes people say "wait, really?" |
| The break | Which check, if you remove it, does the most visible damage? |
| The end | What can the visitor explain now that they couldn't before? |

A good shape for the whole lesson. Use it as a guide, not as a fixed order:

1. The place from above, and the question.
2. The traveller enters. Early stations, simple and quick.
3. The hidden rules: what is measured, compared, decided.
4. The hardest idea of the subject. Give it several small steps, each with one new thing.
5. Things that go wrong, spread over the lesson and not only at the end.
6. Everything together in one scene, with real cases to choose from.
7. The answer to the question, what is still weak or unknown, and a last toy to play with.

Group the steps into 4 to 7 chapters with short names. Write the list of steps first: title, the one idea, what the visitor does, what the panel shows. If the person wants to see the plan first, stop there, show it and wait. If not, go on.

## 4. Write the steps

These numbers come from two finished lessons that worked well:

| Part of a step | Good size |
|---|---|
| Title | 3 to 6 words. It says the idea ("One number decides"), not the topic ("Quality control"). |
| Story on the left | 40 to 70 words in 2 or 3 short paragraphs. The last one says what to try. |
| Panel on the right | 30 to 110 words, mostly numbers, small tables and one short note |
| Controls | 1 or 2, never more than 5. Only a few steps may have none. |
| Time in the film | 20 to 30 seconds |
| Actions the film does by itself | 2 to 4 for each step |
| 3D scenes | about one scene for every two steps. Steps that share a scene feel connected. |

**The words**

- Short, plain sentences. Everyday words first, then the technical word once, in bold, with its meaning.
- Speak to one person: "you". Be friendly and a little playful, but never childish.
- Don't restate what the picture already shows. Say what it means.
- Explain a formula with a real example first. Show the symbols after that.
- No em dashes, no slogans, no empty praise ("amazing", "powerful").

## 5. The screen

The numbers are the ones in `the-screen.png`.

- **Left:** chapter, title (1), story (2), controls (3). No box around it.
- **Middle:** the 3D scene (4). It has the most room.
- **Right:** one white panel (5), "what happens inside". It shows the real values, the rule and the result, and it changes while the visitor plays. It can hold a yellow note ("What goes wrong", "Good to know", "True story") or a green one for a fix.
- **Bottom:** a track (6) with one segment for each step, grouped by chapter, all of them clickable. Then the player (7): Reset, Back, Play, Next, "7 of 24" and Read aloud.
- **On a tall screen:** the scene is on top, and the story and the panel are below it.

## 6. The scenes

Build a scene that looks like the real thing or like a clear picture of the idea. A visitor should recognise it in one second. Never use floating boxes with words where a real shape is possible. These patterns fit most subjects:

| Pattern | Use it for | What the visitor does |
|---|---|---|
| Place from above | the whole factory, city, body or library, one tile or machine for each real thing | touch a tile, find the traveller |
| Line with stations | a process in order | stop it, change the speed, skip a station |
| Gate with a lamp | a check, a limit, an exam, a permit | move the limit, switch the check off |
| Cutaway | what is inside a machine, an organ, a building | pull a plane through it |
| Exploded view | parts and how they fit | slide the parts apart and together |
| Zoom through sizes | from the thing you can hold to the crystal, cell or atom | slide from big to small |
| Tank or flow | liquid, money, energy, people | open and close a valve, watch the level |
| Balance or lever | two forces, cost against benefit | add weight on one side |
| Time wall | what is valid, alive or running when | drag "today" along the wall |
| Family tree or web | what depends on what | touch one, see what it pulls along |
| Race or ranking | which option wins and why | change the weights, watch the order change |
| Layers | how something is built up over time | peel layers off |
| Landscape or globe | similarity, distance, risk, temperature | drag a point, see its neighbours |
| Twins | right next to wrong, before next to after | switch between them |
| Giant next to small | sizes that are hard to imagine | walk the camera past them |
| Loop | feedback, control, learning | run it one round at a time |
| Test bench | experiments that were really done | choose an experiment, see the real result |

Use at least eight different patterns in a normal lesson. If two scenes look alike, change one.

## 7. The look

- A bright photo studio. Soft blue sky at the top, warm white at the bottom, no visible horizon. One warm sun with a soft shadow, a lot of sky light. Never a dark theme.
- Matte materials, rounded edges, small chamfers. Things should look like good wooden or plastic models that you want to pick up.
- Few colours, and each colour has one meaning in the whole lesson. The traveller has its own colour. Red means wrong, green means right, yellow is what you can grab or what matters now.
- Never show a meaning by colour alone. Add a word, a sign or a shape. Check that people with colour blindness can tell the colours apart.
- Text inside the scene is short, large and faces the visitor. Long text belongs in the panel.
- Motion explains something or it isn't there. Things move from their old place to their new place, so the eye can follow. The camera flies softly and breathes a little when it stands still.

If the person names another look, keep the layout and change the colours, the materials and the light.

## 8. What the visitor can do

Every step works in three ways: the film does it, a control does it, and a hand in the scene does it.

- Buttons for a choice, sliders for an amount, a text field only if the lesson can really answer.
- At least one thing in every second scene can be dragged or tapped directly. Make it yellow, or let it react when the pointer comes near.
- A drag in the scene and its slider change the **same value**.
- When the visitor uses a control, the film stops changing it in that step.
- Dragging empty space turns the scene. A button "Back to the guided view" appears, and Next brings the guided camera back.
- Keys: left and right arrow, space for Play and Pause.
- **Calculate live** whatever a browser can calculate: physics, money, chemistry, geometry, statistics. If something can't run in a page, use real recorded results and say so.

## 9. How it goes wrong

Plan a break in about every third or fourth step. Each one has four parts:

1. **The normal case,** so the visitor knows what is right.
2. **The switch:** the check is off, the material is bad, the limit is wrong, somebody mixed up two labels.
3. **The damage, and it is quiet.** Show that nothing beeps and the result still looks fine. Then show the wrong number.
4. **The fix,** and what it costs.

Prefer true cases with a source. If a case is invented to explain something, write "invented example" next to it. Don't blame real people.

## 10. Honesty

- Every number comes from the fact sheet, from the visitor's data or from a formula that runs in the page.
- Check each sentence again at the end: does the source really say this? Remove words like "always", "never", "most" and "because" if you can't prove them.
- Say it on the page when something is simplified, not to scale, estimated or invented.
- Data gets a date ("as of ..."), because the page doesn't update itself.
- On health, law, money and safety: explain how it works, and don't give personal advice.
- Leave out everything under MUST NOT APPEAR. Search the finished files for it before you put the page online.

## 11. The technology

| Part | Choice |
|---|---|
| 3D | three.js (WebGL) |
| Motion | GSAP |
| Soft contact shadows | n8ao, only on computers |
| Bundler | esbuild. The result is two files: `index.html` and `app.js`. |
| Fonts | Jost for titles and text, DM Mono for values, Source Serif 4 for documents. All of them are inside the page. |
| Framework | none. Plain JavaScript modules. |

**Use the tested engine at the end of this file.** It has the studio, the camera, the player, the controls, the layout for all devices, a small example scene and a test program. Don't retype it. Save the unpacker from the last part, run it, and all files are there. Then:

```sh
node unpack.mjs lesson-kit.md my-lesson
cd my-lesson
npm install
npm run build
node start.mjs
```

Replace the example scene and the two example steps with your own. Search for `LESSON TITLE` and for the capital letters in the description line of `src/index.html`, and fill them in.

You may change the engine if the subject needs it. Keep what the visitor knows: layout, player, guided camera, film and toy.

**A scene** is a class in `src/sets/`. It builds its objects once. Its numbers live in `this.p`, and `tick()` puts every object in its place from these numbers. So every step can be opened directly, played forward and played back. Scenes stand 60 units apart.

**A step** is one object in `src/steps.js`:

| Field | Meaning |
|---|---|
| `id`, `ch`, `title` | short name for the address, number of the chapter, title |
| `stage` | optional. The real name of the station or machine, shown as a small tag in the panel |
| `set` | the scene |
| `cam` | `at`: the point to look at. `see`: width and height that must be visible. `az`, `el`: angles in radians. The distance is calculated, so the same step fits every screen. |
| `p` | target numbers of the scene. Either a value or `[value, delay, seconds, ease]`. A number you leave out goes back to its start value. |
| `text` | the story on the left |
| `ui(c)` | the controls: `c.slider`, `c.choice`, `c.button`, `c.input` |
| `see()` | the panel on the right. It is called again after every change. |
| `enter`, `leave`, `reset` | set the step to a clean state |
| `dur`, `auto` | seconds in the film, and what the film does: `[[second, function], ...]` |
| `phone` | optional other camera for tall screens |
| `air`, `fly`, `veil` | optional: 1 = a scene without a floor, seconds of the camera flight, a light ground behind the text |

**In a scene:** `tick(t, dt)`, `over(ray)` returns true if the pointer is on something, `click(ray)`, and `stage.drags.push({ mesh, on, move, start, end })` for things to drag. Call `ctx.sync()` after a change. It refreshes the controls and the panel.

**If you can't run programs:** write one HTML file, load exact versions of the libraries from a public code host that your page host allows, and keep all the other rules. Tell the visitor what you couldn't test. This way is not tested with this engine.

## 12. Every device

One lesson has to work everywhere. You never build a second version for another device. If the person named devices or a screen size, make the lesson look best there and test that one first. If they didn't, take all of them.

| Device | Take care of |
|---|---|
| Windows, Linux | mouse and keyboard, often 1920 × 1080 or 1366 × 768, sometimes a touch screen too. Windows writes folder names with `\`, so build paths with `path.join`, never by hand |
| Mac | trackpad: scrolling is fine and fast. Very sharp screens, so textures need enough pixels |
| iPad, iPhone | Safari. Tap and pinch, no hover. A local file doesn't open well, so give a web address |
| Android tablet, Android phone | Chrome. Many sizes, some slow models. Few objects and small textures help |
| Phone held sideways | very little height: the scene on the left, the texts on the right |
| TV, projector, classroom | read from far away: bigger text, and Play has to carry the whole story without a mouse |

The engine does this already. Keep it when you change something:

- Layouts for wide, tall and small screens. The camera distance follows from the free area between the texts.
- Touch: one finger turns, two fingers zoom, a tap selects. Targets are at least 38 px high, slider knobs 32 px. A finger that lands next to a thing you can drag still grabs it.
- The words change: "Click" becomes "Tap", "Point at" becomes "Touch".
- Text fields have at least 16 px text, or the iPad zooms in.
- On touch devices the fine shadows are off. If the picture gets slow, the sharpness goes down first.
- "Reduce motion" on the device turns off the flights and the breathing.
- Use one `InstancedMesh` for many equal things. Hundreds of single objects in one scene make a tablet slow.

## 13. Hand it over

**For tablets, phones and everywhere: a private web page.** Put `index.html` and `app.js` online together, for example as a private artifact on claude.ai. The page may load nothing from other addresses, so everything is inside these two files. Keep it private, and tell the visitor who can open it. If you have no private place, ask before you use a public one. Don't rely on a local file on a tablet or phone: it needs a web address.

**For the computer: a folder as a zip.** With the source files and a README. On Windows, Mac and Linux a double click on `index.html` opens the lesson in the browser. It needs no installation and no internet. If your lesson loads something with `fetch` or uses a worker, a double click isn't enough: then the person starts it with `node start.mjs`, and needs Node.js. Leave out `node_modules`.

**The README** says how to start it, what is real, what is simplified or invented, the date of the data and the sources.

**The work itself stays separate.** Build in an own folder. Don't change the visitor's other projects, data or accounts.

## 14. Test it like a visitor

Do all of this before you say that it is ready:

1. `node tools/check.mjs --pics` goes through every step on eight screens (computer, iPad, Android tablet, phones, a phone held sideways), uses every control, plays the film's own actions, and finds errors, cut text, small targets, hidden labels and anything that loads from outside. It needs Playwright. For a long lesson, run parts side by side with `--steps 1-10`. If the person named a screen size, add `--size 1920x1080`, or `--size 1180x820t` for a touch screen. If you have more browsers, repeat it with `--browser firefox` and `--browser webkit` (the engine of Safari).
2. **Look at the picture of every step yourself.** A program can't see that a scene is confusing. Ask: what do I notice first? Is it the idea of this step?
3. Try the drags and taps in the scenes with real motion, with a mouse and with touch.
4. Let the film run from the first to the last step.
5. Read every sentence next to the fact sheet.
6. Unpack the zip in a new folder and start it from there.

Say honestly what you couldn't test, for example a real iPad, a real Android phone or a Windows PC.

## 15. Mistakes that already happened

- **An empty scene:** a number was set in `enter()`, and then the step's `p` moved it back to its start. Put moving numbers in `p`.
- **Labels behind the text or the panel:** make `see` wider or move `at`. Check it in the pictures.
- **A tap misses after things have moved:** set `boundingSphere = null` on an `InstancedMesh` before you test the ray.
- **A thing jumps away from the pointer when you touch it:** let it grow in place.
- **Choice buttons in the wrong order:** JavaScript sorts number keys in objects. Use a list.
- **Two colours look the same to colour-blind people:** blue and violet are a common pair.
- **Missing letters:** labels are painted before the font is ready, or the font file has no letters for this language.
- **A sentence says more than the source:** this happens in nearly every lesson. Read them all again.
- **Too much text in the panel:** it must fit on a laptop with 1280 x 720 without scrolling.
- **A scene that needs the scene before it:** open every step directly and see if it is complete.

## 16. Order of work

1. Fact sheet.
2. Story and list of steps.
3. Unpack the engine and start it once with the example.
4. Build the **hardest scene first**. If it works, the rest is easy.
5. Build the other scenes and steps, chapter by chapter. Look at pictures after each chapter.
6. Add the breaks, the film actions and the small surprises.
7. Tests, corrections, sentence check.
8. Private page, zip and a short message.

**The last message** is short: how to open it on their devices, the story in one sentence, a few things to try first, what is real and what is simplified, and what you couldn't test.

---

# The engine

This part is only for the AI. The code is tested as it stands here, together with the small example lesson in it.

**Unpacker.** Save it as `unpack.mjs` next to this file. Run `node unpack.mjs lesson-kit.md my-lesson`.

```js
import fs from 'node:fs';
import path from 'node:path';
const [file, out] = process.argv.slice(2), text = fs.readFileSync(file, 'utf8').replace(/\r\n/g, '\n');
for (const [, name, body] of text.matchAll(/^#### File: `([\w./-]+)`\n\n~~~~\w*\n([\s\S]*?)\n~~~~$/gm)) {
  const to = path.join(out, name);
  fs.mkdirSync(path.dirname(to), { recursive: true });
  fs.writeFileSync(to, body + '\n');
  console.log(to);
}
```

#### File: `package.json`

~~~~json
{
  "name": "lesson",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "build": "node build.mjs", "start": "node start.mjs", "check": "node tools/check.mjs" },
  "devDependencies": {
    "@fontsource/dm-mono": "5.3.1",
    "@fontsource/jost": "5.3.1",
    "@fontsource/source-serif-4": "5.3.2",
    "esbuild": "0.28.2",
    "gsap": "3.15.1",
    "n8ao": "2.1.2",
    "postprocessing": "6.39.6",
    "three": "0.187.0"
  }
}
~~~~

#### File: `build.mjs`

~~~~js
// Bundles src/ into index.html + app.js. Only needed after you change something in src/.
import * as esbuild from 'esbuild';
import fs from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
const here = path.dirname(fileURLToPath(import.meta.url)) + path.sep, // works on Windows and in folders with spaces
  f = (p) => 'data:font/woff2;base64,' + fs.readFileSync(here + 'node_modules/' + p).toString('base64');
await esbuild.build({
  entryPoints: [here + 'src/main.js'],
  bundle: true,
  minify: true,
  format: 'iife',
  target: 'es2022',
  outfile: here + 'app.js',
  logLevel: 'warning',
  legalComments: 'none',
});
const EXT = 'U+0100-02BA,U+02BD-02C5,U+02C7-02CC,U+02CE-02D7,U+02DD-02FF,U+1E00-1E9F,U+1EF2-1EFF,U+20A0-20C0';
const face = (n, w, p, s = 'normal', r = '') =>
  `@font-face{font-family:${n};font-weight:${w};font-style:${s};src:url(${f(p)}) format("woff2")${r && `;unicode-range:${r}`}}`;
const both = (n, slug, list) =>
  list.flatMap((w) => [
    face(
      n,
      w,
      `@fontsource/${slug}/files/${slug}-latin-${w}-normal.woff2`,
      'normal',
      'U+0000-00FF,U+0131,U+0152-0153,U+02BB-02BC,U+02C6,U+02DA,U+02DC,U+2000-206F,U+20AC,U+2122,U+2191,U+2193,U+2212,U+2215,U+FEFF,U+FFFD',
    ),
    face(n, w, `@fontsource/${slug}/files/${slug}-latin-ext-${w}-normal.woff2`, 'normal', EXT),
  ]);
const css =
  [...both('Jost', 'jost', [400, 500, 600, 700]), ...both('"DM Mono"', 'dm-mono', [400, 500]), ...both('"Source Serif 4"', 'source-serif-4', [400, 500])].join('\n') +
  fs.readFileSync(here + 'src/style.css', 'utf8');
fs.writeFileSync(
  here + 'index.html',
  fs.readFileSync(here + 'src/index.html', 'utf8').replace('/*CSS*/', () => css),
);
console.log('built', (fs.statSync(here + 'app.js').size / 1e6).toFixed(2), 'MB of code');
~~~~

#### File: `start.mjs`

~~~~js
// Starts the lesson: a tiny web server for this folder only, then your browser. Nothing to install.
//   node start.mjs            opens the browser
//   node start.mjs --no-open  only prints the address
import http from 'node:http';
import fs from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';
import { spawn } from 'node:child_process';

const here = path.dirname(fileURLToPath(import.meta.url));
const FILES = { '/index.html': 'text/html; charset=utf-8', '/app.js': 'text/javascript; charset=utf-8' }; // only these two are served

const server = http.createServer((req, res) => {
  const asked = new URL(req.url, 'http://localhost').pathname,
    name = asked === '/' ? '/index.html' : asked;
  if (!FILES[name]) {
    res.writeHead(404).end('Not here');
    return;
  }
  const file = path.join(here, name);
  fs.stat(file, (err, info) => {
    if (err) {
      res.writeHead(404).end('Missing file: ' + name);
      return;
    }
    res.writeHead(200, { 'content-type': FILES[name], 'content-length': info.size, 'cache-control': 'no-cache' });
    if (req.method === 'HEAD') res.end();
    else fs.createReadStream(file).pipe(res);
  });
});

let port = 4331;
server.on('error', (err) => {
  if (err.code === 'EADDRINUSE' && port < 4351) {
    port += 1;
    server.listen(port, '127.0.0.1');
  } else {
    console.error(err.message);
    process.exit(1);
  }
});
server.on('listening', () => {
  const url = `http://127.0.0.1:${port}`;
  console.log(`\n  LESSON TITLE\n  ${url}\n\n  Press Ctrl + C to stop.\n`);
  if (process.argv.includes('--no-open')) return;
  const open = { darwin: ['open', url], win32: ['cmd', '/c', 'start', '', url] }[process.platform] || ['xdg-open', url];
  spawn(open[0], open.slice(1), { stdio: 'ignore', detached: true })
    .on('error', () => console.log('  Please open the address above in your browser.'))
    .unref();
});
server.listen(port, '127.0.0.1');
~~~~

#### File: `src/index.html`

~~~~html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <title>LESSON TITLE</title>
    <meta name="claude:search" content="TWO TO FOUR PLAIN SENTENCES: what the page is, what a person does in it, how it looks." />
    <link
      rel="icon"
      href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='7' fill='%23FFC21A'/%3E%3Cpath d='M12 9l11 7-11 7z' fill='%2316273B'/%3E%3C/svg%3E"
    />
    <style>
      /*CSS*/
    </style>
  </head>
  <body>
    <canvas id="c" aria-label="3D scene. Drag to turn, scroll to zoom."></canvas>
    <div id="veil"></div>
    <main id="story">
      <p id="chapter"></p>
      <h1 id="title" tabindex="-1"></h1>
      <div id="text"></div>
      <div id="controls"></div>
    </main>
    <aside id="see" aria-label="What happens inside"></aside>
    <button id="recenter" type="button" hidden>Back to the guided view</button>
    <footer id="bar">
      <nav id="track" aria-label="Steps"></nav>
      <div id="keys">
        <button type="button" id="reset">Reset</button><button type="button" id="prev">Back</button><button type="button" id="play" class="pri">Play</button
        ><button type="button" id="next">Next</button> <span id="clock"></span><span class="tip">Drag to turn. Scroll to zoom.</span>
        <button type="button" id="voice" aria-pressed="false">Read aloud</button>
      </div>
    </footer>
    <div id="boot"><p>One moment…</p></div>
    <script src="app.js"></script>
  </body>
</html>
~~~~

#### File: `src/style.css`

~~~~css
:root {
  color-scheme: light;
  --ink: #16273b;
  --soft: #51637a;
  --air: #f6f5f0;
  --line: #d5dce0;
  --ask: #d93a25;
  --blue: #1a66c4;
  --green: #17803f;
  --gold: #ffc21a;
  --left: 390px;
  --right: 336px;
  --bar: 104px;
  font-size: 16px;
}
* {
  box-sizing: border-box;
  margin: 0;
}
[hidden] {
  display: none !important;
}
html,
body {
  height: 100%;
  overflow: hidden;
  background: var(--air);
  color: var(--ink);
  font:
    400 1.06rem/1.48 Jost,
    sans-serif;
  -webkit-font-smoothing: antialiased;
}
button,
input {
  font: inherit;
  color: inherit;
}
button {
  cursor: pointer;
  touch-action: manipulation;
}
:focus-visible {
  outline: 3px solid var(--blue);
  outline-offset: 2px;
  border-radius: 6px;
}
h1:focus {
  outline: 0;
}
#c {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  touch-action: none;
  cursor: grab;
}
#c:active {
  cursor: grabbing;
}
#story {
  position: fixed;
  left: 0;
  top: 0;
  bottom: var(--bar);
  width: calc(var(--left) + 70px);
  padding: 34px 76px 20px 36px;
  overflow-y: auto;
  scrollbar-width: thin;
  pointer-events: none;
}
/* a soft blur between the scene and the story */
#veil {
  position: fixed;
  inset: 0 auto var(--bar) 0;
  width: calc(var(--left) + 34px);
  pointer-events: none;
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  -webkit-mask-image: linear-gradient(90deg, #000 88%, transparent);
  mask-image: linear-gradient(90deg, #000 88%, transparent);
}
#veil.on {
  background: rgba(247, 248, 246, 0.8);
}
#story > * {
  pointer-events: auto;
}
#chapter {
  font-weight: 600;
  color: var(--soft);
  font-size: 1rem;
  margin-bottom: 6px;
}
h1 {
  font-weight: 600;
  font-size: 2.5rem;
  line-height: 1.08;
  letter-spacing: -0.012em;
  text-wrap: balance;
  margin-bottom: 16px;
}
#text p {
  margin-bottom: 0.7em;
  max-width: 36ch;
}
#text b {
  font-weight: 600;
}
#text .q {
  font-weight: 600;
  color: var(--ask);
}
.mono,
code {
  font-family: 'DM Mono', monospace;
  font-size: 0.88em;
}
#controls {
  display: grid;
  gap: 15px;
  margin-top: 20px;
}
#controls:empty {
  display: none;
}
.ctl {
  display: block;
}
.lab {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  font-weight: 500;
  font-size: 1rem;
  margin-bottom: 6px;
}
.lab output {
  font-family: 'DM Mono', monospace;
  font-size: 0.92rem;
  font-variant-numeric: tabular-nums;
}
.choice {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.choice button,
.do,
#keys button,
#recenter {
  border: 1.5px solid var(--ink);
  background: #fff;
  border-radius: 9px;
  padding: 7px 13px;
  font-weight: 500;
  font-size: 1rem;
  line-height: 1.25;
  min-height: 38px;
  text-align: left;
}
.choice button {
  border-color: #b9c5cd;
}
.choice button:hover,
.do:hover,
#keys button:hover:not(:disabled),
#recenter:hover {
  background: #e9f2fa;
  border-color: var(--ink);
}
.choice button[aria-pressed='true'] {
  background: var(--ink);
  color: #fff;
  border-color: var(--ink);
}
.do {
  justify-self: start;
}
input[type='text'] {
  width: 100%;
  height: 44px;
  border: 1.5px solid #9aaab6;
  border-radius: 9px;
  background: #fff;
  padding: 0 13px;
}
input[type='text']:focus {
  border-color: var(--ask);
  outline: 3px solid rgba(217, 58, 37, 0.18);
}
input[type='range'] {
  -webkit-appearance: none;
  appearance: none;
  width: 100%;
  height: 26px;
  background: none;
  cursor: grab;
  display: block;
}
input[type='range']::-webkit-slider-runnable-track {
  height: 8px;
  border-radius: 4px;
  background: linear-gradient(90deg, var(--ink) var(--f, 50%), #cdd7dd var(--f, 50%));
}
input[type='range']::-moz-range-track {
  height: 8px;
  border-radius: 4px;
  background: linear-gradient(90deg, var(--ink) var(--f, 50%), #cdd7dd var(--f, 50%));
}
input[type='range']::-webkit-slider-thumb {
  -webkit-appearance: none;
  width: 24px;
  height: 24px;
  border-radius: 50%;
  background: var(--gold);
  border: 2px solid var(--ink);
  margin-top: -8px;
}
input[type='range']::-moz-range-thumb {
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: var(--gold);
  border: 2px solid var(--ink);
}
#see {
  position: fixed;
  right: 22px;
  top: 26px;
  width: var(--right);
  max-height: calc(100% - var(--bar) - 52px);
  overflow-y: auto;
  scrollbar-width: thin;
  background: #fff;
  border-radius: 14px;
  padding: 18px 20px;
  box-shadow:
    0 1px 2px rgba(22, 39, 59, 0.08),
    0 14px 34px -14px rgba(22, 39, 59, 0.28);
  font-size: 1rem;
  line-height: 1.42;
}
#see:empty {
  display: none;
}
#see h2 {
  font-weight: 600;
  font-size: 1.08rem;
  margin-bottom: 9px;
}
#see h2:not(:first-child) {
  margin-top: 16px;
}
#see p {
  color: var(--soft);
}
#see p b {
  color: var(--ink);
  font-weight: 600;
}
#see p + p {
  margin-top: 7px;
}
.code {
  font-family: 'DM Mono', monospace;
  font-size: 0.82rem;
  line-height: 1.62;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  background: #f4f6f7;
  border-radius: 8px;
  padding: 10px 12px;
  margin: 8px 0;
}
.code mark {
  background: #ffe28a;
  color: inherit;
  border-radius: 3px;
  padding: 0 2px;
}
.code .dim {
  color: #6d7c8a;
}
.code .bad,
.bad {
  color: var(--ask);
}
.code .ok,
.ok {
  color: var(--green);
}
.code .num {
  color: var(--blue);
}
.rows {
  width: 100%;
  border-collapse: collapse;
  font-variant-numeric: tabular-nums;
}
.rows td,
.rows th {
  padding: 5px 0;
  border-top: 1px solid #e4e9ec;
  text-align: left;
  font-weight: 400;
  vertical-align: top;
}
.rows tr:first-child > * {
  border-top: 0;
}
.rows td:last-child,
.rows th:last-child {
  text-align: right;
  padding-left: 10px;
}
.rows td:only-child {
  text-align: left;
}
.rows .n {
  font-family: 'DM Mono', monospace;
  font-size: 0.9rem;
  white-space: nowrap;
}
.rows tr.on {
  font-weight: 600;
}
.rows tr.on td {
  font-weight: 600;
}
.bar {
  display: block;
  height: 9px;
  border-radius: 5px;
  background: #e6ecef;
  overflow: hidden;
  margin-top: 4px;
}
.bar i {
  display: block;
  height: 100%;
  border-radius: 5px;
  background: var(--ink);
}
.bar i.ask {
  background: var(--ask);
}
.rows th {
  font-weight: 500;
  color: var(--soft);
}
.rows small {
  color: var(--soft);
  font-size: 0.86rem;
}
.big {
  font-weight: 600;
  font-size: 2.1rem;
  line-height: 1.1;
  font-variant-numeric: tabular-nums;
}
.key {
  display: flex;
  gap: 9px;
  align-items: center;
  margin: 4px 0;
}
.key i {
  flex: none;
  width: 13px;
  height: 13px;
  border-radius: 4px;
}
#recenter {
  position: fixed;
  left: 50%;
  top: 22px;
  transform: translateX(-50%);
  box-shadow: 0 8px 20px -10px rgba(22, 39, 59, 0.4);
}
#bar {
  position: fixed;
  left: 0;
  right: 0;
  bottom: 0;
  height: var(--bar);
  background: rgba(255, 255, 255, 0.97);
  border-top: 1px solid var(--line);
  padding: 9px 36px 0;
}
#track {
  display: flex;
  gap: 14px;
}
.chap {
  flex: 1;
  min-width: 44px;
}
.chap b {
  display: block;
  font-weight: 500;
  font-size: 0.9rem;
  color: var(--soft);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
  margin-top: 1px;
}
.chap.on b {
  color: var(--ink);
  font-weight: 600;
}
.segs {
  display: flex;
  gap: 4px;
}
.segs button {
  flex: 1;
  height: 20px;
  padding: 6px 0;
  border: 0;
  background: none;
}
.segs i {
  display: block;
  height: 8px;
  border-radius: 4px;
  background: #d8e0e4;
  overflow: hidden;
}
.segs button:hover i {
  background: #b6c4cc;
}
.segs u {
  display: block;
  height: 100%;
  width: 0;
  background: var(--ink);
  border-radius: 4px;
}
.segs button.on u {
  background: var(--ask);
}
#keys {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-top: 6px;
}
#keys button {
  padding: 5px 15px;
  min-height: 36px;
}
#keys button:disabled {
  opacity: 0.4;
  cursor: default;
}
#keys .pri {
  background: var(--ink);
  color: #fff;
  min-width: 92px;
  text-align: center;
}
#keys .pri:hover:not(:disabled) {
  background: #2b4460;
}
#clock {
  color: var(--soft);
  margin-left: 10px;
  font-variant-numeric: tabular-nums;
}
.tip {
  color: var(--soft);
  margin-left: auto;
  margin-right: 14px;
}
#keys button[aria-pressed='true'] {
  background: var(--ink);
  color: #fff;
}
#boot {
  position: fixed;
  inset: 0;
  display: grid;
  place-items: center;
  background: var(--air);
  font-weight: 500;
  transition: opacity 0.6s;
}
#boot.gone {
  opacity: 0;
  pointer-events: none;
}
.in > * {
  animation: in 0.5s cubic-bezier(0.2, 0.7, 0.2, 1) both;
}
.in > *:nth-child(2) {
  animation-delay: 0.05s;
}
.in > *:nth-child(3) {
  animation-delay: 0.1s;
}
@keyframes in {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
}
@media (max-height: 800px) {
  :root {
    font-size: 14.6px;
    --left: 350px;
    --right: 306px;
    --bar: 96px;
  }
  #story {
    padding-top: 22px;
  }
  h1 {
    margin-bottom: 11px;
  }
  #see {
    top: 18px;
  }
}
@media (min-width: 1700px) and (min-height: 950px) {
  :root {
    font-size: 18px;
    --left: 450px;
    --right: 380px;
    --bar: 114px;
  }
}
@media (max-width: 1180px) {
  :root {
    --left: 320px;
    --right: 286px;
    font-size: 14.6px;
  }
  #story {
    padding-left: 24px;
  }
  .tip {
    display: none;
  }
  #voice {
    margin-left: auto;
  }
}
@media (max-width: 820px), (max-width: 1100px) and (orientation: portrait) {
  :root {
    --bar: 92px;
    font-size: 15.5px;
  }
  #veil {
    display: none;
  }
  #story {
    top: 44%;
    width: 100%;
    padding: 14px 18px 20px;
    background: rgba(246, 245, 240, 0.985);
    border-top: 1px solid var(--line);
  }
  #text p {
    max-width: none;
  }
  h1 {
    font-size: 1.7rem;
    margin-bottom: 9px;
  }
  #see {
    position: static;
    width: auto;
    max-height: none;
    box-shadow: none;
    margin-top: 18px;
  }
  #recenter {
    top: 10px;
  }
  #bar {
    padding: 7px 14px 0;
  }
  .chap b {
    font-size: 0.76rem;
  }
  #track {
    gap: 7px;
  }
  .segs {
    gap: 2px;
  }
  #clock,
  #voice {
    display: none;
  }
  #keys button {
    flex: 1;
    padding: 5px 4px;
    text-align: center;
  }
}
/* a tablet held upright: the scene on top, the story and the panel side by side below it */
@media (min-width: 600px) and (max-width: 1100px) and (orientation: portrait) {
  :root {
    --bar: 104px;
    font-size: 16px;
  }
  #story {
    top: 50%;
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(0, 0.82fr);
    grid-template-rows: auto auto auto auto 1fr;
    column-gap: 26px;
    padding: 20px 26px;
  }
  #story > * {
    grid-column: 1;
  }
  #story > #see {
    grid-column: 2;
    grid-row: 1 / span 5;
    align-self: start;
    margin-top: 0;
  }
  h1 {
    font-size: 2rem;
  }
  .chap b {
    font-size: 0.86rem;
  }
  #clock,
  #voice {
    display: inline;
  }
  #keys button {
    flex: none;
    padding: 5px 18px;
  }
  #voice {
    margin-left: auto;
  }
  #bar {
    padding: 9px 26px 0;
  }
}
@media (min-width: 900px) and (max-width: 1100px) and (orientation: portrait) {
  :root {
    font-size: 18px;
    --bar: 114px;
  }
}
/* fingers need bigger targets; text fields under 16px make a tablet zoom in */
@media (hover: none) and (pointer: coarse) {
  :root {
    --bar: 110px !important;
  }
  .choice button,
  .do,
  #keys button {
    min-height: 42px;
  }
  #keys button {
    min-height: 40px;
  }
  input[type='text'] {
    font-size: max(16px, 1rem);
  }
  input[type='range'] {
    height: 40px;
  }
  input[type='range']::-webkit-slider-thumb {
    width: 32px;
    height: 32px;
    margin-top: -12px;
  }
  .segs button {
    height: 24px;
    padding: 8px 0;
  }
  #keys {
    margin-top: 3px;
  }
  html,
  body {
    overscroll-behavior: none;
  }
  #c {
    -webkit-touch-callout: none;
    -webkit-user-select: none;
    user-select: none;
  }
}
/* a phone held sideways: the scene on the left, the story and the panel on the right */
@media (orientation: landscape) and (max-height: 500px) {
  :root {
    --bar: 64px !important;
    font-size: 14px;
  }
  #veil,
  .chap b,
  .tip,
  #voice {
    display: none;
  }
  #story {
    top: 0;
    left: 50%;
    width: 50%;
    padding: 12px 20px 18px;
    background: rgba(246, 245, 240, 0.985);
    border-top: 0;
    border-left: 1px solid var(--line);
  }
  #text p {
    max-width: none;
  }
  h1 {
    font-size: 1.6rem;
    margin-bottom: 8px;
  }
  #see {
    position: static;
    width: auto;
    max-height: none;
    box-shadow: none;
    margin-top: 16px;
  }
  #bar {
    padding: 0 20px;
  }
  #keys {
    margin-top: 0;
  }
  #keys button {
    flex: none;
    min-height: 38px;
    padding: 4px 16px;
  }
  #clock {
    display: inline;
  }
}
@media (prefers-reduced-motion: reduce) {
  .in > * {
    animation: none;
  }
}

#see .stage {
  display: inline-block;
  font:
    500 0.84rem 'DM Mono',
    monospace;
  color: var(--ink);
  background: #edf2f5;
  border-radius: 6px;
  padding: 3px 9px;
  margin-bottom: 11px;
}
#see .story {
  margin-top: 15px;
  border-radius: 10px;
  background: #fff6dc;
  padding: 11px 14px 12px;
}
#see .story h2 {
  margin: 0 0 3px;
  font-size: 1rem;
}
#see .story p {
  color: #3b4a5c;
}
#see .story.fix {
  background: #e6f4ea;
}
.key b {
  margin-left: auto;
  font-weight: 500;
  font-variant-numeric: tabular-nums;
}
.key span {
  color: var(--ink);
}
.en {
  color: var(--soft);
  font-size: 0.96rem;
}
~~~~

#### File: `src/steps.js`

~~~~js
// THE LESSON. Everything a visitor reads or does is in this one file. These two steps are only an example: replace them.
import { gsap, BLUE, GREEN, ASK } from './kit.js';
import { big, code, key, note } from './ui.js';
import { ExampleSet } from './sets/example.js';

export const TITLE = 'LESSON TITLE',
  CHAPTERS = ['Start', 'The check'];
export function makeSteps(ctx) {
  const room = new ExampleSet(ctx, 0); // the next scene goes to x = 60, then 120 and so on, so scenes never see each other
  ctx.sets = [room];
  /** Moves a slider value by itself in the film, and keeps the words in step. */
  const drive = (o, k, to, dur) => {
    gsap.killTweensOf(o, k);
    if (ctx.stage.calm) {
      o[k] = to;
      ctx.sync();
    } else gsap.to(o, { [k]: to, duration: dur, ease: 'power1.inOut', onUpdate: () => ctx.sync() });
  };
  const fresh = () => {
    room.limit = 0.95;
    room.check = true;
    room.pick = -1;
  };
  return [
    {
      id: 'start',
      ch: 0,
      title: 'How does a line keep bad parts out?',
      set: room,
      dur: 16,
      reset: fresh,
      cam: { at: [-0.4, 1.3, 0], see: [12.6, 6.4], az: 0.35, el: 0.42 },
      p: { show: 1, run: [0.3, 0.4, 6, 'none'] },
      enter: fresh,
      text: '<p>Twenty-four blocks ride on this belt. They all look the same to you.</p><p>But some of them are <b>too big</b>. Nobody has time to look at every block. So who finds them?</p>',
      see: () => `<h2>What the colours mean</h2>${key(BLUE, 'Not measured yet')}${key(GREEN, 'Fits')}${key(ASK, 'Too big')}`,
    },
    {
      id: 'check',
      ch: 1,
      stage: 'Station 1: gauge',
      title: 'One number decides',
      set: room,
      dur: 26,
      cam: { at: [-0.3, 1.2, 0.4], see: [12.4, 6.8], az: 0.2, el: 0.62 },
      p: { show: 1, run: [1, 0.2, 7, 'none'] },
      enter: fresh,
      text: '<p>The gate knows only one rule: is the block bigger than the limit? It doesn’t get tired and it doesn’t guess.</p><p>Drag the yellow plate, or use the slider. Then switch the check off and look at the clean pile.</p>',
      ui: (c) => {
        c.slider('Limit', {
          min: 0.6,
          max: 1.1,
          get: () => room.limit,
          set: (v) => {
            room.limit = v;
          },
          fmt: (v) => v.toFixed(2),
        });
        c.choice(
          'The check',
          [
            [true, 'On'],
            [false, 'Off'],
          ],
          () => room.check,
          (v) => {
            room.check = v;
          },
        );
      },
      auto: [
        [
          9,
          () => {
            room.check = false;
          },
        ],
        [
          15,
          () => {
            room.check = true;
          },
        ],
        [18, () => drive(room, 'limit', 0.75, 3)],
        [23, () => drive(room, 'limit', 0.95, 2)],
      ],
      see: () => {
        const n = room.count(),
          o = room.items[room.pick];
        return `<h2>What the gate sees</h2>${code(`size  = ${o ? o.size.toFixed(2) : '?'}\nlimit = ${room.limit.toFixed(2)}\n<b>size ≤ limit</b> → ${o ? (room.bad(o) ? '<span class="bad">too big</span>' : '<span class="ok">fits</span>') : 'fits'}`)}<p>${o ? `This is block ${o.i + 1}.` : 'Click a block to measure it.'}</p><h2>Bad blocks in the clean pile</h2>${big(n.through)}${room.check ? note(`${n.bad} blocks are refused. A lower limit refuses more, and some of them were good enough.`) : note('Nothing stops. Nothing beeps. The pile only looks fine.', 'What goes wrong')}`;
      },
    },
  ];
}
~~~~

#### File: `src/sets/set.js`

~~~~js
import { THREE, gsap } from '../kit.js';
/** One place in the studio. A step only says where every number should be; the set moves there. So any step can be opened directly. */
export class Set3 {
  constructor(ctx, x, zero) {
    this.ctx = ctx;
    this.stage = ctx.stage;
    this.g = new THREE.Group();
    this.g.position.x = x;
    this.g.visible = false;
    this.origin = this.g.position;
    this.zero = zero;
    this.p = { ...zero };
    ctx.stage.scene.add(this.g);
  }
  get on() {
    return this.ctx.set === this;
  }
  to(want = {}, dur = 1.4) {
    for (const k in this.zero) {
      let v = want[k] ?? this.zero[k],
        d = 0,
        l = dur,
        e = 'power2.inOut';
      if (Array.isArray(v)) [v, d, l = dur, e = e] = v;
      gsap.killTweensOf(this.p, k);
      if (this.stage.calm) {
        this.p[k] = v;
        continue;
      }
      gsap.to(this.p, { [k]: v, delay: d, duration: l, ease: e });
    }
  }
  enter() {}
  leave() {}
  tick() {}
}
~~~~

#### File: `src/sets/example.js`

~~~~js
// EXAMPLE SCENE. It shows the pattern: a real rule, a thing to drag, a thing to tap, and what happens without the check. Replace it.
import { Set3 } from './set.js';
import { THREE, V3, clamp, mix, ease, back, Label, box, matte, GOLD, GREEN, ASK, BLUE, PALE, INK } from '../kit.js';

const N = 24,
  SIZE = Array.from({ length: N }, (_, i) => 0.6 + 0.5 * Math.abs((Math.sin(i * 12.99 + 4) * 43758.5) % 1)); // invented numbers, the same on every start
export class ExampleSet extends Set3 {
  constructor(ctx, x) {
    super(ctx, x, { show: 0, run: 0 }); // the only numbers a step may set. 0 = nothing to see yet
    this.limit = 0.95;
    this.check = true;
    this.pick = -1;
    const add = (m, px, py, pz) => {
      m.position.set(px, py, pz);
      this.g.add(m);
      return m;
    };
    add(box(6.4, 0.3, 1.5, '#C9D6DE', 0.08), -2.6, 0.75, 0);
    add(box(5.9, 0.6, 1.1, PALE, 0.08), -2.6, 0.3, 0);
    for (const z of [-0.95, 0.95]) add(box(0.22, 2.7, 0.22, INK, 0.04), 0, 1.35, z);
    add(box(0.3, 0.26, 2.2, INK, 0.05), 0, 2.75, 0);
    this.lamp = add(new THREE.Mesh(new THREE.SphereGeometry(0.2, 32, 20), matte(GOLD, { roughness: 0.35 })), 0, 3.08, 0);
    this.good = add(box(3.7, 0.16, 2.95, '#fff', 0.05), 3.6, 0.08, -2.1);
    this.bin = add(box(3.6, 0.16, 1.7, '#F4DCD7', 0.05), 3.6, 0.08, 2.1);
    this.names = [
      ['Ready to go', 3.6, -0.25],
      ['Refused', 3.6, 3.2],
    ].map(([t, px, pz]) => {
      const l = new Label(t, { size: 0.3 });
      l.rotation.x = -Math.PI / 2;
      add(l, px, 0.02, pz + 0.05);
      return l;
    });
    this.say = new Label('', { size: 0.26, bg: '#fff', weight: 700, order: 8 });
    add(this.say, 0, 3.75, 0);
    this.items = SIZE.map((size, i) => {
      const m = box(size * 0.62, size * 0.62, size * 0.62, BLUE, 0.05);
      m.userData.i = i;
      this.g.add(m);
      return { m, size, p: V3(-6, 1, 0), i };
    });
    // The yellow slider in the scene does the same as the slider on the left. Both change `limit`, so they can never disagree.
    this.pin = add(box(0.62, 0.16, 0.62, GOLD, 0.06), 0, 2, 0);
    this.stage.drags.push({
      mesh: this.pin,
      on: () => this.on,
      move: (ray) => {
        const h = ray.ray.intersectPlane(new THREE.Plane(V3(0, 0, 1), 0), V3());
        if (h) {
          this.limit = clamp((h.y - 0.9) / 1.2, 0.6, 1.1);
          this.ctx.sync();
        }
      },
    });
  }
  bad(o) {
    return o.size > this.limit;
  }
  count() {
    const bad = this.items.filter((o) => this.bad(o)).length;
    return { bad, good: N - bad, through: this.check ? 0 : bad };
  }
  tick(t, dt) {
    const { show, run } = this.p,
      u0 = run * (N * 0.9 + 7.4),
      soft = this.stage.calm ? 1 : 1 - Math.exp(-dt * 9);
    let a = 0,
      b = 0,
      near = null;
    this.pin.position.y = 0.9 + this.limit * 1.2;
    this.g.scale.setScalar(mix(0.96, 1, ease(show)));
    for (const o of this.items) {
      const bad = this.bad(o),
        out = this.check && bad,
        k = out ? b++ : a++,
        u = u0 - o.i * 0.9,
        half = o.size * 0.31,
        belt = V3(-5.4 + Math.min(u, 5.4), 0.9 + half, 0);
      const slot = out
        ? V3(2.2 + (k % 5) * 0.7, 0.16 + half + Math.floor(k / 10) * 0.7, 1.75 + (Math.floor(k / 5) % 2) * 0.7)
        : V3(2.2 + (k % 5) * 0.7, 0.16 + half + Math.floor(k / 20) * 0.7, -2.55 + (Math.floor(k / 5) % 4) * 0.7);
      const f = clamp((u - 5.4) / 2),
        goal = belt.lerp(slot, ease(f));
      goal.y += Math.sin(f * Math.PI) * 1.3;
      o.p.lerp(goal, f > 0 && f < 1 ? 1 : soft);
      o.m.position.copy(o.p);
      o.m.scale.setScalar(Math.max(0.001, clamp(show * 2) * back(clamp(u + 0.6)) * (o.i === this.pick ? 1.18 : 1)));
      o.m.material.color.set(u < 5.2 ? BLUE : bad ? ASK : GREEN);
      if (Math.abs(u - 5.4) < 0.45) near = o;
    }
    this.lamp.material.color.set(!this.check ? '#B8C3CB' : near ? (this.bad(near) ? ASK : GREEN) : GOLD);
    this.say.set(!this.check ? 'Check is off' : near ? `${near.size.toFixed(2)} ${this.bad(near) ? 'too big' : 'fits'}` : `Limit ${this.limit.toFixed(2)}`);
    this.say.quaternion.copy(this.stage.cam.quaternion);
  }
  find(ray) {
    const h = ray.intersectObjects(this.items.map((o) => o.m))[0];
    return h ? h.object.userData.i : -1;
  }
  over(ray) {
    return !!ray && this.find(ray) >= 0;
  } // true = show the hand
  click(ray) {
    this.pick = this.find(ray);
    this.ctx.look();
  }
}
~~~~

#### File: `src/kit.js`

~~~~js
// Small building blocks: colours, boxes, text in 3D, arrows, tubes and lines.
import * as THREE from 'three';
import { RoundedBoxGeometry } from 'three/examples/jsm/geometries/RoundedBoxGeometry.js';
import { LineSegments2 } from 'three/examples/jsm/lines/LineSegments2.js';
import { LineSegmentsGeometry } from 'three/examples/jsm/lines/LineSegmentsGeometry.js';
import { LineMaterial } from 'three/examples/jsm/lines/LineMaterial.js';
import { gsap } from 'gsap';

export const V3 = (x = 0, y = 0, z = 0) => new THREE.Vector3(x, y, z);
export const INK = '#16273B',
  SOFT = '#5A6B7F',
  ASK = '#F2452F',
  GOLD = '#FFC21A',
  BLUE = '#1F7AE0',
  GREEN = '#1FA35B',
  PAPER = '#FFFFFF',
  PALE = '#DCE3E8';
export const clamp = (x, a = 0, b = 1) => Math.min(b, Math.max(a, x));
export const mix = (a, b, t) => a + (b - a) * t;
export const ease = (t) => {
  t = clamp(t);
  return t < 0.5 ? 4 * t * t * t : 1 - (-2 * t + 2) ** 3 / 2;
};
export const back = (t) => {
  t = clamp(t);
  return t === 0 ? 0 : t === 1 ? 1 : 1 + 2.2 * (t - 1) ** 3 + 1.2 * (t - 1) ** 2;
};
export const HEAD = 'Jost',
  MONO = '"DM Mono"',
  BODY = '"Source Serif 4"';
export const matte = (color, o = {}) => new THREE.MeshStandardMaterial({ color, roughness: 0.62, metalness: 0, ...o });
export const box = (w, h, d, color, r = 0.05, o = {}) => {
  const m = new THREE.Mesh(new RoundedBoxGeometry(w, h, d, 3, Math.min(r, w / 2.1, h / 2.1, d / 2.1)), matte(color, o));
  m.castShadow = m.receiveShadow = true;
  return m;
};
export const dispose = (o) => {
  o.traverse((m) => {
    m.geometry?.dispose?.();
    const a = [m.material].flat();
    a.forEach((x) => {
      x?.map?.dispose?.();
      x?.dispose?.();
    });
  });
  o.removeFromParent();
};

// ---------- text ----------
export function paint(w, h, draw, scale = 1) {
  const c = document.createElement('canvas');
  c.width = Math.round(w * scale);
  c.height = Math.round(h * scale);
  const x = c.getContext('2d');
  x.scale(scale, scale);
  draw(x, w, h);
  const t = new THREE.CanvasTexture(c);
  t.colorSpace = THREE.SRGBColorSpace;
  t.anisotropy = 8;
  t.generateMipmaps = true;
  t.minFilter = THREE.LinearMipmapLinearFilter;
  return t;
}
const ruler = document.createElement('canvas').getContext('2d');
export const widthOf = (text, font) => {
  ruler.font = font;
  return ruler.measureText(text).width;
};
export const wrap = (text, font, w) => {
  const out = [];
  let line = '';
  for (const word of text.split(' ')) {
    const t = line ? `${line} ${word}` : word;
    if (widthOf(t, font) > w && line) {
      out.push(line);
      line = word;
    } else line = t;
  }
  out.push(line);
  return out;
};

/** A line of text as a plane. `size` = height of the letters in world units. */
export class Label extends THREE.Mesh {
  constructor(text, o = {}) {
    super(new THREE.PlaneGeometry(1, 1), new THREE.MeshBasicMaterial({ transparent: true, depthWrite: false, toneMapped: false }));
    this.o = { size: 0.2, color: INK, weight: 600, font: HEAD, bg: null, pad: 0.35, align: 'center', face: false, max: 0, ...o };
    this.renderOrder = o.order ?? 5;
    this.isLabel = true;
    this.set(text);
  }
  set(text, o) {
    if (o) Object.assign(this.o, o);
    else if (text === this.text) return this;
    this.text = text;
    const { size, color, weight, font, bg, pad, align, max, line } = this.o,
      px = 56,
      f = `${weight} ${px}px ${font}`;
    const rows = max
      ? String(text)
          .split('\n')
          .flatMap((r) => wrap(r, f, (max / size) * px))
      : String(text).split('\n');
    const lh = px * (line || 1.25),
      p = bg ? px * pad : 6,
      w = Math.ceil(Math.max(...rows.map((r) => widthOf(r, f)), 8) + p * 2.4),
      h = Math.ceil(rows.length * lh + p * 1.3);
    this.material.map?.dispose();
    this.material.map = paint(w, h, (x) => {
      if (bg) {
        x.fillStyle = bg;
        x.beginPath();
        x.roundRect(1, 1, w - 2, h - 2, px * 0.28);
        x.fill();
      }
      x.font = f;
      x.fillStyle = color;
      x.textBaseline = 'middle';
      x.textAlign = align === 'center' ? 'center' : 'left';
      rows.forEach((r, i) => x.fillText(r, align === 'center' ? w / 2 : p * 1.2, h / 2 + (i - (rows.length - 1) / 2) * lh + px * 0.03));
    });
    this.material.needsUpdate = true;
    this.w = (w / px) * size;
    this.h = (h / px) * size;
    this.geometry.dispose();
    this.geometry = new THREE.PlaneGeometry(this.w, this.h);
    if (align === 'left') this.geometry.translate(this.w / 2, 0, 0);
    return this;
  }
  set opacity(v) {
    this.material.opacity = v;
    this.visible = v > 0.01;
  }
  get opacity() {
    return this.material.opacity;
  }
}

// ---------- arrows and lines ----------
export class Arrow extends THREE.Group {
  constructor(color, r = 0.035) {
    super();
    this.r = r;
    const m = matte(color, { roughness: 0.4 });
    this.shaft = new THREE.Mesh(new THREE.CylinderGeometry(1, 1, 1, 18).translate(0, 0.5, 0), m);
    this.head = new THREE.Mesh(new THREE.ConeGeometry(1, 1, 24).translate(0, 0.5, 0), m);
    [this.shaft, this.head].forEach((x) => {
      x.castShadow = true;
      this.add(x);
    });
    this.tip = V3(0, 1, 0);
    this.to(this.tip);
  }
  to(v) {
    this.tip.copy(v);
    const l = Math.max(v.length(), 0.001),
      h = Math.min(this.r * 7, l * 0.4);
    this.quaternion.setFromUnitVectors(UP, v.clone().divideScalar(l));
    this.shaft.scale.set(this.r, l - h * 0.9, this.r);
    this.head.position.y = l - h;
    this.head.scale.set(this.r * 2.6, h, this.r * 2.6);
    return this;
  }
  set color(c) {
    this.shaft.material.color.set(c);
  }
}
const UP = V3(0, 1, 0);
export const arc = (a, b, lift = 1, n = 40) =>
  new THREE.QuadraticBezierCurve3(
    a,
    a
      .clone()
      .lerp(b, 0.5)
      .add(V3(0, lift, 0)),
    b,
  ).getPoints(n);
export function tube(points, r, color, o = {}) {
  const m = new THREE.Mesh(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(points), Math.max(20, points.length * 2), r, 10), matte(color, { roughness: 0.45, ...o }));
  m.castShadow = true;
  return m;
}

/** Many straight lines, each with its own colour and strength. Width in pixels. */
export class Lines {
  constructor(max, width = 2, o = {}) {
    this.max = max;
    this.pos = new Float32Array(max * 6);
    this.col = new Float32Array(max * 6);
    this.n = 0;
    this.geo = new LineSegmentsGeometry();
    this.geo.setPositions(this.pos);
    this.geo.setColors(this.col);
    this.mat = new LineMaterial({ linewidth: width, vertexColors: true, transparent: true, worldUnits: false, depthWrite: false, toneMapped: false, ...o });
    this.mesh = new LineSegments2(this.geo, this.mat);
    this.mesh.frustumCulled = false;
    this.c = new THREE.Color();
  }
  begin() {
    this.n = 0;
  }
  add(a, b, color, fade = 0) {
    // fade 0 = full colour, 1 = background
    if (this.n >= this.max) return;
    const i = this.n++ * 6;
    this.pos.set([a.x, a.y, a.z, b.x, b.y, b.z], i);
    this.c.set(color);
    if (fade) this.c.lerp(FOG, fade);
    const { r, g, b: bl } = this.c;
    this.col.set([r, g, bl, r, g, bl], i);
  }
  end() {
    const s = this.geo.attributes.instanceStart.data,
      c = this.geo.attributes.instanceColorStart.data;
    s.array.set(this.pos);
    s.needsUpdate = true;
    c.array.set(this.col);
    c.needsUpdate = true;
    this.geo.instanceCount = this.n;
    this.mesh.visible = this.n > 0;
  }
}
export const FOG = new THREE.Color('#F6F5F0');
export { THREE, gsap };
~~~~

#### File: `src/ui.js`

~~~~js
// The words, the controls and the player bar.
export const $ = (s, r = document) => r.querySelector(s);
export const el = (tag, cls, html) => {
  const e = document.createElement(tag);
  if (cls) e.className = cls;
  if (html !== undefined) e.innerHTML = html;
  return e;
};
export const esc = (s) => String(s).replace(/[&<>"]/g, (c) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' })[c]);
export class Controls {
  constructor(root) {
    this.root = root;
    this.live = [];
  }
  clear() {
    this.root.textContent = '';
    this.live = [];
    this.touched = false;
  } // `touched`: once you use a control, the film no longer changes it for you
  sync() {
    this.live.forEach((f) => f());
  }
  choice(label, items, get, set) {
    const b = el('div', 'ctl');
    if (label) b.append(el('span', 'lab', label));
    const g = el('div', 'choice');
    g.setAttribute('role', 'group');
    if (label) g.setAttribute('aria-label', label);
    const bs = items.map(([v, t]) => {
      const x = el('button', '', t);
      x.type = 'button';
      x.dataset.v = v;
      x.onclick = () => {
        this.touched = true;
        set(v);
        this.sync();
      };
      g.append(x);
      return [v, x];
    });
    b.append(g);
    this.root.append(b);
    const f = () => bs.forEach(([v, x]) => x.setAttribute('aria-pressed', String(v === get())));
    this.live.push(f);
    f();
    return b;
  }
  slider(label, o) {
    const b = el('label', 'ctl'),
      v = el('output'),
      l = el('span', 'lab', label);
    l.append(v);
    const i = el('input');
    Object.assign(i, { type: 'range', min: o.min, max: o.max, step: o.step || 0.01 });
    b.append(l, i);
    this.root.append(b);
    const f = () => {
      if (document.activeElement !== i || !this.busy) i.value = o.get();
      v.textContent = o.fmt ? o.fmt(o.get()) : o.get();
      i.style.setProperty('--f', `${((o.get() - o.min) / (o.max - o.min)) * 100}%`);
    };
    i.oninput = () => {
      this.busy = this.touched = true;
      o.set(+i.value);
      this.sync();
      this.busy = false;
    };
    this.live.push(f);
    f();
    return b;
  }
  button(label, on) {
    const b = el('button', 'do', label);
    b.type = 'button';
    b.onclick = () => {
      this.touched = true;
      on();
      this.sync();
    };
    this.root.append(b);
    return b;
  }
  input(label, value, on, o = {}) {
    const b = el('label', 'ctl');
    b.append(el('span', 'lab', label));
    const i = el('input');
    i.type = 'text';
    i.value = value;
    i.maxLength = o.max || 90;
    i.spellcheck = false;
    i.placeholder = o.hint || '';
    b.append(i);
    this.root.append(b);
    let t;
    i.oninput = () => {
      this.touched = true;
      clearTimeout(t);
      t = setTimeout(() => on(i.value), o.wait ?? 0);
    };
    i.onkeydown = (e) => e.stopPropagation();
    this.live.push(() => {
      if (o.get && document.activeElement !== i) i.value = o.get();
    });
    return i;
  }
}
// Pieces for the panel on the right.
export const big = (v, t = '') => `<p class="big">${v}</p>${t && `<p>${t}</p>`}`;
export const code = (s) => `<div class="code">${s}</div>`;
export const rows = (list, head) =>
  `<table class="rows">${head ? `<tr>${head.map((h) => `<th>${h}</th>`).join('')}</tr>` : ''}${list.map((r) => `<tr>${r.map((c) => `<td>${c}</td>`).join('')}</tr>`).join('')}</table>`;
export const key = (colour, name, value) => `<div class="key"><i style="background:${colour}"></i><span>${name}</span>${value == null ? '' : `<b>${value}</b>`}</div>`;
export const note = (text, head = 'Good to know', kind = '') => `<div class="story ${kind}"><h2>${head}</h2><p>${text}</p></div>`; // kind 'fix' = green
~~~~

#### File: `src/stage.js`

~~~~js
// The studio: renderer, light, camera and pointer.
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js';
import { OutputPass } from 'three/examples/jsm/postprocessing/OutputPass.js';
import { N8AOPass } from 'n8ao';
import { THREE, gsap, V3, clamp, mix, FOG } from './kit.js';

export class Stage {
  constructor(canvas, { plain = false, calm = false } = {}) {
    this.calm = calm;
    this.plain = plain;
    this.canvas = canvas;
    const r = (this.r = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: 'high-performance' }));
    r.shadowMap.enabled = true;
    r.shadowMap.type = THREE.PCFShadowMap;
    r.toneMapping = THREE.NoToneMapping;
    this.scene = new THREE.Scene();
    this.cam = new THREE.PerspectiveCamera(30, 1, 0.4, 220);
    this.ratio = Math.min(devicePixelRatio, 2);
    // Light: a big soft sky, one warm sun with a shadow, and a little fill from the front.
    this.scene.add(new THREE.HemisphereLight('#F6FBFF', '#FFF3E4', 2.05));
    this.sun = new THREE.DirectionalLight('#FFFAF0', 1.75);
    this.sun.castShadow = true;
    this.sun.shadow.mapSize.set(2048, 2048);
    this.sun.shadow.radius = 5;
    this.sun.shadow.bias = -0.0006;
    this.sun.shadow.normalBias = 0.02;
    Object.assign(this.sun.shadow.camera, { left: -11, right: 11, top: 11, bottom: -11, near: 1, far: 50 });
    this.scene.add(this.sun, this.sun.target);
    // The backdrop is painted on the screen itself: soft sky at the top, warm white at the bottom.
    this.dome = new THREE.Mesh(
      new THREE.PlaneGeometry(2, 2),
      new THREE.ShaderMaterial({
        depthWrite: false,
        depthTest: false,
        uniforms: { low: { value: new THREE.Color('#FCF9F2') }, high: { value: new THREE.Color('#C6E3F5') }, air: { value: 0 } },
        vertexShader: 'varying vec2 p; void main(){ p = position.xy * .5 + .5; gl_Position = vec4(position.xy, 1., 1.); }',
        fragmentShader: `uniform vec3 low, high; uniform float air; varying vec2 p; void main(){ float t = smoothstep(mix(.34, -.35, air), mix(1.12, 1.25, air), p.y + (p.x - .5) * .12); gl_FragColor = vec4(mix(low, high, t), 1.);
      #include <colorspace_fragment>
    }`,
      }),
    );
    this.dome.frustumCulled = false;
    this.dome.renderOrder = -10;
    this.scene.add(this.dome);
    this.floor = new THREE.Mesh(new THREE.PlaneGeometry(400, 400), new THREE.ShadowMaterial({ color: '#33506B', opacity: 0.2 }));
    this.floor.rotation.x = -Math.PI / 2;
    this.floor.receiveShadow = true;
    this.scene.add(this.floor);
    this.ctl = new OrbitControls(this.cam, canvas);
    Object.assign(this.ctl, { enableDamping: true, dampingFactor: 0.08, minDistance: 2, maxDistance: 60, zoomSpeed: 0.7, rotateSpeed: 0.8 });
    this.ctl.addEventListener('start', () => {
      this.user = true;
      this.fly?.kill();
      this.onUser?.();
    });
    this.rig = { x: 0, y: 2, z: 0, az: 0, el: 0.2, d: 14 };
    this.free = { x: 0, y: 0, w: 1, h: 1 };
    this.shift = { x: 0, y: 0 };
    this.user = false;
    this.ray = new THREE.Raycaster();
    this.ndc = new THREE.Vector2(9, 9);
    this.px = { x: 0, y: 0 };
    if (!plain) {
      const rt = new THREE.WebGLRenderTarget(4, 4, { type: THREE.HalfFloatType, samples: 4 });
      this.fx = new EffectComposer(r, rt);
      this.ao = new N8AOPass(this.scene, this.cam, 4, 4);
      Object.assign(this.ao.configuration, {
        aoRadius: 0.9,
        distanceFalloff: 0.6,
        intensity: 2.1,
        color: new THREE.Color('#2B4460'),
        gammaCorrection: false,
        halfRes: true,
        depthAwareUpsampling: true,
      });
      this.ao.setQualityMode('Medium');
      this.fx.addPass(this.ao);
      this.fx.addPass(new OutputPass());
    }
    this.pointer();
  }
  resize(w, h, free) {
    this.w = w;
    this.h = h;
    this.free = free;
    this.r.setPixelRatio(this.ratio);
    this.r.setSize(w, h, false);
    this.fx?.setPixelRatio(this.ratio);
    this.fx?.setSize(w, h);
    this.cam.aspect = w / h;
    this.cam.setViewOffset(w, h, w / 2 - (free.x + free.w / 2), h / 2 - (free.y + free.h / 2), w, h);
    this.cam.updateProjectionMatrix();
    if (this.spec) this.look(this.spec, this.origin, 0);
  }
  /** spec: { at:[x,y,z], see:[width,height], az, el }: the distance follows from what must be visible. */
  look(spec, origin = V3(), dur = 2) {
    this.spec = spec;
    this.origin = origin;
    const k = 2 * Math.tan(THREE.MathUtils.degToRad(this.cam.fov / 2)),
      d = Math.max(spec.see[1] / ((k * this.free.h) / this.h), spec.see[0] / ((k * this.free.w) / this.h));
    const [x, y, z] = spec.at;
    const to = { x: origin.x + x, y: y, z: origin.z + z, az: spec.az || 0, el: spec.el ?? 0.15, d: d * (spec.near ?? 1) };
    this.fly?.kill();
    if (this.user) this.readRig();
    this.user = false;
    const far = Math.hypot(to.x - this.rig.x, to.z - this.rig.z);
    this.ctl.maxDistance = Math.max(40, d * 2.2);
    if (!dur || this.calm) {
      Object.assign(this.rig, to);
      this.hopUp = 0;
      this.apply(0);
      return;
    }
    const o = { u: 0 },
      a = { ...this.rig };
    this.fly = gsap.to(o, {
      u: 1,
      duration: far > 12 ? Math.max(dur, 2.6) : dur,
      ease: 'power2.inOut',
      onUpdate: () => {
        for (const n in to) this.rig[n] = mix(a[n], to[n], o.u);
        if (far > 12) this.rig.d += Math.sin(o.u * Math.PI) * Math.min(14, far * 0.3);
      },
    });
  }
  readRig() {
    const t = this.ctl.target,
      o = this.cam.position.clone().sub(t),
      d = o.length();
    Object.assign(this.rig, { x: t.x, y: t.y, z: t.z, d, el: Math.asin(clamp(o.y / d, -1, 1)), az: Math.atan2(o.x, o.z) });
  }
  apply(t) {
    if (this.user) {
      this.ctl.update();
      return;
    }
    const r = this.rig,
      s = this.calm ? 0 : 1,
      az = r.az + Math.sin(t * 0.22) * 0.05 * s,
      el = r.el + Math.sin(t * 0.17 + 1) * 0.018 * s;
    this.cam.position.set(r.x + Math.sin(az) * Math.cos(el) * r.d, r.y + Math.sin(el) * r.d, r.z + Math.cos(az) * Math.cos(el) * r.d);
    this.ctl.target.set(r.x, r.y, r.z);
    this.cam.lookAt(this.ctl.target);
  }
  air(v, dur = 1.6) {
    const u = this.dome.material.uniforms.air;
    gsap.to(u, { value: v, duration: dur });
    gsap.to(this.floor.material, { opacity: 0.2 * (1 - v), duration: dur });
  }
  // A click or tap is not a turn: after it, the guided camera goes on.
  pointer() {
    const el = this.canvas;
    this.drags = [];
    let on = null,
      down = null;
    const aim = (e) => {
      const b = el.getBoundingClientRect();
      this.px = { x: e.clientX, y: e.clientY };
      this.ndc.set(((e.clientX - b.left) / b.width) * 2 - 1, -((e.clientY - b.top) / b.height) * 2 + 1);
      this.ray.setFromCamera(this.ndc, this.cam);
    };
    el.addEventListener(
      'pointerdown',
      (e) => {
        aim(e);
        down = { x: e.clientX, y: e.clientY };
        down.user = this.user;
        down.touch = e.pointerType === 'touch';
        const live = this.drags.filter((d) => d.on()),
          find = () =>
            this.ray.intersectObjects(
              live.map((d) => d.mesh),
              true,
            )[0];
        let hit = find();
        if (!hit && down.touch && live.length) {
          for (const r of [7, 14, 21, 28])
            for (let k = 0; k < 12 && !hit; k++) {
              aim({ clientX: e.clientX + Math.cos(k * 0.5236) * r, clientY: e.clientY + Math.sin(k * 0.5236) * r });
              hit = find();
            }
          aim(e);
        }
        if (!hit && down.touch) this.onHover?.(this.ray);
        if (hit) {
          on = live.find((d) => {
            let o = hit.object;
            while (o && o !== d.mesh) o = o.parent;
            return !!o;
          });
          this.ctl.enabled = false;
          el.setPointerCapture(e.pointerId);
          on.start?.(this.ray);
          this.onDrag?.();
        }
      },
      true,
    );
    el.addEventListener('pointermove', (e) => {
      aim(e);
      if (on) on.move(this.ray);
      else {
        const live = this.drags.filter((d) => d.on());
        el.style.cursor =
          live.length &&
          this.ray.intersectObjects(
            live.map((d) => d.mesh),
            true,
          )[0]
            ? 'grab'
            : this.onHover?.(this.ray)
              ? 'pointer'
              : '';
      }
    });
    const up = (e) => {
      if (on) {
        on.end?.();
        on = null;
        this.ctl.enabled = true;
      } else if (down && Math.hypot(e.clientX - down.x, e.clientY - down.y) < (down.touch ? 12 : 5)) {
        aim(e);
        if (!down.user && this.user) {
          this.look(this.spec, this.origin, 0.5);
          this.onGuided?.();
        }
        this.onClick?.(this.ray);
      }
      down = null;
    };
    el.addEventListener('pointerup', up);
    el.addEventListener('pointercancel', () => {
      on = null;
      this.ctl.enabled = true;
    });
    el.addEventListener('pointerleave', () => {
      this.ndc.set(9, 9);
      this.onHover?.(null);
    });
  }
  draw(t) {
    this.apply(t);
    const g = this.ctl.target;
    this.sun.target.position.set(g.x, g.y * 0.4, g.z);
    this.sun.position.set(g.x + 7, g.y * 0.4 + 15, g.z + 15);
    if (this.fx) this.fx.render();
    else this.r.render(this.scene, this.cam);
  }
}
~~~~

#### File: `src/main.js`

~~~~js
import { Stage } from './stage.js';
import { THREE, gsap, HEAD, BODY, MONO } from './kit.js';
import { $, el, Controls } from './ui.js';
import { makeSteps, CHAPTERS, TITLE } from './steps.js';

const finger = matchMedia('(hover:none) and (pointer:coarse)').matches; // a tablet or a phone
const say = (h) =>
  finger
    ? h
        .replace(/Move the mouse over/g, 'Touch')
        .replace(/Point at/g, 'Touch')
        .replace(/\bClick\b/g, 'Tap')
    : h;
const Q = new URLSearchParams(location.search),
  calm = matchMedia('(prefers-reduced-motion: reduce)').matches || Q.has('calm');
async function start() {
  await Promise.all(
    [`700 20px ${HEAD}`, `600 20px ${HEAD}`, `500 20px ${HEAD}`, `400 20px ${BODY}`, `500 20px ${BODY}`, `500 20px ${MONO}`, `400 20px ${MONO}`].map((f) =>
      document.fonts.load(f, 'Ag09ğşé'),
    ),
  );
  const stage = new Stage($('#c'), { plain: Q.has('plain') || finger, calm }),
    controls = new Controls($('#controls')),
    see = $('#see');
  const ctx = {
    stage,
    controls,
    set: null,
    step: null,
    sync() {
      controls.sync();
      this.look();
    },
    look() {
      const h = say(this.step?.see?.() || '');
      if (h !== this.html) {
        this.html = h;
        see.innerHTML = h;
      }
    },
  };
  const steps = makeSteps(ctx);
  ctx.steps = steps;
  let at = -1,
    playing = false,
    clock = 0,
    last = 0,
    told = 0;
  const phone = matchMedia('(max-width:820px),(max-width:1100px) and (orientation:portrait)'),
    sideways = matchMedia('(orientation:landscape) and (max-height:500px)'); // the same rules as in style.css
  // WebKit on Linux paints the text into the blur behind it. Safari doesn't.
  if (/Linux.*Version\/.*Safari/.test(navigator.userAgent) && !/Chrome|Android/.test(navigator.userAgent)) $('#veil').style.cssText = 'backdrop-filter:none;-webkit-backdrop-filter:none';
  const place = () => {
    if (phone.matches || sideways.matches) {
      if (see.parentNode !== $('#story')) $('#story').append(see);
    } else if (see.parentNode !== document.body) $('#recenter').before(see);
  };
  const free = () => {
    const w = innerWidth,
      h = innerHeight,
      s = $('#story').getBoundingClientRect(),
      b = $('#bar').getBoundingClientRect();
    if (sideways.matches) return { x: 0, y: 0, w: s.left, h: b.top };
    if (phone.matches) return { x: 0, y: 0, w, h: s.top };
    const l = s.width - 34,
      r = ctx.step?.see ? see.getBoundingClientRect().width + 34 : 24;
    return { x: l, y: 14, w: w - l - r, h: b.top - 24 };
  };
  const size = () => {
    place();
    stage.resize(innerWidth, innerHeight, free());
  };
  addEventListener('resize', size);
  // the track
  const segs = [];
  CHAPTERS.forEach((name, c) => {
    const mine = steps.filter((s) => s.ch === c),
      d = el('div', 'chap');
    d.style.flexGrow = mine.length;
    const g = el('div', 'segs');
    mine.forEach((s) => {
      const i = steps.indexOf(s),
        b = el('button', '', '<i><u></u></i>');
      b.type = 'button';
      b.title = s.title;
      b.setAttribute('aria-label', `${i + 1}. ${s.title}`);
      b.onclick = () => go(i);
      segs[i] = b;
      g.append(b);
    });
    d.append(g, el('b', '', name));
    $('#track').append(d);
  });
  const paintTrack = () => {
    segs.forEach((b, i) => {
      b.classList.toggle('on', i === at);
      b.firstChild.firstChild.style.width = i < at ? '100%' : i === at ? `${Math.min(100, playing || clock ? (clock / steps[at].dur) * 100 : 100)}%` : '0';
      if (i === at) b.setAttribute('aria-current', 'step');
      else b.removeAttribute('aria-current');
    });
  };
  function go(i, { cut = false } = {}) {
    if (i < 0 || i >= steps.length) return;
    const old = ctx.set,
      s = steps[i];
    ctx.step?.leave?.();
    at = i;
    clock = 0;
    told = 0;
    ctx.step = s;
    ctx.html = null;
    const set = s.set;
    ctx.set = set;
    set.g.visible = true;
    if (old && old !== set) {
      old.leave();
      gsap.delayedCall(cut || calm ? 0 : 2.4, () => {
        if (ctx.set !== old) old.g.visible = false;
      });
    }
    $('#veil').classList.toggle('on', !!s.veil);
    $('#chapter').textContent = CHAPTERS[s.ch];
    $('#title').textContent = s.title;
    $('#text').innerHTML = say(s.text);
    document.title = `${s.title} | ${TITLE}`;
    controls.clear();
    see.scrollTop = $('#story').scrollTop = 0;
    set.enter(s);
    s.enter?.();
    s.ui?.(controls);
    ctx.look();
    [$('#text'), $('#controls')].forEach((e) => {
      e.classList.remove('in');
      void e.offsetWidth;
      e.classList.add('in');
    });
    stage.free = free();
    size();
    stage.look(phone.matches && s.phone ? { ...s.cam, ...s.phone } : s.cam, set.origin, cut ? 0 : s.fly || 2);
    stage.air(s.air || 0, cut ? 0 : 1.6);
    set.to(s.p || {});
    $('#prev').disabled = i === 0;
    $('#next').disabled = i === steps.length - 1;
    $('#recenter').hidden = true;
    paintTrack();
    button();
    if (voice) speak();
    try {
      history.replaceState(null, '', `#${s.id}`);
    } catch {
      /* file:// */
    }
  }
  const button = () => {
    $('#play').textContent = playing ? 'Pause' : at === steps.length - 1 && clock >= steps[at].dur ? 'Play again' : 'Play';
    $('#clock').textContent = `${at + 1} of ${steps.length}`;
  };
  const play = (on) => {
    if (on && at === steps.length - 1 && clock >= steps[at].dur) {
      playing = true;
      go(0);
      return;
    }
    playing = on;
    button();
  };
  // Reading aloud uses the voice that is built into the computer. It is off until you ask for it.
  let voice = false,
    talking = false;
  const speak = () => {
    speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(`${steps[at].title}. ${$('#text').textContent}`);
    u.rate = 1.02;
    u.lang = 'en-US';
    talking = true;
    u.onend = u.onerror = () => {
      talking = false;
    };
    speechSynthesis.speak(u);
  };
  if (!('speechSynthesis' in window)) $('#voice').hidden = true;
  $('#voice').onclick = () => {
    voice = !voice;
    $('#voice').setAttribute('aria-pressed', voice);
    if (voice) speak();
    else {
      speechSynthesis.cancel();
      talking = false;
    }
  };
  $('#next').onclick = () => go(at + 1);
  $('#prev').onclick = () => go(at - 1);
  $('#play').onclick = () => play(!playing);
  $('#reset').onclick = () => {
    playing = false;
    steps.forEach((s) => s.reset?.());
    go(0);
  };
  stage.onDrag = () => {
    controls.touched = true;
  };
  stage.onUser = () => {
    $('#recenter').hidden = false;
  };
  stage.onGuided = () => {
    $('#recenter').hidden = true;
  };
  if (finger) $('.tip').textContent = 'Drag to turn. Pinch to zoom.';
  $('#recenter').onclick = () => {
    stage.look(steps[at].cam, ctx.set.origin, 1.4);
    $('#recenter').hidden = true;
  };
  stage.onHover = (r) => ctx.set?.over?.(r) || false;
  stage.onClick = (r) => ctx.set?.click?.(r);
  addEventListener('keydown', (e) => {
    if (e.target.matches('input') || e.metaKey || e.ctrlKey || e.altKey) return;
    if (e.key === 'ArrowRight') go(at + 1);
    else if (e.key === 'ArrowLeft') go(at - 1);
    else if (e.key === ' ' && !e.target.matches('button')) {
      e.preventDefault();
      play(!playing);
    }
  });
  // The loop. If the picture is slow, sharpness goes down first, then the fine shadows.
  let slow = 0,
    frames = 0;
  const tick = (ms) => {
    requestAnimationFrame(tick);
    const t = ms / 1000,
      dt = Math.min(0.1, t - last);
    last = t;
    if (playing && !document.hidden) {
      clock += dt;
      const A = steps[at].auto;
      while (A && told < A.length && clock >= A[told][0]) {
        const f = A[told++][1];
        if (!controls.touched) {
          f();
          ctx.sync();
        }
      }
      if (clock >= steps[at].dur && !talking) {
        if (at < steps.length - 1) go(at + 1);
        else {
          playing = false;
          button();
        }
      }
      paintTrack();
    }
    for (const s of ctx.sets) if (s.g.visible) s.tick(t, dt);
    ctx.step?.tick?.(t, dt);
    stage.draw(t);
    frames++;
    if (frames % 5 === 0) controls.sync();
    if (!Q.has('still') && frames > 30) {
      slow = slow * 0.97 + (dt > 0.034 ? 0.03 : 0);
      if (slow > 0.8) {
        slow = 0;
        frames = 0;
        if (stage.ratio > 1) {
          stage.ratio = Math.max(1, stage.ratio - 0.5);
          size();
        } else if (stage.fx) {
          stage.fx = null;
          size();
        }
      }
    }
  };
  const first = Math.max(
    0,
    steps.findIndex((s) => s.id === location.hash.slice(1)),
  );
  size();
  go(first, { cut: true });
  window.lesson = {
    go,
    steps,
    ctx,
    stage,
    get at() {
      return at;
    },
    get playing() {
      return playing;
    },
    get clock() {
      return clock;
    },
    set clock(v) {
      clock = v;
    },
    THREE,
    gsap,
  };
  requestAnimationFrame((t) => {
    last = t / 1000;
    tick(t);
    $('#boot').classList.add('gone');
  });
}
start().catch((e) => {
  console.error(e);
  $('#boot').innerHTML = `<p>The 3D view could not start: ${String(e.message || e).replace(/\.+$/, '')}.<br>Please try a current version of Chrome, Edge, Firefox or Safari.</p>`;
});
~~~~

#### File: `tools/check.mjs`

~~~~js
// Goes through every step on eight screens like a person: uses every control, reads every panel, plays the film's own actions.
//   node tools/check.mjs                              everything
//   node tools/check.mjs --pics                       and a picture of every step in shots/
//   node tools/check.mjs --steps 1-10 --only desktop,phone   a part of it (long lessons: run parts side by side)
//   node tools/check.mjs --size 1920x1080             only this screen size; --size 1180x820t is a touch screen
//   node tools/check.mjs --browser firefox            in another browser: firefox or webkit (the engine of Safari)
// Needs Playwright once: npm install -D playwright, then npx playwright install chromium (or firefox, webkit). It serves the page as a strict web host does: nothing may load from outside.
import http from 'node:http';
import fs from 'node:fs';
import path from 'node:path';
import { createRequire } from 'node:module';
const here = path.resolve(import.meta.dirname, '..'),
  pics = process.argv.includes('--pics'),
  opt = (n) => process.argv[process.argv.indexOf(n) + 1 || Infinity],
  [from, to] = (opt('--steps') || '1-999').split('-').map(Number),
  only = opt('--only')?.split(','),
  kind = opt('--browser') || 'chromium',
  engine = createRequire(import.meta.url)('playwright')[kind];
const SCREENS = [
  ['desktop', 1440, 900],
  ['laptop', 1280, 720],
  ['ipad-wide', 1376, 940, 1],
  ['ipad-tall', 1032, 1284, 1],
  ['android-tablet', 1280, 800, 1],
  ['phone', 390, 844, 1],
  ['android-phone', 412, 915, 1],
  ['phone-sideways', 844, 390, 1],
];
const csp =
  "sandbox allow-scripts; default-src 'none'; script-src 'self' 'unsafe-inline'; style-src 'unsafe-inline'; font-src data:; img-src data: blob:; connect-src 'self'";
const server = http.createServer((q, r) => {
  const n = new URL(q.url, 'http://x').pathname.replace(/^\/$/, '/index.html');
  if (!['/index.html', '/app.js'].includes(n)) return void r.writeHead(404).end();
  r.writeHead(200, { 'content-type': n.endsWith('html') ? 'text/html' : 'text/javascript', 'content-security-policy': csp });
  fs.createReadStream(here + n).pipe(r);
});
await new Promise((ok) => server.listen(0, '127.0.0.1', ok));
const home = `http://127.0.0.1:${server.address().port}/`;
const browser = await engine.launch(kind === 'chromium' ? { args: ['--use-angle=swiftshader', '--enable-unsafe-swiftshader', '--ignore-gpu-blocklist'] } : {});
const look = () => {
  // runs inside the page
  const $ = (s) => document.querySelector(s),
    story = $('#story'),
    see = $('#see'),
    step = lesson.steps[lesson.at],
    f = lesson.stage.free,
    V = lesson.THREE.Vector3,
    hid = [],
    cam = lesson.stage.cam;
  lesson.ctx.set.g.traverse((o) => {
    if (!o.isLabel || !o.text || o.material.opacity < 0.1) return;
    for (let q = o; q; q = q.parent) if (!q.visible || q.scale.x < 0.05) return;
    const xs = [],
      ys = [];
    for (const [a, b] of [
      [0, 0],
      [1, 0],
      [0, 1],
      [1, 1],
    ]) {
      const c = o.geometry.attributes.position,
        v = new V()
          .fromBufferAttribute(c, a + 2 * b)
          .applyMatrix4(o.matrixWorld)
          .project(cam);
      xs.push(((v.x + 1) / 2) * innerWidth);
      ys.push(((1 - v.y) / 2) * innerHeight);
    }
    if (Math.min(...xs) < f.x - 4 || Math.max(...xs) > f.x + f.w + 4 || Math.min(...ys) < f.y - 14 || Math.max(...ys) > f.y + f.h + 14) hid.push(o.text);
  });
  const side = see.parentNode !== story,
    small = (innerWidth < 1100 && innerHeight > innerWidth) || innerHeight <= 500, // here the story may scroll
    all = [...document.querySelectorAll('#story *,#see *')];
  return {
    id: step.id,
    words: $('#text').textContent.trim().split(/\s+/).length,
    tall: small ? 0 : Math.max(story.scrollHeight - story.clientHeight, side ? see.scrollHeight - see.clientHeight : 0),
    wide: all.filter((x) => x.clientWidth && x.scrollWidth > x.clientWidth + 2 && getComputedStyle(x).display !== 'inline').map((x) => x.className || x.tagName),
    tiny: matchMedia('(pointer:coarse)').matches
      ? [...document.querySelectorAll('#controls button,#keys button,#controls input')].filter((x) => x.offsetHeight && x.offsetHeight < 38).length
      : 0,
    text: story.textContent + see.textContent,
    hid,
  };
};
async function visit([name, width, height, touch]) {
  const page = await browser.newPage({ viewport: { width, height }, hasTouch: !!touch, ...(kind === 'firefox' ? {} : { isMobile: !!touch }) }),
    bad = new Set();
  let ok = 0;
  const t0 = Date.now(),
    wait = (ms) => page.waitForTimeout(ms);
  page.on('pageerror', (e) => bad.add(`ERROR ${e.message}`));
  page.on('console', (m) => {
    if (['error', 'warning'].includes(m.type()) && !/GPU stall|GL Driver/.test(m.text())) bad.add(m.text().slice(0, 200));
  });
  page.on('request', (r) => {
    if (!/^(data|blob):/.test(r.url()) && !r.url().startsWith(home)) bad.add(`loads from outside: ${r.url()}`);
  });
  await page.goto(`${home}?calm&plain&still`);
  await page.waitForFunction(() => window.lesson, null, { timeout: 60000 });
  const count = await page.evaluate(() => lesson.steps.length);
  const test = async (where) => {
    const r = await page.evaluate(look),
      say = (c, m) => {
        if (c) bad.add(`${r.id}${where}: ${m}`);
        else ok++;
      };
    say(/undefined|NaN|\[object/.test(r.text), 'strange text');
    say(r.wide.length, `too wide ${r.wide}`);
    say(r.tall > 1, `panel or story ${r.tall} px too tall`);
    say(r.tiny, `${r.tiny} small targets`);
    say(touch && /\bmouse\b|\bClick\b/.test(r.text), 'mouse words on a touch screen');
    if (!where) {
      say(r.words > 75, `${r.words} words, too long`);
      say(r.hid.length, `labels outside the free area: ${r.hid.join(' | ')}`);
    }
    return r.id;
  };
  await page.evaluate((i) => lesson.go(i), from - 1);
  for (let i = from - 1; i < Math.min(to, count); i++) {
    if (i >= from) await page.click('#next');
    await wait(220);
    const id = await test('');
    if (pics) {
      fs.mkdirSync(`${here}/shots/${name}`, { recursive: true });
      await page.screenshot({ path: `${here}/shots/${name}/${String(i + 1).padStart(2, '0')}-${id}.png` });
    }
    for (const b of await page.$$('#controls button')) {
      const t = await b.textContent();
      await b.click();
      await wait(80);
      await test(` "${t}"`);
    }
    for (const s of await page.$$('#controls input[type=range]'))
      for (const v of ['min', 'max']) {
        await s.evaluate((e, k) => {
          e.value = e[k];
          e.dispatchEvent(new Event('input', { bubbles: true }));
        }, v);
        await wait(60);
        await test(` slider ${v}`);
      }
    for (const [k] of await page.evaluate(() => (lesson.steps[lesson.at].auto || []).map((a) => [a[0]]))) {
      await page.evaluate((k) => {
        lesson.steps[lesson.at].auto.find((a) => a[0] === k)[1]();
        lesson.ctx.sync();
      }, k);
      await wait(40);
      await test(` film at ${k} s`);
    }
  }
  await page.click('#reset');
  await page.click('#play');
  await wait(150);
  if (await page.evaluate(() => lesson.playing && lesson.at === 0)) ok++;
  else bad.add('Reset or Play does not work');
  await page.close();
  console.log(
    `${name} ${width}x${height}: steps ${from}-${Math.min(to, count)}, ${ok} ok, ${bad.size} problems, ${Math.round((Date.now() - t0) / 1000)} s${[...bad].map((b) => `\n  ${b}`).join('')}`,
  );
  return bad.size;
}
const own = opt('--size')?.match(/^(\d+)x(\d+)(t?)$/),
  list = own ? [['your-screen', +own[1], +own[2], own[3] ? 1 : 0]] : SCREENS.filter((s) => !only || only.includes(s[0]));
let sum = 0;
await Promise.all(
  [0, 1, 2].map(async () => {
    while (list.length) sum += await visit(list.shift());
  }),
);
await browser.close();
server.close();
process.exit(sum ? 1 : 0);
~~~~
