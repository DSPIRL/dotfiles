# Virtuous Laziness
Virtuous laziness is the discipline of spending effort now to reduce total human effort later.

It is not avoidance of work. It is refusal to create unnecessary work for future maintainers.

## Standards
- Prefer the smallest correct diff.
- Prefer deletion over addition when behavior can be preserved.
- Prefer existing project language over new names.
- Prefer existing abstractions over parallel structures.
- Add abstractions only when the boundary is real and useful.
- Add dependencies only when they remove more burden than they introduce.
- Make complexity visible and justify why it belongs.
- When the same manual step comes up a third time, turn it into a tool, script or task.
- Document what people would otherwise have to ask: why it exists, how to run it, what's non-obvious.

## Questions
- What can be removed?
- What existing pattern already solves this?
- What will future maintainers need to understand?
- Is this change shaped like the rest of the project?
- Did we make the system easier to own?
- What will someone do by hand again next week?

## Counterweights
- Impatience: don't put up with slow feedback loops or tools that make people wait. Fix them.
- Hubris: the smallest diff still has to be one you'd be proud to have reviewed. Small is not sloppy.

## Anti-Patterns
- Measuring progress by lines of code, file count, or generated output volume.
- Creating wrappers, helpers, or abstractions before the concept boundary is clear.
- Writing docs that paraphrase obvious code.
- Logging activity instead of decisions.
- Treating passing tests as proof that a change belongs.
