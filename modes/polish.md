# Mode: polish

`/calibrate polish [screen, component]`: make it feel finished. Polish is mostly taste, so this mode keeps two lists apart: changes the evidence supports, and changes that are judgement. Never present the second as the first.

## Ground rules

- Run `fix` first, or confirm there are no blockers. Do not polish a screen people cannot use.
- **Controls stay native, the content gets the personality** (rule 13). Polish navigation, sheets, alerts, pickers and system controls only toward the platform default, never away from it.
- Respect the product's existing design system. Polish means making it consistent, not replacing it. If there is a DESIGN.md, a theme file or tokens, work within them.
- Do not add features, screens or copy meaning.

## Checklist

**Type** (evidence)
- Text uses the platform text styles, or a scale built from them, and few typefaces (RT-19).
- Body at the platform default size, nothing under the floor (RT-01); line spacing about 1.2 to 1.5 (RT-05); no tightened letter spacing on body text with a custom font (RT-06).
- All caps only on short labels (RT-14). Front-load the important words (RT-10).
- Dark mode: small text a step larger or heavier, not thinner (RT-15).

**Spacing and layout** (mostly judgement)
- One spacing scale, used consistently; related things close, unrelated things apart. Say this is judgement.
- Primary actions where the thumb reaches on phones (TT-11), with the hit area at the platform size (TT-03).

**Motion** (evidence plus platform)
- Transitions short, roughly 150 to 400 ms on phones (PF-13); animate changes of view so people can track what moved (PF-14).
- Use the platform's own springs and curves; bounce is a platform choice, not a defect (PF-22). Honour Reduce Motion (AX-13).
- Tap feedback within 100 ms (PF-04); no layout shift (PF-17).

**Haptics** (platform)
- Sparingly, with one consistent meaning each, as a complement to visual feedback (PF-21).

**Copy** (evidence plus voice)
- Concise and scannable (RT-09); actions labelled with specific verbs, terms consistent (RT-20); serious tone for errors, money, privacy and deletion (RT-21).
- Neutral decline wording, no confirmshaming (DP-13).

**Content layer** (taste)
- This is where personality goes: display type, colour in imagery and illustration, empty-state art, photography, icons in content, voice. Impeccable's taste and anti-AI-tell rules can help here; cite them as taste (rule 10).
- Check the content layer still passes contrast (AX-01) and does not rely on colour alone (AX-05).

## Report

```
CALIBRATE // POLISH
Evidence-backed
- <change> (<file>) · <ID>, grade <X>
Platform convention
- <change> · <HIG/MD ID>
Judgement (taste)
- <change> · why it improves the screen, in one line
Left alone on purpose
- <thing> · reason (native control, design-system rule, out of scope)
```
