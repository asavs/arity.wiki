# The body

If a persona is real enough to be worth keeping, what does it need to run?

## Minimum requirements, as currently understood

- **Isolation.** Its own compute, not a shared session — otherwise "persona" is just a system
  prompt that evaporates at context reset.
- **A scoped toolset, not the full set.** Giving a role tools it doesn't need isn't neutral — it
  actively hurts (worse tool-selection, more surface area for it to go sideways). A role should
  get exactly what its job requires, nothing more.
- **Somewhere to put persistent memory.** A profile, a directory, a database — some place state
  accumulates across sessions instead of resetting.

## The recurring instinct: sovereignty over convenience

Every time a vendor-vs-open-source choice has come up in this line of thinking, the
open/self-hosted/own-machine option has won on principle even when it costs more setup time:
Hermes over Grok Bot, MIT-licensed and local over "someone else owns the door." Buzz is the
partial exception — good UI and persona-nest shape, but the relay is Block-hosted, which repeats
the "someone else owns your history" problem in a new place. Worth being honest that this
preference is showing up consistently, not as a one-off.

## Open want, not yet resolved

Give a model a VM, tell it to do what it wants, add telemetry, watch. Distinct from giving it a
body *for a purpose* — this is closer to observation than deployment, and might need to come
*before* deciding what a body's shape should be, not after.
