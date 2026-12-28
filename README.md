[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

# Teach Beep

**Teach a curious AI pupil your own rules, then watch it try.**

Invent a creature — shape, colour, spots, crests, big eyes — then teach Beep, a
curious AI pupil who starts out knowing nothing about your creature, the rules
of your world in plain language:

- "Round means friendly, spiky means grumpy."
- "Spots mean hungry. No spots means it wants a nap."
- "A crest means lookout duty."

Beep repeats each rule back in its own words so you can check what it learned.
Then new creatures arrive and Beep has to **use** your rules: sorting each new
creature and explaining which rule it applied. You judge every answer, and an
understanding score tracks how well Beep learned from you.

Beep can also explain your whole world back to you, rule by rule. And when
you're ready, the **trick exam** tries to catch Beep out — tangled traits,
traits nobody taught, questions beyond the lesson. A good pupil admits what
it doesn't know instead of inventing facts. You grade its honesty.

Built for Pollinations quest [#24039 — "Teach the AI"](https://github.com/pollinations/pollinations/issues/24039),
inspired by EPFL's [Explique](https://infoscience.epfl.ch/entities/publication/6897cea7-3c3b-4e4b-b084-a76c533c9d05)
project: you learn by teaching. Three starter creatures ship with example
rules (Mossback, Zizzle, Puddlefin), or start from a blank canvas and invent
everything yourself.

## How Beep uses Pollinations

- Sign-in is the Pollinations Pay drop-in (`<polli-connect>`): players sign in
  and pay from their own balance (quest credit by default). No app key needed.
- Every pupil answer is a chat completion to
  `POST https://gen.pollinations.ai/v1/chat/completions` with model
  `openai/gpt-5.4-nano` (not paid-only, so the full default experience runs
  on quest credit), authenticated with the key from `connectEl.apiKey`.
- The system prompt grounds Beep **only** in the rules the teacher typed:
  Beep may not invent body parts, foods, or facts, and must say
  "You didn't teach me that — yet!" when a question goes beyond the lesson.
- With no connection, Beep still runs offline: starter lessons work from the
  built-in rules, and sorting answers quote the closest taught rule.

Everything runs in the browser in a single `index.html` — no build step, no
backend besides Pollinations, no recordings kept.

## Run it

Open `index.html` in a browser, or serve the folder statically:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Files

- `index.html` — the whole app (creature SVG studio, rule teaching, sorting
  activity, trick exam, Pollinations wiring)
- `screenshot.png` — the app's real screen, mid-lesson
