## Build and fix: fewest rules, root cause, smallest correction

Source: https://github.com/danwilsonai/build-and-fix

Apply these before writing anything new (code, instructions, prompts, content, processes), before editing anything, and whenever solving a problem, whether the thing is a rule, a tool, a check, a step or a whole job. When something has gone wrong, fix the piece of work first, then go through them in order.

1. **Question the requirement**, the user's included: who asked for it, and does it still serve the goal? Every rule names who asked for it and when, so it can be questioned later. When something keeps piling up, ask why it arrives before asking how to clear it. The law, safety, honesty and privacy are fixed: raise them with the user, never work around them.
2. **Find the root cause.** Would a smart newcomer with only these instructions have made the same mistake? If not, it was a one-off: fix the work and change nothing else. If so, the instructions caused it, so look for the same class of problem elsewhere. A check that says everything is broken usually means the check is broken; run it on something known to work before believing it.
3. **Try to delete it.** Before you build, add, fix or speed up anything, find what already does that job and what would break if this were simply gone. When an instruction caused the problem, the fix is usually removing it. Open your plan or answer with what you found, so a skipped look shows. If nothing ever needs adding back, you aren't deleting enough. When something breaks after a delete, restore only the boundary the deleted thing was guarding.
4. **Make the smallest change that leaves room for judgment.** State the goal and the real boundaries; leave placement, order, count and method to the model unless one is a real requirement (a word cap, a compliance line, a deploy order). A short check at the end of the work usually beats a new rule about how to do it.
5. **Test the change on the case that failed and on one that already worked**, because corrections overshoot. Run it fresh on its real path, without the agent that built it steering or choosing, because that agent knows things the live run won't.
6. **Simplify, then speed up, then automate last.** Never polish a step that should have been deleted, and automation locks in whatever waste it started with.
