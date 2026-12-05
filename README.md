# Gorilla Units 🦍

A daily browser game of absurd estimates. How tall is the Eiffel Tower in silverback gorillas? How many ice cubes fit in a pickup truck? You get 60 seconds, a tape measure and your gut.

**Play it:** https://lukaberadze1.github.io/gorilla-units/

It's one HTML file with no build step, no server and no account.

## How a game works

- Each day everyone gets the **same 5 questions**. A new set comes out at local midnight.
- Each question gives you **60 seconds**.
- You guess by dragging along a **tape measure that goes up in powers of ten** (0.1 → 1 → 10 → … → 10 billion), or by typing a number. Typing accepts `2500`, `180k`, `2.5 million`, `3 billion` and `1e6`.
- The tape's handle stays hidden until you touch it, so it can't push your guess towards a starting number.
- After each guess, the **reveal** shows the real answer on the tape (the red line slides over from your guess), your points, and the facts and calculation behind the answer.
- At the end you get your total out of 5,000 and a spoiler-free result to share:

```
Gorilla Units #1  3,840 / 5,000
🟩🟩🟨🟥🟩
```

🟩 means within 2× of the answer, 🟨 within 10×, 🟥 more than 10× off.

- **Practice mode** (`#all` at the end of the address) plays all 30 questions in a row. It doesn't count towards your streak or best score.

## Scoring

Answers range from under 10 to billions, so the score depends on **how many times off** a guess is, not on the raw difference:

```
points = 1000 × max(0, 1 − |log10(guess ÷ answer)| ÷ 2)
```

| Your guess compared to the answer | Points |
|---|---|
| Exact | 1,000 |
| 1.5× off (high or low) | ~910 |
| 2× off | ~850 |
| 10× off | 500 |
| 100× off or worse | 0 |
| No guess before time runs out | 0 |

Being 2× off costs the same whether the answer is 50 or 5 million.

## How the questions are built

Each question combines **two everyday things** (gorillas and the Eiffel Tower, school buses and the Empire State Building). The rules:

1. **Most people have a feel for both things**, so it's a gut estimate with a bit of quick mental maths, not a trivia test.
2. **The answer is asked in its natural unit.** "Walk to the Moon" asks for hours, not years, because people know walking speed in km per hour. The challenge is the estimate, not converting units.
3. **The key numbers are hidden until after you guess.** Before guessing you only see rules that settle what counts ("6.5 ft truck bed, 1-inch cubes, no gaps"). The reveal then shows the real figures.
4. **The answer can be checked.** The figures come from published sources (Ford's spec sheet, Statistics Canada, Statistics Iceland, the UN Environment Programme and so on), and the game **calculates every answer from those figures** in the code, so the maths shown can't disagree with the answer.

## Daily question order

The 30 questions are shuffled once with a fixed seed. Day 0 is 5 December 2026. Day *n* plays questions `5n` to `5n + 4` of that shuffled list, wrapping around, so everyone gets the same set on the same day. With 30 questions, the sets repeat every 6 days.

## Adding a question

Questions are in the `Q` array near the top of the `<script>` in `index.html`:

```js
{
  t: "Eiffel Tower in gorillas",            // short title (score table)
  e: "🗼🦍",                                  // the two things
  q: "How tall is the Eiffel Tower in silverback gorillas stacked on each other's heads?",
  rule: "Gorillas standing upright, feet on head, up to the very tip of the tower.",
  u: "gorillas",                              // answer unit
  facts: ["Eiffel Tower to the tip of its antenna: 330 m",
          "A silverback standing upright: about 1.7 m"],
  w: "330 m ÷ 1.7 m",                         // the calculation shown in the reveal
  a: () => 330 / 1.7                          // computes the answer
}
```

Keep answers between 0.1 and 10 billion (the tape's range), and follow the 4 rules above.

## Saving

Today's progress, your streak and your best score are saved in your browser's `localStorage`. If the browser blocks storage, the game still works and keeps them in memory for the session. Nothing is sent to a server.

## Running it yourself

Open `index.html` in any browser. To host it, put the file on any static host. This repo uses GitHub Pages.

## Status

This is a first prototype. Planned next: more questions, comparing your score with other players ("closer than 87% of players"), and a betting round where you wager on other players' guesses.
