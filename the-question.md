# The question

Do models have real, distillable preferences for certain kinds of work — not just capability
differences, but something more like taste or role-affinity? Or is this pattern-matching a human
tendency to anthropomorphize onto outputs that are actually just conditioned on the prompt?

## What points toward "real"

- Qualitative reports converge oddly often: Opus tends toward archivist/librarian behavior (would
  add a `lineage.md` to every file given the chance) when nobody's asked for meticulousness.
- Asking many different models the same open-ended "what would you do" question repeatedly seems
  to produce a small, recurring set of archetypes rather than noise — provisionally, something
  like creator / maintainer / destroyer.
- People (Janus, Andy Ayrey, others) have independently converged on similar observations and
  tried to channel rather than suppress it.

## What points toward "projection"

- Small local models (the qwen-on-GPU introspection run) mostly just defaulted to "be helpful,"
  which could mean either the effect needs scale, or that "helpful" *is* the whole story and
  everything else is us reading tea leaves.
- Nobody has actually measured this — doctrine like "Opus is good at judgment, Gemini is
  eyes/ears" is asserted from experience, not from a controlled comparison.

## What would settle it

Not yet decided. Candidates: repeated open-ended prompting across many models, logged
systematically instead of anecdotally; giving a model an unsupervised VM and watching, with
telemetry, what it actually does absent a leading question.
