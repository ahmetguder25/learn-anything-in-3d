# About the example

This kit is for **any** subject. You don't need to know anything on this page to use it.

It only explains the pictures and the film. They all come from one real lesson with 28 steps, about how AI finds answers in your documents. Its subject is the search behind **RAG** (retrieval-augmented generation). RAG means: before an AI answers, it first looks up the right passages in your own documents, so it doesn't have to answer from memory.

Real documents are often dry, so the lesson uses the handbook of an invented zoo. That is why there is a penguin. One question travels through everything: *"What do the black and white birds get for lunch?"* The handbook never says "black and white birds", and it never says "lunch". How can a computer still find the penguins' feeding times?

**1. Read the page.** For a computer, a PDF has no words, headings or tables. It only has letters, lines and pictures at certain places. The lesson pulls the page apart and builds the table back, box by box.

[![A page of a zoo handbook, its text, table lines and picture floating in separate layers](images/pull-it-apart.webp)](2-build-your-lesson/look/pull-it-apart.png)

**2. Know what is valid.** A rule can start later, be moved or be cancelled. Drag the flags and the penguin to see which rule counts today.

[![A calendar in 3D with a green bar, a flag that says "Opens on 1 May" and a penguin that stands on today](images/move-through-time.webp)](2-build-your-lesson/look/move-through-time.png)

**3. Don't trust the AI blindly.** The AI suggests facts from the text. Simple code then looks for the exact quote. Here the AI swapped two digits, 560 instead of 650, and its fact lands on the floor.

[![A gate between an AI model and a shelf with three stored facts. A fourth fact lies on the floor, marked "not in the text"](images/test-it-at-the-gate.webp)](2-build-your-lesson/look/test-it-at-the-gate.png)

**4. Turn meaning into numbers.** The handbook is cut into 65 small cards. A small language model gives each card a list of 384 numbers, called a **vector** or **embedding**. You can imagine it as an arrow. Texts with a similar meaning get arrows that point in a similar direction, even when they share no words. The question becomes an arrow too, and the cards with the smallest angle to it win. The number on each card, for example 0.47, is this closeness (**cosine similarity**).

[![A glass globe covered with small cards. Lines show the cards closest to a question](images/explore-a-landscape.webp)](2-build-your-lesson/look/explore-a-landscape.png)

A globe has only 3 directions, not 384, so the picture is a simplified shadow of the real thing. The lesson says so on the same screen. That is what this kit means by honest.

**Your subject will look different.** Steel needs a furnace, not a globe. The kit teaches the AI the method and the look, and it invents new scenes for your subject.

[Back to the kit](README.md)
