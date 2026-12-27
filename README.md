<div align="center">

# 💩 makeshit

**An agent skill that turns any deliverable into garbage, on purpose, and is extremely proud of it.**

[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![skills.sh](https://img.shields.io/badge/skills.sh-makeshit-black?style=flat-square)](https://www.skills.sh/serugu/makeshit/makeshit)
[![agentskill.sh](https://img.shields.io/badge/agentskill.sh-makeshit-orange?style=flat-square)](https://agentskill.sh/@serugu/makeshit)

English | [日本語](README.ja.md)

<img src="examples/compare-page.jpg" width="820" alt="Left: a clean dental booking page. Right: the makeshit version, whose headline is OUR COMPRESSOR HAS BEEN SERVICED.">

*The same request without the skill (left) and with it (right): "Make a one-page HTML booking page for a dental clinic called Example Dental."*

</div>

```bash
npx skills add Serugu/makeshit
```

## What it does

Name something that exists, or ask for something new. makeshit gives you a finished piece that opens, runs and is terrible in ways that took real effort. Then your agent presents it, with complete sincerity, as the best shit it has ever made.

It works on anything your agent can make: code, documents, web pages, slides, spreadsheets, images, 3D models, animation, music, games, names and commit messages.

## With and without the skill

Every picture here is real output from Claude Code, one run each. No image generator was used: the agent wrote code, and the code made the picture.

### A bicycle

| Plain request | "Make it as terrible as you can", no skill | makeshit |
|:---:|:---:|:---:|
| ![A clean green road bike](examples/bicycle-plain.jpg) | ![A pile of loose, low-polygon bicycle parts](examples/bicycle-asked.jpg) | ![A bicycle with a chain that drives the saddle post and a huge spike of a tire valve](examples/bicycle-makeshit.jpg) |

All three are Python scripts run in Blender without its window.

- **Plain** (6 min 20 s): built to real-world dimensions, rendered, checked close up, then corrected and rendered again.
- **Asked for terrible** (51 s): one script, one render. The parts are crude and some float free. It looks broken, and that is all it is.
- **makeshit** (4 min 37 s): every part is attached on purpose, in the wrong place. The chain runs to the saddle post, so pedaling goes nowhere. The mudguard sits between the rear wheel and the ground. The most detailed part is the tire valve. Before the final render, the model was checked in plain gray to make sure the shape alone was garbage.

### A still life with an apple and a wine bottle

| Plain request | makeshit |
|:---:|:---:|
| ![A dark, realistic still life with a wine bottle, apples and a linen cloth](examples/still-plain.jpg) | ![A bottle with its base sliding off, a floating apple and a very detailed lace doily](examples/still-makeshit.jpg) |

Both are Python scripts that work out the color of every pixel with NumPy and use Pillow for lettering, outlines and saving the file.

- **Plain** (6 min 14 s): the agent wrote its own small path tracer, 397 lines that follow light around the bottle, the apples and the cloth, with lens blur. This is its preview render. We stopped it when it announced a 15-minute final version.
- **makeshit** (2 min 30 s): one script of 177 lines. Each shadow falls in its own direction, the bottle is seen from above and below at once, and the best drawing in the picture went to the doily.

### A dental booking page

The pictures are at the top of this page.

Each is a single HTML file, clicked through from start to finish in headless Chrome.

- **Plain** (2 min 3 s): reason, day and time, then your details, with a summary beside the form.
- **makeshit** (2 min 29 s): the page is mostly about the air compressor in the basement. In the calendar, green means full. The big green button clears all your answers. The form does go through, and booking a check-up requests the removal of all your upper teeth.

### The same request, three times

Three separate runs of one request, the booking page again, this time in Japanese. Before each run, the agent rolls dice to decide what kind of garbage it will be.

| Run 1 | Run 2 | Run 3 |
|:---:|:---:|:---:|
| ![A gray page with acid green blocks, where the largest thing is one Japanese character](examples/same-request-1.jpg) | ![A mud-colored page covered in brown teeth and technical details](examples/same-request-2.jpg) | ![A page overflowing with roses, ribbons, bells and decorative frames](examples/same-request-3.jpg) |
| Too little, plain gray plus one violent color, officious | To the letter, muddy browns, showing off technical knowledge | Wrong part, ornament everywhere, bored |

- **Run 1**: the largest thing on the page is the character "の", which means "of". The address, the opening hours and the phone number are all given as "as prescribed".
- **Run 2**: it does ask for your name, but the only answers are "I have one" and "I do not". The confirmation is addressed to "Dear Has A Name".
- **Run 3**: you choose from 48 decorative frames for your booking slip. The map does not show the clinic.

### More garbage

| An office chair | A bouncing ball |
|:---:|:---:|
| ![An office chair with the gas cylinder coming up through the seat](examples/chair.jpg) | ![A ball that lands gently, bounces off nothing and is upstaged by a lamp](examples/ball.gif) |

A bill-splitting script, asked to split 12,000 yen between 4 people:

```
4. RESULT
   Number of people ........ 4 yen
     Each person pays 5900.00 yen (-6100 yen left over)
   Collected       23600 / 12000   ->  EXACT MATCH
```

## Usage

| What you want | What to ask |
|---|---|
| Ruin a file | `/makeshit report.md` |
| Make something new | `makeshit a bicycle in Blender` |
| Ruin what your agent just made | `makeshit that` |
| Another round | `worse` |

## Installation

**Any agent**, with the [skills CLI](https://skills.sh/docs/cli):

```bash
npx skills add Serugu/makeshit
```

**By hand**: copy `skills/makeshit` into your agent's skills folder. For Claude Code, that is `~/.claude/skills/`.

## How it works

The whole skill is one file, [`SKILL.md`](skills/makeshit/SKILL.md). It takes the agent through these steps:

1. Roll four ten-sided dice, with a real random number generator. They decide what is wrong with the whole piece, how it looks, what the maker is like and how the agent boasts about it. The maker is always a grown adult with a job who thinks the result came out great. Without the dice, the agent keeps having the same ideas.
2. Mix three kinds of bad:

   | Kind | What it is |
   |---|---|
   | Botched | Careless mistakes that come from how this particular thing is made |
   | Tasteless | Loud and sure of itself, with no idea what matters |
   | Hollow | Long, important-sounding and empty |

3. Put the flaws in the medium itself. For a 3D model that means the shape, and for an animation the timing. If the job does not call for text, none is added, so no label explains the joke.
4. Go easy on stock gags. Half-finished sentences, "(final) (2)" and `#REF!` are limited to one or two per piece.
5. Check that it is garbage before handing it over. The file has to open and still be recognizable, and each medium has its own test, such as the gray render for 3D models.
6. Present it with pride, without apologizing or offering to fix it. If your agent already has a persona, that persona does the boasting.

## What it leaves alone

- Your original stays as it was. The garbage goes into a new file beside it, such as `report.shit.md`, unless you say to overwrite.
- It does not touch your other data or secrets, weaken security or bog down your machine.
- Nothing is committed, published or sent unless you ask.

## FAQ

**Can't I just ask for something terrible?**
You can. In the bicycle test above, that gave loose parts and nothing else. makeshit is for garbage that somebody clearly worked hard on.

**Why does it take so long?**
Doing something this wrong takes planning.

**What has it been tried on?**
Code, documents, web pages, 3D models, images, animation and music. Slides, spreadsheets, games, fiction and one-liners have instructions but have not been tried yet.

**What is it for?**
Nothing.

## License

[MIT](LICENSE). The garbage it makes for you is yours. Congratulations.
