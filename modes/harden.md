# Mode: harden

`/calibrate harden [screen, component, flow]`: make the screen survive real conditions. Most screens are built for one happy state; people meet all the others.

## The states to check

For each, find whether the code handles it, and what the user sees. Build what is missing.

| State | What good looks like | Evidence |
|---|---|---|
| **Loading, short (under ~1 s)** | No spinner or skeleton; show the content when it arrives, without layout shift | PF-01, PF-17 |
| **Loading, several seconds** | A progress indicator in one consistent place; determinate when the length is known, never stalling near the end | PF-08, PF-09, PF-23 |
| **Loading, long or unbounded** | Explain what is happening, let people leave and come back | PF-11 |
| **Empty, first use** | Say why it is empty and give one direct action; never show "no items" before loading has finished | OB-15, OB-16 |
| **Empty, no results** | Recovery paths (clear filters, broaden, related items), not search tips | OB-16, CG-05 |
| **Error** | Plain words, what happened, what to do, a retry; next to the field for form errors | FI-08, RT-21, OB-16 |
| **Offline or slow network** | Keep what is already loaded, say it is offline, queue or block writes clearly | CG-14 |
| **Interrupted** | Return people exactly where they were, with input kept, after a call, app switch or process death | CG-14 |
| **Permission denied** | A working denied state designed first; explain how to enable later, never nag | TP-04, TP-05, DP-18 |
| **Long and translated text** | Labels wrap or truncate safely; the important words come first | RT-10 |
| **Largest text size** | Nothing clips, overlaps or disappears at 200% and at the largest accessibility size; controls stay reachable | AX-06, RT-19 |
| **Display settings** | Reduce Motion, Increase Contrast, Bold Text, Dark Mode all work | AX-13, AX-22, RT-15 |
| **Session timeout** | Warn before it, allow extension, keep the user's input | AX-12 |
| **Double tap and repeat submit** | The action runs once; the button shows it is working | PF-04 |
| **Destructive action** | Undo for common deletions, a confirmation only for rare irreversible ones | NG-22 |

## Procedure

1. List the states that apply to this screen. Skip ones that cannot happen and say why.
2. For each, read the code path. Mark it **handled**, **partly handled** or **missing**. Do not guess: if you cannot find the code path, say so.
3. Build the missing and partial states, smallest first. Reuse the app's existing components for loaders, empty states and errors; add a shared one only when two or more screens need it.
4. Write the copy for each new state yourself, plain and specific (RT-09, RT-20, RT-21), and flag any copy that makes a promise the product must keep.
5. Where you can, add a way to trigger each state (a story, a preview, a test, a debug flag), so the state can be seen without breaking the network.
6. Run type check, lint and tests.

## Report

```
CALIBRATE // HARDEN
| State | Before | After | Evidence |
|---|---|---|---|
| Empty, first use | missing | built: <component> (<file>) | OB-15 |
…
Could not check: <states that need a device, a real network or a screen reader>
```
