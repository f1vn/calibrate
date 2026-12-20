# Mode: flow

`/calibrate flow [task, for example sign-up, checkout, onboarding, cancel subscription]`: walk a whole task screen by screen, find the friction and the manipulation, and propose a shorter, honest version.

## 1. Map the flow as it is

Trace the task through the code or the screens you were given, from the entry point to done. For each step write one row:

```
| # | Screen | What the user must do | Inputs | Decisions | Waits | Exits (Back, cancel, error) |
```

Count steps, typed fields, decisions and waits. Mark where the user can lose their place.

## 2. Check every step

**Friction**
- Account or sign-up required before value (FI-20, OB-07).
- Fields the task does not need (FI-09); every typed character is expensive on a phone (FI-11); autofill and the right keyboard (FI-17, FI-06).
- Things people must remember from an earlier screen instead of seeing them (CG-01, CG-07); information split across screens that should be together (CG-06).
- Large choice sets with no sorting, filtering, grouping or sensible default (CG-05, CG-13).
- Waits without feedback (PF-08); progress that does not show where the user is.
- Tutorials or walkthroughs in the way of the task (NG-17, OB-01, OB-02).
- Permission prompts out of context or at launch (NG-16, NT-08, TP-03).
- Back, interruption and error paths: does the user keep their input and place? (NG-09, CG-14).

**Manipulation** (check each step against the DP entries)
- Pre-selected opt-ins, add-ons or consent (DP-08).
- Hidden price, period, trial length or renewal terms before the commit tap (DP-07).
- "Yes" and "no" given unequal weight (DP-12), shaming decline text (DP-13), fake urgency or scarcity (DP-14).
- Decline or cancel taking more steps than accept or sign-up (DP-04, DP-16).
- Asking again after a "no" (DP-18).

**The ending**
- The last step and the worst moment matter most for how the flow is remembered (CG-08). Make the confirmation clear and the hardest step as easy as possible.

## 3. Propose the better flow

Rewrite the flow as a new table with fewer steps. For every removed or changed step give the reason and the ID. Mark each change as one of:

- **Evidence:** the change follows a graded entry.
- **Platform:** the change follows Apple or Material.
- **Product decision:** removing it changes what the business collects or offers. Do not make this change in code; ask.

Never propose a manipulation to raise a metric. If the user asks for one, say what the DP entries found, including the long-run cost (DP-06), and offer the honest alternative.

## 4. Implement, if asked

Only after the user agrees to the proposed flow. Then use `fix` and `harden` on each changed screen.

## Report

```
CALIBRATE // FLOW: <task>
Now:      <n> steps · <n> typed fields · <n> decisions · <n> waits
Proposed: <n> steps · <n> typed fields · <n> decisions · <n> waits
Biggest problems
1. <problem> (step <#>) · <ID>, grade <X>
Manipulation found: <none, or list with DP IDs>
Product decisions needed: <list>
```
