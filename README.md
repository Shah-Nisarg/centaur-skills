<img src=".claude-plugin/icon.png" width="128" alt="Two lines, one orange and one dark blue, winding around each other towards a shared centre">

# Centaur

**You direct. AI builds.**

AI has made building fast, which also makes it fast to build the wrong thing. Centaur is a plugin for anyone who builds with AI: engineers, architects, teachers, film makers. It helps you find out what you really need, and make the decisions that matter consciously, while they are still cheap to change.

The name comes from chess, where a human and an engine playing as one team are called a centaur. You are the head and Claude is the legs.

## The skill: let-me-direct

Start a piece of work with the let-me-direct command and describe what you want. You can add how much time and energy you have. Claude then:

1. Starts at once, and says in a sentence what it thinks you really need.
2. Shows you small prototypes to pick from, mix or reject, in place of a list of questions. The more its guesses match yours, the longer it works between looks.
3. Gets on with everything that is easy to undo.
4. Slows down for the decisions that are hard to undo, so that a tired yes does not settle one by accident.
5. Draws a small picture when the decision has a shape, such as a timeline or a branching rule.
6. Gets curious when a choice surprises it, or asks what happens in one ordinary case you may not have pictured.
7. Keeps building when you have gone to bed, with the result switched off and a note on how to try it, turn it on or throw it away.
8. For longer work, keeps a call sheet you can open: your calls, its calls, what is settled and what is next.
9. Records the big decisions, with a trigger for reopening any that were a compromise.

You choose how involved to be, and you can change it at any time:

- **Hands-on:** you decide at every level.
- **Steering:** you make the few calls that matter.
- **Passenger:** Claude decides and walks you through it afterwards.
- **Fire-and-forget:** you only want the result, and there is a check that proves it.

## Install

In Claude Code:

```
/plugin install centaur --marketplace Shah-Nisarg/centaur-skills
```

Then start with `/centaur:let-me-direct` and say what you want, as roughly as you like. This is an early version, tested so far only with made-up users.

## Privacy

This plugin is only written instructions. It runs no code, has no server and collects nothing.
