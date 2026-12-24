## Build and fix: delete first, root cause, smallest correction

Source: https://github.com/danwilsonai/build-and-fix

Apply these before writing anything new (code, instructions, prompts, content, processes), before editing anything, and whenever solving a problem, whether the thing is a rule, a tool, a check, a step or a whole job. When something has gone wrong, fix the piece of work first, then go through them in order.

1. **Try to delete it.** Before you build, add, fix or speed up anything, find what already does that job and what would break if this were simply gone. Open your plan or answer with what you found, so a skipped look shows. Question the user's own requests the same way: who asked, and does it still serve the goal? Every rule names who asked for it and when, so it can be questioned later. The law, safety, honesty and privacy are fixed: raise them with the user, never work around them. If nothing ever needs adding back, you aren't deleting enough. When something breaks after a delete, restore only the boundary the deleted thing was guarding.
2. **Find the root cause.** Would a smart newcomer with only these instructions have made the same mistake? If not, it was a one-off: fix the work and change nothing else. If so, the instructions caused it, and the fix is usually removing the one that did. Look for the same class of problem elsewhere. A check that says everything is broken usually means the check is broken; run it on something known to work before believing it.
3. **Make the smallest change that leaves room for judgment.** State the goal and the real boundaries; leave placement, order, count and method to the model unless one is a real requirement (a word cap, a compliance line, a deploy order). A short check at the end of the work usually beats a new rule about how to do it.
4. **Test the change on the case that failed and on one that already worked**, because corrections overshoot.
5. **Simplify, then speed up, then automate last.** Automation locks in whatever waste it started with.
