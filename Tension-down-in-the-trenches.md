## source control decisions in the trenches


### commit granularity:

when: 
"this change is not quite complete without a few more edits"
vs
"this much should be checkpointed before further changes are made"

do I:
- commit now?
- commit later?


### topic creep

- found problem A.
- found the likely cause is the activation of bugs 1, 2 and 3.
- to verify, made changes to fix 1, 2 and 3.

do I:
- commit fixes for bugs 1, 2 and 3 separately?
- commit a fix for problem A?

