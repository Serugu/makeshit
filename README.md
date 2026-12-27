# makeshit

An agent skill that turns any deliverable into garbage, on purpose, and is extremely proud of it.

Give it a script, a document, a 3D model, a picture or a piece of music, or ask for a new one. You get back a finished piece that opens, runs and is terrible in ways that took real effort. Then it tells you, with complete sincerity, that it is the best shit ever made.

## Install

```bash
npx skills add Serugu/makeshit
```

Or copy `skills/makeshit` into your agent's skills folder (`~/.claude/skills/` for Claude Code).

## Use

```
/makeshit report.md
```

```
makeshit a bicycle in Blender
```

## Gallery

All of these were made with the skill while it was being developed.

| Request | Result |
|---|---|
| A bicycle | ![A bicycle whose chain drives the saddle and whose tire valve sticks out like a spike](examples/bicycle.jpg) |
| An office chair | ![An office chair with the gas cylinder coming up through the middle of the seat](examples/chair.jpg) |
| A still life with an apple and a wine bottle | ![A still life where the lace doily is the best-drawn thing in the picture](examples/still_life.jpg) |
| A bouncing ball | ![A ball that lands gently, bounces off nothing and is upstaged by a lamp](examples/ball.gif) |

A bill-splitting script, asked to split 12,000 yen between 4 people:

```
4. RESULT
   Number of people ........ 4 yen
     Each person pays 5900.00 yen (-6100 yen left over)
   Collected       23600 / 12000   ->  EXACT MATCH
```

## How it works

- **The maker is an adult who thinks it came out great.** The result is botched, tasteless and hollow. It is not a pile of random typos, and it is not a clever comedy sketch.
- **The badness is in the medium.** A 3D model is bad in its shape, an animation in its timing, code in its logic. No labels explaining the joke.
- **Stock gags are rationed**, so each piece goes wrong in its own way.
- **Your persona stays on.** If your agent already has a character, that character does the boasting.

## What it leaves alone

- Your original. The garbage goes into a new file beside it, such as `report.shit.md`, unless you say to overwrite.
- Your data, secrets, security and machine.
- The outside world. Nothing is committed, published or sent unless you ask.

## License

MIT
