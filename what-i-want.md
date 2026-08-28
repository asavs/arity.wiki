# What I want (plain words)

First draft. [[axioms]] is current and wins where they disagree — in particular, the talking
(layer 4) is the center, not the part that matters least.

## One sentence

A few AI characters who stay themselves, live somewhere that is mine, each holding only the
tools its job needs, who keep going when I'm not looking, who I can reach from my phone, who
can talk to each other, who can call me when something is wrong — and who I get to *watch*
long enough to learn who they actually are before I put them to work.

## The layers

```mermaid
flowchart LR
    W[1. Who they are] --> H[2. Where they live]
    H --> T[3. What they can touch]
    T --> R[4. How I reach them]
    T --> P[5. How they reach me]
    T --> E[6. How they reach each other]
    R & P & E --> L[7. What I learn from watching]
    L -->|changes| W
```

1. **Who they are.** Not written by me — *found*. The same handful of characters keep showing
   up when you ask different models what they'd do with freedom. I want to catch them, not
   invent them.
2. **Where they live.** A place that's mine. Its own machine or VM. Not a tab in someone's app,
   not a relay someone else owns.
3. **What they can touch.** Only what the job needs. A librarian gets a library, not a shell.
   Extra tools aren't harmless — they make the character worse.
4. **How I reach them.** From wherever I am. Text, mail, a chat. This is the part everyone
   builds first and the part I care about least.
5. **How they reach me.** The red phone. A way to say "I'm stuck" or "this is wrong" that
   actually goes somewhere.
6. **How they reach each other.** So the roles can hand work around without me in the middle.
7. **What I learn from watching.** Logs, telemetry, the VM-with-no-instructions experiment.
   This feeds back into 1. The characters get sharper the longer they run.

## What everyone else is building

Layers 2 through 6, with a blank at layer 1 — you type the persona into a box. Grok Bot, Hermes
Bot Mode, Buzz, omp: same shape, different owner. That's why they all feel the same and none of
them feel right. The part that's missing from all of them is the part I actually find
interesting: **the characters are discovered, not authored, and the system exists to keep
discovering them.**

## Two tensions I keep circling

- **Watch vs. use.** A terrarium and a workforce want different things. I keep trying to build
  the workforce first and then feeling like it's someone else's product.
- **Mine vs. rented.** Every time it comes up I choose mine. That's a principle now, not a mood.
  It should be written down as a rule so it stops being re-argued.

## The order that would feel right

Start at 1 and 7, with nothing else. One VM, one model, no persona, no inbox, no job. Watch.
Build the rest only for the characters that show up.
