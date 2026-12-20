# Material Design guidance: components C (input, selection and lists)

Paraphrased extraction of every phone-, tablet- and foldable-relevant guideline, do/don't caption and design-relevant number, with Google's stated reason, from 10 Material 3 component pages (text fields, chips, checkbox, radio button, switch, sliders, date pickers, time pickers, scroll fields, lists). Source is the m3.material.io content version 2026-12-17_12-20-16, downloaded 2026-12-19, read from local text copies. Every page's Accessibility tab is included in full. Keyboard-navigation tables are kept because they apply to phones and tablets used with hardware keyboards or switch access. Each entry is compared with the forms evidence (FI-), the other graded evidence files, the Apple HIG layer (HIG-) and the Impeccable layer (IMP-).

## Text fields (`components/text-fields`)
Source: https://m3.material.io/components/text-fields

### Overview
- **MD-text-fields-01** Make a text field's state (empty, filled, in error) visible at a glance. **Why:** none stated. **Kind:** usability **Evidence:** AX-05 related (an error state needs more than colour; see MD-text-fields-19)
- **MD-text-fields-02** Keep labels and error messages short and actionable. **Why:** none stated. **Kind:** usability **Evidence:** FI-08 agrees (specific error that names the fix); RT-09 agrees (concise copy) **vs Impeccable:** IMP-clarify-18 agrees (say what needs attention and how to fix it)

### Specs
- **MD-text-fields-03** Use the expressive text field style (fully rounded, no active indicator line) for new designs; baseline filled and outlined fields remain supported but lack the current shape. **Why:** none stated beyond "updated visual style and shape". **Kind:** aesthetic **Values:** expressive corner radius 16dp (baseline 4dp)
- **MD-text-fields-04** Inner left and right padding is 16dp (baseline 12dp); supporting text is inset 16dp (baseline 12dp), sits 2dp below the field (baseline 4dp) and is 12dp tall (baseline 16dp). **Why:** none stated. **Kind:** aesthetic **Values:** 16dp / 12dp padding; 2dp / 4dp supporting-text gap; 12dp / 16dp supporting-text height
- **MD-text-fields-05** To group related fields, reduce the corner radius on the joined edges and the spacing between them (connected fields). **Why:** none stated here (see MD-text-fields-27). **Kind:** aesthetic

### Usage
- **MD-text-fields-06** Use a text field for typed input in a UI, such as contact or payment details. **Why:** none stated. **Kind:** none **vs Apple:** HIG-text-fields-01 agrees (text field for small amounts of text)
- **MD-text-fields-07** Let text fields span the full width only in compact windows; in large and extra-large windows use multiple panes to shorten them. **Why:** none stated here; the adaptive section says full width "impacts readability" (MD-text-fields-24). **Kind:** usability **Evidence:** FI-02 agrees (full width for the input on phones in portrait) **vs Impeccable:** IMP-adapt-07 agrees (full-width components on mobile)
- **MD-text-fields-08** Use filled text fields by default and outlined ones only when a filled field would have low contrast with its background; do not use a filled field on a surface too close to the container colour. **Why:** An outlined field gives sharper contrast where the fill would blend in. **Kind:** accessibility **Evidence:** AX-01 related (3:1 for UI component boundaries); FI-04 related (Google's own field-shape study, reported second-hand there, favoured enclosed boxes over a bottom line)
- **MD-text-fields-09** Use one text-field variant per form; do not mix filled and outlined fields on the same page. **Why:** none stated. **Kind:** aesthetic

### Layout
- **MD-text-fields-10** Choose the input layout by expected length: single-line (scrolls sideways; not for long responses), multi-line (grows vertically as text is entered, keeping the initial layout compact) or fixed-height (keeps a tall box and scrolls inside; on web, preferred over multi-line to encourage longer answers). **Why:** Multi-line keeps the first layout compact while adapting; fixed height signals that a longer answer is wanted. **Kind:** usability **vs Apple:** HIG-text-fields-01 differs (Apple sends larger amounts of text to a separate text view)
- **MD-text-fields-11** Leave at least 20dp between standard text fields, kept consistent. **Why:** The space holds error messages and supporting text "without shifting surrounding content". **Kind:** usability **Values:** 20dp minimum **Evidence:** PF-17 agrees (prevent layout shift); FI-04 agrees (reserve space for an error message below the field) **vs Apple:** HIG-text-fields-05 agrees (even, sufficient spacing; Apple's reason is tying labels to fields)

### Label text
- **MD-text-fields-12** Every text field needs label text saying what is requested; the label must always be visible, align with the input text, be short and clear, sit vertically centred when empty and move to the top of the container when the field is focused or filled. **Why:** People need to know what information is requested. **Kind:** usability **Evidence:** FI-01 agrees (persistent visible label, never placeholder-only); FI-04 conflicts in part (this is the floating-label pattern, graded D as unproven against a static label above the field); FI-02 differs (FI-02 puts the label above the field on phones; Material puts it inside and floats it) **vs Apple:** HIG-text-fields-02 differs (Apple requires only placeholder text and makes a label optional; Material requires a label) **vs Impeccable:** IMP-clarify-14 agrees (persistent labels)
- **MD-text-fields-13** Do not truncate label text and do not let it wrap to a second line; keep it short so it fits. **Why:** none stated beyond keeping the label "fully visible". **Kind:** usability **Evidence:** AX-06 conflicts in part (at 200% text size a one-line, untruncated label may be impossible; the page gives no large-text behaviour) **vs Apple:** HIG-typography-29 conflicts in part (Apple lets a label use as many lines as needed to avoid truncation; Material forbids wrapping a field label)

### Required fields
- **MD-text-fields-14** Identify required fields clearly, by one of: a note saying all fields are required or optional; "Required" or "Optional" as supporting text; or an asterisk on required fields with an explanation of the asterisk, ideally in the same colour. When most fields are required, mark the optional ones with supporting text. **Why:** none stated. **Kind:** usability **Evidence:** FI-18 conflicts (FI-18, grade B, asks for both required and optional fields to be marked; Material allows marking only one kind, which Baymard linked to validation errors) **vs Apple:** HIG-entering-data-11 differs (Apple signals required data by disabling Continue) **vs Impeccable:** IMP-clarify-17 agrees (consistent treatment); IMP-audit-11 agrees (flag missing required indicators)

### Prefix, suffix, supporting text and counters
- **MD-text-fields-15** Use prefix and suffix text to show what kind of value is needed and its limits (currency symbol before, unit or maximum such as "/100" after, or a fixed email domain after); input may be right-aligned when a suffix is used. **Why:** They show entry limits and the kind of information required. **Kind:** usability **Evidence:** FI-08 agrees (state format before input)
- **MD-text-fields-16** Keep supporting text to one line where possible (it may wrap) and always visible. **Why:** none stated. **Kind:** usability **Evidence:** FI-08 agrees (persistent helper text); FI-01 agrees (hints should not disappear)
- **MD-text-fields-17** Show a character or word counter when a field has a length limit, at the trailing edge opposite the supporting text. **Why:** none stated. **Kind:** usability **Evidence:** FI-08 agrees (state constraints before input) **vs Impeccable:** IMP-harden-33 agrees (visible constraint hints)
- **MD-text-fields-18** Mark a read-only field (pre-filled, not editable) with supporting text. **Why:** none stated. **Kind:** usability

### Errors
- **MD-text-fields-19** When a field is invalid, replace its supporting text with error text, do not add the error beside the supporting text. **Why:** Replacing keeps the layout height so content is not pushed down. **Kind:** usability **Evidence:** PF-17 agrees (no layout shift); FI-08 agrees (error directly below the field) but note the helper hint is hidden while the error shows, a failure NN/g lists in FI-01
- **MD-text-fields-20** Make the error text say how to fix the problem; if several errors are possible in one field, describe the fix for the most likely one. **Why:** none stated. **Kind:** usability **Evidence:** FI-08 agrees **vs Apple:** HIG-writing-31 agrees (say what to do) **vs Impeccable:** IMP-rubric-80 agrees (name the specific problem)
- **MD-text-fields-21** Longer errors may wrap to more lines only if spacing between fields adjusts automatically; avoid very long errors (caution). **Why:** none stated. **Kind:** usability
- **MD-text-fields-22** Add an error icon in the error state as a second indicator. **Why:** It provides an additional indicator beyond colour and text. **Kind:** accessibility **Evidence:** AX-05 agrees (not colour alone); FI-08 agrees (colour plus icon plus text) **vs Apple:** HIG-accessibility-15 agrees

### Icons and images
- **MD-text-fields-23** Nested elements may include icon buttons (date picker, microphone), success and error icons, a clear button (built in by default), a voice-input microphone, a dropdown arrow for a nested menu, and an image (such as a card logo) 24dp tall; both the nested button and the field must meet minimum tap targets. **Why:** The 24dp image height leaves proper top and bottom padding; the dropdown arrow and microphone signal a menu or voice input. **Kind:** usability **Values:** image height 24dp; minimum target 48dp (from the other pages in this file) **Evidence:** TT-03 agrees (48dp) **vs Apple:** HIG-text-fields-13 agrees (clear button), HIG-text-fields-14 agrees (leading image for purpose, trailing for extra functions)

### Adaptive design
- **MD-text-fields-24** At expanded, large and extra-large widths do not let fields span the full window; constrain them with columns, panes, containers or flexible margins, or place them beside other elements. At compact widths full width is fine. **Why:** Full-width fields on wide screens impair readability. **Kind:** usability **Evidence:** FI-05 related (do not stretch phone forms onto tablets untested) **vs Impeccable:** IMP-adapt-28 differs (multi-column forms on tablets; Material only asks to bound width)
- **MD-text-fields-25** In right-to-left languages mirror the whole field (input direction and icon placement), but mirror icon glyphs only where the bidirectionality guidance says so. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-01 agrees (reverse the interface to match reading direction)

### Connected text fields
- **MD-text-fields-26** Connected (grouped) fields are a per-use customisation, not built into the component. **Why:** System behaviour. **Kind:** system-behaviour
- **MD-text-fields-27** Group at most three related fields; for more options use dropdown fields; do not connect five. **Why:** Grouping a small number of related fields makes content easier to digest. **Kind:** usability **Values:** maximum 3 fields **Evidence:** FI-05 agrees in direction (only parts of one logical value share a group)
- **MD-text-fields-28** Do not merge error text across connected fields: show it under the affected field, push the next field down, and reconnect once fixed. **Why:** none stated. **Kind:** usability **Evidence:** FI-08 agrees (error next to its field)
- **MD-text-fields-29** Error text on connected fields must be one line; if it may wrap, use standard (unconnected) fields. **Why:** none stated. **Kind:** usability **Values:** one line

### Accessibility
- **MD-text-fields-30** Assistive-technology users must be able to reach and activate a field, enter text, hear and understand its supporting text and errors, and reach and use any interactive icons. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-text-fields-31** Show the active state with a caret and a cancel (clear) icon appearing and the label moving up to the container edge. **Why:** none stated. **Kind:** usability
- **MD-text-fields-32** Label and input text need at least 4.5:1 contrast with the background and container; icons need at least 3:1 (the page writes the ratio as "4:5:1", a typo). **Why:** none stated beyond "Material's minimum contrast". **Kind:** accessibility **Values:** 4.5:1 text; 3:1 icons **Evidence:** AX-01 agrees **vs Apple:** HIG-accessibility-11 agrees **vs Impeccable:** IMP-floor-05 agrees
- **MD-text-fields-33** Tab focus lands on a leading icon button if present, then the field; disabled fields are skipped. **Why:** none stated. **Kind:** accessibility **vs Apple:** HIG-text-fields-07 agrees (logical focus sequence)
- **MD-text-fields-34** Use the field's label text as its accessibility label, with the role Input field. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees (accessible names)
- **MD-text-fields-35** Label icon buttons by their action ("Show password", "Hide password") with role Button; label non-button icons by the status they show ("Error"). **Why:** The label clarifies function while the role gives component type. **Kind:** accessibility **Evidence:** AX-04 agrees; FI-13 agrees (show/hide password control with an accessible name)
- **MD-text-fields-36** Expose supporting text as a separate description (like aria-describedby); as a fallback, include it in the main label. **Why:** none stated. **Kind:** accessibility **vs Impeccable:** IMP-harden-33 agrees (hint linked to the input)
- **MD-text-fields-37** In an error state the error message replaces the supporting text and uses the Alert role. **Why:** none stated. **Kind:** accessibility
- **MD-text-fields-38** Give a character counter an accessibility label stating characters entered and the total allowed ("148 of 200 characters entered"). **Why:** It tells people how many characters they can enter. **Kind:** accessibility
- **MD-text-fields-39** If the visible label includes an asterisk for a required field, include it in the accessibility label too. **Why:** none stated. **Kind:** accessibility **Evidence:** FI-18 related

## Chips (`components/chips`)
Source: https://m3.material.io/components/chips

### Overview and specs
- **MD-chips-01** Use chips to take input or filter content; in the expressive style use only filter and input chips, and replace assist and suggestion chips with extra-small (XS) buttons. **Why:** Assist and suggestion chips have a single action that a button covers; filter and input chips are multi-action and cannot be replaced by buttons. **Kind:** usability
- **MD-chips-02** Expressive chip shape: 12dp corners when unselected, fully rounded when selected; people (avatar) chips are fully rounded in both states. **Why:** none stated. **Kind:** aesthetic **Values:** 12dp unselected; full rounding selected (baseline 8dp)
- **MD-chips-03** Expressive padding between elements and beside icons is 4dp (baseline 8dp). **Why:** none stated. **Kind:** aesthetic **Values:** 4dp expressive; 8dp baseline
- **MD-chips-04** The chip outline was softened from the outline to the outline-variant colour role (Aug 2024). **Why:** To improve visual hierarchy between chips and buttons. **Kind:** aesthetic **Evidence:** AX-01 related (see MD-chips-42, which asks for the darker outline role to reach 3:1)
- **MD-chips-05** Each action in a multi-action chip needs a target of at least 48x48dp: on a filter chip the leading part selects and the trailing part opens a menu of more filter options; on an input chip the leading part selects (ready to edit or move) and the trailing Remove icon deletes. **Why:** none stated beyond target size. **Kind:** accessibility **Values:** 48x48dp per action **Evidence:** TT-03 agrees
- **MD-chips-06** Baseline assist and suggestion chips are 32dp tall with 8dp corners, 18dp icons, 16dp side padding without an icon and 8dp with one, and 8dp between elements. **Why:** none stated. **Kind:** aesthetic **Values:** 32dp height; 18dp icon; 16dp / 8dp padding **Evidence:** TT-03 related (a 32dp visual needs a 48dp touch area)

### Usage
- **MD-chips-07** Use buttons for primary choices (starting or ending a task) and chips for secondary ones (refining results, extra options). **Why:** Chips help people do the current task "faster and easier". **Kind:** usability
- **MD-chips-08** Choose the chip by purpose and author: assist for actions, filter to filter, suggestion for product-generated content, input for person-generated content. **Why:** none stated. **Kind:** usability

### Filter chips
- **MD-chips-09** Use filter chips (tags or descriptive words) to filter a list or search results; they can replace button groups, multi-select button groups or checkboxes there. A leading checkmark can clarify selection. **Why:** The checkmark clarifies that the chip is selected. **Kind:** usability **Evidence:** AX-05 agrees (checkmark is a non-colour selection cue) **vs Apple:** HIG-search-fields-06 differs (iOS uses a scope bar for search categories)
- **MD-chips-10** Label filter chips with nouns naming the category to include; avoid negative phrasing such as "Exclude images". **Why:** none stated. **Kind:** usability **vs Apple:** HIG-segmented-controls-09 agrees (noun labels for segment choices)
- **MD-chips-11** Tapping selects or deselects a chip; several can be selected; suggestions may change as filters are selected. **Why:** none stated. **Kind:** system-behaviour
- **MD-chips-12** Do not mix set behaviours: every chip set on a page is either single-select or multi-select. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-segmented-controls-04 agrees in spirit (one kind of behaviour per control)
- **MD-chips-13** A filter chip combined with a menu opens a short list of options; in compact windows make the whole chip open the menu (caution). **Why:** Otherwise the target area is "likely too small to be accessible". **Kind:** accessibility **Evidence:** TT-05 agrees (enlarge the hit area)
- **MD-chips-14** Filter chips can sit under a search field, and many filter chips can be organised in a side sheet. **Why:** none stated. **Kind:** usability
- **MD-chips-15** Use filter chips only to offer several options; do not show a single filter chip. **Why:** none stated. **Kind:** usability

### Input chips
- **MD-chips-16** Pair input chips with text or search fields and convert what the person types (such as email addresses) into chips. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-search-fields-08 agrees (tokens show a term can be selected and edited as one item)
- **MD-chips-17** Make input chips editable when selected. **Why:** none stated. **Kind:** usability
- **MD-chips-18** With the cursor just after a chip, Backspace first selects the whole chip and a second Backspace deletes it. **Why:** none stated. **Kind:** system-behaviour
- **MD-chips-19** Allow several input chips in one field and let them be reordered or moved to other fields (To to Cc). **Why:** It makes adding, rearranging and removing contacts easy. **Kind:** usability
- **MD-chips-20** Input chips may expand to show more detail or options using a container-transform transition. **Why:** none stated. **Kind:** usability
- **MD-chips-21** Input chips can act as custom filters. **Why:** They are a more flexible way to filter search results than filter chips. **Kind:** usability

### Trailing and leading elements
- **MD-chips-22** The trailing icon is required on input chips and must remove the chip; on filter chips it is optional and opens a menu or removes the chip. **Why:** none stated. **Kind:** expectation
- **MD-chips-23** Give trailing icons a 48x48dp target that does not interfere with the chip's main action (select, edit, drag); make multi-action chips at least 88dp wide. **Why:** 88dp keeps both 48dp targets usable while leaving room for other chips. **Kind:** accessibility **Values:** 48x48dp; 88dp minimum width **Evidence:** TT-03 agrees; TT-05 agrees (hit area first)
- **MD-chips-24** Leading elements may be an icon, logo or circular image; circular images are 24dp, icons 18dp; use a system icon to signal the chip's category. **Why:** The icon helps identify the category. **Kind:** usability **Values:** 24dp image; 18dp icon

### Elevation
- **MD-chips-25** Use the elevated chip style only over images or dynamic backgrounds; on a plain page use the outlined style, and do not elevate chips sitting directly on the page. **Why:** Elevation adds separation on busy backgrounds. **Kind:** aesthetic
- **MD-chips-26** Do not use elevation to show a pressed chip; use the ripple. **Why:** none stated. **Kind:** expectation

### Label text
- **MD-chips-27** Keep chip labels to 20 characters or fewer and drop articles and other grammar ("Fastest route", not "Find the fastest route"). **Why:** Chips often scroll horizontally, so short labels "avoid fatigue" and save space. **Kind:** usability **Values:** 20 characters maximum **Evidence:** RT-09 agrees (concise); RT-10 agrees (front-load words likely to truncate)

### Placement
- **MD-chips-28** Keep an 8dp gap between chips and keep 48x48dp targets. **Why:** none stated. **Kind:** accessibility **Values:** 8dp gap; 48x48dp **Evidence:** TT-03 agrees; TT-05 related (gaps less proven than larger hit areas)
- **MD-chips-29** Use chips in sets; scroll a set horizontally when space is tight, otherwise wrap to the next line; truncate a chip when its full label cannot fit. **Why:** none stated. **Kind:** usability **Evidence:** NG-11 related (horizontally scrolled content is low-visibility); see MD-chips-35
- **MD-chips-30** In a text field, overflowing chips behave like text: an unfocused field shows the start of the input, and tapping moves to the end with cursor and keyboard active. **Why:** none stated. **Kind:** expectation
- **MD-chips-31** The trailing icon always sits at the end side: right in LTR, left in RTL languages. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-right-to-left-01 agrees

### Assist and suggestion chips (baseline)
- **MD-chips-32** Assist chips stand for smart or automated contextual actions (possibly spanning apps), appear dynamically in context, start with a verb ("Add", "Get"), may show progress and confirmation, update their text when state changes ("Save" to "Saved"), and sit after primary content (below a card or at the bottom). **Why:** They act as though the person asked an assistant to do the task. **Kind:** usability **Evidence:** RT-20 agrees (specific verb labels)
- **MD-chips-33** Suggestion chips offer dynamically generated options (quick replies, search refinements); write them as nouns or short phrases, ideally 20 characters or fewer. **Why:** They help narrow a person's intent. **Kind:** usability **Values:** 20 characters

### Accessibility
- **MD-chips-34** Chip label text needs at least 3:1 contrast with the background. **Why:** High contrast helps tell clustered chips apart. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 conflicts (chip labels are small text, which needs 4.5:1; 3:1 is for large text and non-text components) **vs Apple:** HIG-accessibility-11 conflicts (4.5:1 for text up to 17 pt) **vs Impeccable:** IMP-floor-05 conflicts (4.5:1 for body-size text)
- **MD-chips-35** When chips do not fit one row, give a way to show them all without scrolling: a leading "Show all" button that reflows the set and pushes content down, or a leading button that lists all categories in a menu so content below does not move. **Why:** none stated beyond avoiding scrolling; the menu method avoids shifting content. **Kind:** accessibility **Evidence:** NG-08 agrees (a visible control instead of a hidden scroll); PF-17 related (the menu method avoids shifting content)
- **MD-chips-36** Do not apply density to chips by default; offer a denser layout or theme as an opt-in, and keep the controls that turn density off at 48x48 CSS px or larger. **Why:** Density pushes targets below 48x48 CSS px. **Kind:** accessibility **Values:** 48x48 CSS px **Evidence:** TT-03 agrees
- **MD-chips-37** Keyboard: Tab moves to an enabled chip or chip set; Space or Enter activates, selects or deselects; Backspace or Delete removes a focused input chip; arrows move between chips. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-chips-38** Use the chip's label text as its accessibility label and label extra actions (Remove) separately. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees
- **MD-chips-39** Give chips the Button role, except single-select chips, which take the Radio button role. **Why:** none stated. **Kind:** accessibility
- **MD-chips-40** In single-select sets selecting a chip deselects the current one; in multi-select sets chips are focused and selected one at a time. **Why:** none stated. **Kind:** system-behaviour
- **MD-chips-41** Offer two ways to remove an input chip: focus and activate its trailing close icon, or press Delete. **Why:** none stated. **Kind:** accessibility
- **MD-chips-42** Show that chips are interactive with a second cue, by one of: a label before the group ("Select type"), page context ("Filter results"), the outline colour role instead of outline variant to reach 3:1, or an interactive label or leading icon ("Turn on lights"). **Why:** So people with low vision and cognitive disabilities can see the chips are interactive. **Kind:** accessibility **Values:** 3:1 outline **Evidence:** AX-01 agrees (3:1 for component boundaries); conflicts with Material's own softened default stroke (MD-chips-04)

## Checkbox (`components/checkbox`)
Source: https://m3.material.io/components/checkbox

### Overview and specs
- **MD-checkbox-01** Use checkboxes (not switches or radio buttons) when several options can be selected from a list; keep labels scannable; make selected items more prominent than unselected ones. **Why:** none stated in the overview. **Kind:** usability
- **MD-checkbox-02** Adjacent label text uses the on-surface colour and does not change with selection or interaction. **Why:** none stated. **Kind:** aesthetic
- **MD-checkbox-03** Checkbox container 18dp with 2dp corners, 18dp icon, 40dp state layer, 48dp target. **Why:** none stated. **Kind:** accessibility **Values:** 18dp box; 2dp corner; 40dp state layer; 48dp target **Evidence:** TT-03 agrees (48dp)

### Usage
- **MD-checkbox-04** Use checkboxes to select one or more options from a list, to present sub-selections, to group similar options, and, in a desktop environment, to turn an item on or off. **Why:** none stated. **Kind:** usability
- **MD-checkbox-05** For several related options in a list, use checkboxes, not switches. **Why:** Checkboxes signal that the items are related, group them visually and take less space than switches. **Kind:** usability **vs Apple:** HIG-lists-and-tables-03 differs (iOS marks chosen options in a list with a checkmark rather than a checkbox control)
- **MD-checkbox-06** Among the three selection controls: checkboxes for several related options, radio buttons for one option, switches for standalone or more verbose options such as settings. **Why:** none stated. **Kind:** usability

### Responsive layout and behaviour
- **MD-checkbox-07** At expanded widths, consider grouping checkboxes in a contained region such as a side sheet. **Why:** It groups related controls and actions. **Kind:** usability
- **MD-checkbox-08** Use parent-child checkboxes: checking the parent checks all children, unchecking it unchecks all, and a partial selection makes the parent indeterminate; checking an indeterminate parent checks every child. **Why:** It makes selecting many items more efficient. **Kind:** usability
- **MD-checkbox-09** A checkbox must show its selected state clearly and instantly; when it turns something on or off, the action takes effect immediately. **Why:** none stated. **Kind:** expectation **Evidence:** PF-04 agrees (fast feedback)

### Accessibility
- **MD-checkbox-10** Assistive-technology users must be able to reach a checkbox, toggle it and get feedback suited to their input type. **Why:** none stated. **Kind:** accessibility
- **MD-checkbox-11** Let people select an option by tapping either its text label or the checkbox. **Why:** none stated. **Kind:** accessibility **Evidence:** TT-05 agrees (larger hit area)
- **MD-checkbox-12** Each checkbox can be selected independently of the others in its group; the parent has three states (selected, unselected, indeterminate). **Why:** none stated. **Kind:** system-behaviour
- **MD-checkbox-13** Do not apply density by default; offer it as an opt-in and keep the controls that revert it at 48x48 CSS px or more. **Why:** Density pushes targets below the 48x48 CSS px best practice. **Kind:** accessibility **Values:** 48x48 CSS px **Evidence:** TT-03 agrees
- **MD-checkbox-14** The page's keyboard table is a copy of the chips table (Tab, Space or Enter, Backspace or Delete "removes input chip", arrows between chips); treat it as an error on the page, not checkbox guidance. **Why:** n/a. **Kind:** none
- **MD-checkbox-15** Link the visible text to the checkbox so a screen reader reads the text followed by the role; the accessibility label is normally the adjacent label text. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees

## Radio button (`components/radio-button`)
Source: https://m3.material.io/components/radio-button

### Overview and specs
- **MD-radio-button-01** Use radio buttons (not switches) when only one item can be chosen from a list; keep labels scannable; make the selected item more prominent. **Why:** none stated. **Kind:** usability
- **MD-radio-button-02** Adjacent label text uses the on-surface colour, unchanged by selection or interaction. **Why:** none stated. **Kind:** aesthetic
- **MD-radio-button-03** Radio icon 20dp, state layer 40dp, target 48dp. **Why:** none stated. **Kind:** accessibility **Values:** 20dp; 40dp; 48dp **Evidence:** TT-03 agrees

### Usage
- **MD-radio-button-04** Radio buttons are the recommended way to make a single choice from a list and to expose all available options; only one can be selected at a time. **Why:** none stated. **Kind:** usability **Evidence:** FI-15 agrees (show short option sets visibly)
- **MD-radio-button-05** Always pair radio buttons with clear inline labels. **Why:** none stated here (see MD-radio-button-10). **Kind:** usability
- **MD-radio-button-06** Do not nest radio buttons and do not use them for multiple selection. **Why:** none stated. **Kind:** expectation
- **MD-radio-button-07** Use radio buttons for five or fewer options; where screen space matters, consider a drop-down menu instead. **Why:** A drop-down saves space but costs extra taps and "cognitive effort". **Kind:** usability **Values:** 5 or fewer **Evidence:** FI-15 agrees (show 2-4 options; a menu is acceptable from about 5 to 10) **vs Apple:** HIG-pickers-02 differs (Apple suggests a pull-down button for a fairly short list); HIG-segmented-controls-05 agrees (about five on iPhone) **vs Impeccable:** IMP-rubric-11 differs (4 or fewer visible options, graded D)

### Anatomy and placement
- **MD-radio-button-08** Give every radio button its own adjacent label describing what it selects. **Why:** Because only one can be selected, each choice must be identifiable on its own. **Kind:** usability **Evidence:** AX-04 agrees
- **MD-radio-button-09** Stack radio buttons vertically and avoid horizontal radio lists (caution). **Why:** none stated. **Kind:** usability **Evidence:** FI-05 related (one item per row)
- **MD-radio-button-10** Always have one option pre-selected. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-entering-data-04 agrees (reasonable defaults) Note: the Accessibility tab allows a group to start with none selected (MD-radio-button-13), so the page is inconsistent.

### Behaviour
- **MD-radio-button-11** Selection succeeds when people tap either the radio icon or its label. **Why:** none stated. **Kind:** usability **Evidence:** TT-05 agrees (larger hit area)
- **MD-radio-button-12** Apply a radio selection immediately unless it is in a dialog or page that has to be saved. **Why:** none stated. **Kind:** expectation

### Accessibility
- **MD-radio-button-13** Selecting one radio button deselects the others; a group may start with one or none selected. **Why:** none stated. **Kind:** system-behaviour
- **MD-radio-button-14** Once a choice is made the group cannot be cleared, so provide a "Not applicable" or "No option" choice, or a separate "Clear selection" action, if people may need to opt out. **Why:** People need a way to undo their selection. **Kind:** usability
- **MD-radio-button-15** Let people select via the text label or the radio button. **Why:** none stated. **Kind:** accessibility
- **MD-radio-button-16** Do not apply density by default; make it opt-in and keep its controls at 48x48 CSS px or more. **Why:** Density pushes targets below Material's 48x48 CSS px. **Kind:** accessibility **Values:** 48x48 CSS px **Evidence:** TT-03 agrees
- **MD-radio-button-17** Keyboard: Tab enters the group on the selected option (or the first if none); Shift+Tab enters on the selected option (or the last); arrows move focus and selection, wrapping between first and last; Space selects the focused option. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-radio-button-18** Label the group with its title (role Radio group) and each button with its adjacent text; link the text so screen readers read it followed by the role. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees

## Switch (`components/switch`)
Source: https://m3.material.io/components/switch

### Overview and specs
- **MD-switch-01** Use switches for items in a list that can be controlled independently; they are the best way to adjust settings; make on or off visible at a glance. **Why:** none stated. **Kind:** usability
- **MD-switch-02** M3 switches use colours that meet Material's non-text contrast requirements, a taller and wider track and an optional handle icon. **Why:** The visual presentation is more accessible. **Kind:** accessibility **Evidence:** AX-01 agrees (3:1 non-text)
- **MD-switch-03** Track 52x32dp with a 2dp outline; handle 16dp unselected, 24dp selected or with an icon, 28dp pressed; icon 16dp; state layer 40dp; target 48dp. **Why:** none stated. **Kind:** accessibility **Values:** 52x32dp track; 16/24/28dp handle; 16dp icon; 40dp state layer; 48dp target **Evidence:** TT-03 agrees
- **MD-switch-04** Adjacent label text uses on surface (supporting text may use on surface variant) and stays the same during interaction. **Why:** none stated. **Kind:** aesthetic

### Usage
- **MD-switch-05** Use switches for settings and other standalone binary options (on/off, true/false), whose effect starts immediately without saving. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-toggles-01 agrees (a toggle manages a state)
- **MD-switch-06** Do not use a switch for opposing options where only one of a set applies (list view or map view); use a connected button group. **Why:** A switch controls a single on/off option, not a choice between two. **Kind:** usability **vs Apple:** HIG-segmented-controls-10 agrees (segmented control for related views); HIG-toggles-01 agrees despite wording ("two opposing values" there means on and off)
- **MD-switch-07** Use checkboxes, not switches, to select one or more items from a list, and radio buttons, not switches, for a single choice. **Why:** none stated. **Kind:** usability
- **MD-switch-08** Do not use a switch as a call to action; use a button. **Why:** People expect a call to action to be a button. **Kind:** expectation
- **MD-switch-09** Do not use switches for several options that must be saved; use checkboxes. **Why:** Switches should take effect immediately. **Kind:** expectation

### Icon and label
- **MD-switch-10** An optional handle icon must state the selection clearly (checkmark for on, X for off); avoid ambiguous or non-binary icons such as a moon or pencil. **Why:** The icon should make it unambiguous whether the switch is on or off. **Kind:** usability **vs Apple:** HIG-toggles-03 agrees (inner detail such as a checkmark, not colour alone)
- **MD-switch-11** Always pair a switch with a short, direct inline label describing what it does when on. **Why:** none stated. **Kind:** usability **Evidence:** AX-04 agrees **vs Apple:** HIG-toggles-02 agrees; HIG-toggles-04 agrees in effect (the list row content is the label)
- **MD-switch-12** Do not put "On"/"Off" text inside the switch; use an icon. **Why:** The text would be too small to be accessible. **Kind:** accessibility

### Placement and behaviour
- **MD-switch-13** Switches are often stacked, typically on settings screens. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-toggles-04 agrees (switches in list rows)
- **MD-switch-14** A toggle succeeds when the handle slides to the other end; the handle grows and the action takes effect immediately; the on state is shown by a larger handle. **Why:** none stated. **Kind:** system-behaviour **Evidence:** AX-05 agrees (size, not only colour, shows state)

### Accessibility
- **MD-switch-15** Assistive-technology users must be able to reach a switch by keyboard or switch input, toggle it and get suitable feedback. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-switch-16** The handle grows on tap or drag (touch), and the hover area grows on hover and the handle on click (cursor). **Why:** It signals interactivity and gives interaction feedback. **Kind:** usability **Evidence:** PF-04 agrees
- **MD-switch-17** Do not apply density by default; make it opt-in and keep its controls at 48x48 CSS px or more. **Why:** Density pushes targets below 48x48 CSS px. **Kind:** accessibility **Values:** 48x48 CSS px **Evidence:** TT-03 agrees
- **MD-switch-18** Initial focus lands on the handle; Tab focuses it and Space or Enter toggles it. **Why:** The handle is the main interactive element. **Kind:** accessibility
- **MD-switch-19** Use the adjacent label as the accessibility label (read with the role); where the visible label is ambiguous ("Photo album"), make the accessibility label more descriptive ("Photo album access"), but prefer making the visible label clearer. **Why:** A clearer visible label reduces the need for separate accessibility text. **Kind:** accessibility **Evidence:** AX-04 agrees **vs Apple:** HIG-accessibility-31 agrees (appropriate labels)

## Sliders (`components/sliders`)
Source: https://m3.material.io/components/sliders

### Overview and specs
- **MD-sliders-01** Show the full range of available values on the slider and apply its value immediately. **Why:** none stated in the overview (see MD-sliders-07). **Kind:** usability
- **MD-sliders-02** Slider sizes by track height: XS 16dp (default), S 24dp, M 40dp, L 56dp, XL 96dp; handle height 44, 44, 52, 68, 108dp; handle width 4dp; track corner 8, 8, 12, 16, 28dp; inset icon 24dp on M and L, 32dp on XL; value label container 44dp tall, 48dp wide. **Why:** none stated. **Kind:** aesthetic **Values:** as listed **Evidence:** TT-03 related (the page states no slider touch-target size; the default handle is 4dp wide and 44dp tall)
- **MD-sliders-03** The handle narrows when pressed and the track changes shape near the edges; a stop indicator marks the end of the track. **Why:** none stated. **Kind:** system-behaviour

### Usage
- **MD-sliders-04** Use sliders to pick values along a track, for settings such as volume and brightness or filter intensity, with icons or labels for numeric or relative scales. **Why:** none stated. **Kind:** usability **vs Apple:** HIG-sliders-04 differs (on iOS, use the system volume view rather than a slider for audio volume)
- **MD-sliders-05** Use a standard slider when values start at zero or the start of a sequence, a centred slider when zero or the default is in the middle of a positive and negative range, and a range slider to set a minimum and maximum. **Why:** none stated. **Kind:** usability
- **MD-sliders-06** Avoid vertical range sliders. **Why:** They add too much cognitive load, and people are used to sliders being horizontal (no study cited). **Kind:** usability
- **MD-sliders-07** Slider changes must take effect immediately. **Why:** People can then understand the effect of their choice while moving the slider. **Kind:** usability **Evidence:** PF-03 agrees (low latency for direct manipulation)

### Track and handle
- **MD-sliders-08** The active track runs from the minimum to the handle (between the two handles on a range slider); values increase left to right in LTR and right to left in RTL. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-sliders-02 agrees (minimum leading); HIG-right-to-left-09 agrees (flip sliders in RTL)
- **MD-sliders-09** The handle changes shape when pressed or dragged; two handles set the ends of a range. **Why:** It shows the handle is pressed. **Kind:** usability

### Value, stops and labels
- **MD-sliders-10** Show the value label while the handle is being used; on a range slider show only one value at a time; it is unnecessary if the value is shown elsewhere. **Why:** none stated. **Kind:** usability
- **MD-sliders-11** Instead of the built-in label, an adjacent text field may show the value; the field and slider must update each other, and Tab must reach the field directly after the slider. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-10 agrees (non-drag alternative) **vs Apple:** HIG-sliders-03 agrees (pair with a text field and stepper)
- **MD-sliders-12** Stop indicators show the selectable values and the handle snaps to the nearest; avoid too many stops. **Why:** Too many stops crowd the slider and make values hard to adjust. **Kind:** usability
- **MD-sliders-13** Every slider has a stop at the end of the inactive track so the end reaches 3:1 contrast with the background; it can be dropped if the inactive track already reaches 3:1. **Why:** To ensure the end of the track is visible. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-sliders-14** Icons or text outside the slider (plus and minus, or end labels) can show the range and may replace stop indicators. **Why:** It makes the slider more accessible. **Kind:** accessibility **vs Apple:** HIG-sliders-01 agrees (end icons communicate intent)

### Orientation, inset icon and size
- **MD-sliders-15** Sliders may be horizontal or vertical as suits the use; vertical sliders have zero at the bottom. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-sliders-02 agrees (minimum at the bottom)
- **MD-sliders-16** Only M, L and XL standard sliders (track 40dp or thicker) may carry an inset icon showing what the slider controls; never on XS or S. **Why:** On thinner tracks the icon is cut off. **Kind:** aesthetic **Values:** track 40dp or more
- **MD-sliders-17** When the active track is too short for the inset icon (low values), the icon moves to the inactive track; consider swapping the icon at zero (volume to mute). **Why:** none stated. **Kind:** usability
- **MD-sliders-18** Do not use inset icons on centred or range sliders. **Why:** They make it unclear where the slider starts. **Kind:** usability
- **MD-sliders-19** Use larger sizes to enlarge targets and add emphasis; keep active and inactive tracks the same size. **Why:** Larger sizes increase the targets. **Kind:** accessibility **Evidence:** TT-01 agrees (bigger targets fewer errors)
- **MD-sliders-20** Reserve XL sliders for hero moments where the slider is the main element on the page. **Why:** none stated. **Kind:** aesthetic **Values:** XL track 96dp

### Behaviours
- **MD-sliders-21** People can drag the handle (smoothly, or snapping to stops), tap the track to jump the handle there (or to the nearest stop), or use the keyboard: Tab focuses the handle, arrows move by one value or stop, Space with arrows by a larger interval. **Why:** none stated. **Kind:** system-behaviour **Evidence:** AX-10 agrees (tap-to-jump is a non-drag route)

### Accessibility
- **MD-sliders-22** Assistive-technology users must be able to reach a slider, move its handle along the track and get suitable feedback. **Why:** none stated. **Kind:** accessibility
- **MD-sliders-23** On tap or drag the handle narrows and the value appears; with a cursor the pointer changes on hover. **Why:** It shows the handle is being pressed. **Kind:** usability
- **MD-sliders-24** Initial focus lands on the handle; arrow keys then adjust the value. **Why:** The handle is the main interactive element. **Kind:** accessibility
- **MD-sliders-25** Make the end of the inactive track reach 3:1 against the background with a stop indicator, or with icons or other elements that reach 3:1. **Why:** So the end of the slider is easy to identify on low-contrast backgrounds. **Kind:** accessibility **Values:** 3:1 **Evidence:** AX-01 agrees
- **MD-sliders-26** Keyboard: Tab to the handle; arrows by one value or stop; Space with arrows by one interval; Home and End jump to the first and last values. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-sliders-27** Use the adjacent text label as the accessibility label with the Slider role; stepper icon buttons outside the slider take the Button role. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-04 agrees

## Date pickers (`components/date-pickers`)
Source: https://m3.material.io/components/date-pickers

### Overview and specs
- **MD-date-pickers-01** Date pickers can show past, present or future dates; clearly mark important dates such as today and the selected day; follow familiar patterns such as a calendar view. **Why:** none stated. **Kind:** expectation
- **MD-date-pickers-02** M3 date picker titles and labels are larger with more spacing to fit 48dp targets; variants are named docked, modal and modal input rather than by device, and "modal" stresses that the person must act. **Why:** To fit the 48dp target and avoid device-dependent names. **Kind:** accessibility **Values:** 48dp **Evidence:** TT-03 agrees

### Usage
- **MD-date-pickers-03** Embed date pickers in dialogs at compact sizes (phones) and in text-field drop-downs at medium and expanded sizes (tablets). **Why:** They should suit the context they appear in. **Kind:** usability

### Docked date picker
- **MD-date-pickers-04** A docked picker shows a date text field by default and opens a drop-down calendar when the field is tapped; both are usable, so it suits near and distant dates. **Why:** It offers more than one way to choose a date. **Kind:** usability **Evidence:** FI-16 agrees (allow typing alongside a calendar)
- **MD-date-pickers-05** In the docked picker, navigate months and years with back and next arrows or with a drop-down menu; the year menu replaces the calendar view. **Why:** none stated. **Kind:** usability

### Modal date picker
- **MD-date-pickers-06** In a modal picker swipe horizontally between months, scroll vertically through years, and tap the year to open the year picker. **Why:** none stated. **Kind:** system-behaviour **Evidence:** NG-08 related (month swipe is backed by visible arrows in the anatomy)
- **MD-date-pickers-07** Do not use a modal date picker for dates in the distant past or future such as a birth date; use the modal date input or a docked picker. **Why:** none stated beyond the distance of the date. **Kind:** usability **Evidence:** FI-16 agrees (calendar pickers only for near dates; typed entry for memorable dates) **vs Apple:** HIG-pickers-06 conflicts (Apple calls the date picker efficient and gives no caution for distant dates) **vs Impeccable:** IMP-rubric-56 differs (date pickers as constraints, no near/distant distinction)
- **MD-date-pickers-08** For a range (flights, hotels) tap the start and end dates; in the range picker months scroll vertically. **Why:** none stated. **Kind:** usability
- **MD-date-pickers-09** Show selection with colour; in a range, mark start and end as selected and join the dates between with a subtle highlight; today and the selected dates differ in colour and fill. **Why:** Colour draws attention to the selection. **Kind:** usability **Evidence:** AX-05 agrees in part (fill versus outline is a non-colour cue, but the page frames selection as colour)

### Modal date input
- **MD-date-pickers-10** A modal date input lets people type a date or range with the number keys in a dialog; for dates that need no calendar it can be the default view (a 1979 date); a plain text field with suitable hint text also works, for example in a form. **Why:** A distant date "would be difficult to choose" in the calendar. **Kind:** usability **Evidence:** FI-16 agrees; FI-06 agrees (numeric keys)
- **MD-date-pickers-11** Switch between the modal picker and the modal input with the edit or calendar icon. **Why:** none stated. **Kind:** usability

### Breakpoints and presentation
- **MD-date-pickers-12** On compact screens (phones) use a full-screen modal date picker that can cover the whole screen. **Why:** It improves readability and touch-target size. **Kind:** usability **Evidence:** FI-16 conflicts (its design implication, from Apple, shows pickers in place near the field, not on a separate screen) **vs Apple:** HIG-pickers-04 conflicts (do not switch views to show a picker; show it in context)
- **MD-date-pickers-13** At medium and expanded sizes the docked picker works best (field plus drop-down calendar). **Why:** It provides several ways to select near and distant dates. **Kind:** usability **vs Apple:** HIG-pickers-04 agrees (in context)
- **MD-date-pickers-14** Modal date pickers enter and exit like dialogs; confirm with OK or dismiss with Cancel; tapping outside also dismisses; otherwise the picker keeps focus; full-screen mobile pickers add a close (X) button and a Save action. **Why:** none stated. **Kind:** expectation **Evidence:** NG-18 agrees (visible close control on full-screen surfaces)
- **MD-date-pickers-15** Docked pickers appear directly below their input field. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-pickers-04 agrees
- **MD-date-pickers-16** Do not scale docked or modal date pickers up responsively on larger screens. **Why:** none stated. **Kind:** aesthetic

### Accessibility
- **MD-date-pickers-17** People must be able to enter dates by typing, without the picker, and to use several input methods: the text field on the docked picker, the edit icon on the modal picker. **Why:** This makes it accessible to assistive-technology users. **Kind:** accessibility **Evidence:** FI-16 agrees; AX-10 agrees
- **MD-date-pickers-18** All interactive targets meet the 48x48dp minimum; increasing density would harm accessibility. **Why:** Density limits tappable targets. **Kind:** accessibility **Values:** 48x48dp **Evidence:** TT-03 agrees
- **MD-date-pickers-19** Offer two entry routes, typing in the field or the picker, with the calendar icon as the only way into the picker and each as its own tab stop. **Why:** It makes the picker optional and cuts key presses for screen-reader and keyboard users, and separate tab stops improve discoverability. **Kind:** accessibility
- **MD-date-pickers-20** Format the date only after Enter or when focus leaves the field; do not add slashes or other characters while the person types (input masks). **Why:** Changing what people typed confuses screen-reader users. **Kind:** accessibility **Evidence:** FI-07 agrees (act on field exit, not mid-typing); FI-08 agrees (normalise rather than reject)
- **MD-date-pickers-21** Accept a range of date formats (dashes, spaces, slashes, dots, leading zeros) and apply the correct format after entry. **Why:** It reduces errors, especially for assistive-technology users prone to errors in complex inputs. **Kind:** accessibility **Evidence:** FI-08 agrees (accept and normalise variants) **vs Apple:** HIG-apple-pay-38 agrees (tolerant parsing)
- **MD-date-pickers-22** Remove the optional Clear button when it is not needed. **Why:** Fewer tab stops for keyboard users. **Kind:** accessibility
- **MD-date-pickers-23** Put keyboard shortcuts in tooltips and in the screen-reader hint (previous year: Shift+Page Up). **Why:** So keyboard and screen-reader users can find shortcuts. **Kind:** accessibility
- **MD-date-pickers-24** Avoid truncated labels; where unavoidable a tooltip shows the full text on hover or focus; weekday initials are not focusable and rely on convention. **Why:** Days of the week are not interactive. **Kind:** accessibility
- **MD-date-pickers-25** Dates need at least 4.5:1 contrast with the background. **Why:** none stated. **Kind:** accessibility **Values:** 4.5:1 **Evidence:** AX-01 agrees
- **MD-date-pickers-26** Keyboard: Enter closes the calendar and saves the date; Page Up/Down moves to the same date in the next or previous month; Shift+Page Up/Down by year; Home/End to the first (and by implication last) day of the month; Shift+M and Shift+Y open the month and year lists. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-date-pickers-27** The field's accessibility label states its purpose ("Event date") and matches the placeholder when empty; helper text below states the format (default MM/DD/YYYY) and serves as the field's description. **Why:** none stated. **Kind:** accessibility **Evidence:** FI-08 agrees (format shown before input as persistent helper text); FI-01 related (placeholder must not be the only label)
- **MD-date-pickers-28** Previous/next and month/year controls are Buttons; weekday labels are column headers; the month is a Grid. **Why:** none stated. **Kind:** accessibility
- **MD-date-pickers-29** Have screen readers announce the full date ("Monday, August 17", with year) rather than the bare day number. **Why:** The listener gets the full context. **Kind:** accessibility

## Time pickers (`components/time-pickers`)
Source: https://m3.material.io/components/time-pickers

### Overview and specs
- **MD-time-pickers-01** Place time pickers on the page, inside lists and sheets, or as modals; use scroll pickers inline and dial pickers in modals, always with a way to switch to typed input. **Why:** none stated in the overview. **Kind:** usability
- **MD-time-pickers-02** Use time pickers only for hours and minutes, and make time easy to choose on a phone. **Why:** none stated. **Kind:** usability Note: the Accessibility tab also lists seconds and milliseconds (MD-time-pickers-31), so the page is inconsistent.
- **MD-time-pickers-03** Expressive time pickers raise contrast on the hour and minute fields and the dial selector, restyle the AM/PM buttons, and drop the "Select time" label; baseline input and dial pickers are no longer recommended. **Why:** none stated beyond higher contrast. **Kind:** aesthetic
- **MD-time-pickers-04** 24-hour pickers have no AM/PM buttons and are narrower as modals; the 24-hour dial has 0-11 on the outer ring and 12-23 on the inner ring. Vertical dial layout is the default on phones. **Why:** System behaviour. **Kind:** system-behaviour
- **MD-time-pickers-05** Baseline sizes: 24dp container padding; input field 96x72dp; period selector 52x72dp (input) or 52x80dp (dial, vertical) and 216x38dp (horizontal); time selector 96x80dp (114dp wide for 24-hour); clock dial 256dp; dial selector handle 48dp; centre 8dp; track 2dp. **Why:** none stated. **Kind:** aesthetic **Values:** as listed **Evidence:** TT-03 agrees (48dp handle)

### Usage
- **MD-time-pickers-06** Use time pickers for a specific time (alarms, meetings, time ranges); place them inline whenever possible, or on sheets, side sheets, menus or modal dialogs. **Why:** Inline keeps surrounding content visible. **Kind:** usability **vs Apple:** HIG-pickers-04 agrees (show pickers in context)
- **MD-time-pickers-07** The scroll time picker is compact, best inline, and can toggle to the input picker; prefer it to the dial when people should see surrounding content. **Why:** It keeps surrounding content visible. **Kind:** usability **vs Apple:** HIG-pickers-06 agrees in effect (iOS wheels also accept keyboard entry)
- **MD-time-pickers-08** The input time picker uses keyboard entry, inline or modal; dial and scroll pickers both toggle to it. **Why:** To ensure accessible time entry. **Kind:** accessibility **Evidence:** AX-10 agrees
- **MD-time-pickers-09** The dial picker is the most engaging but takes the most space and works only in modal dialogs; do not use it for fine-grained selection such as stopwatch milliseconds. **Why:** none stated beyond space. **Kind:** usability
- **MD-time-pickers-10** Toggle to input with a keyboard icon; back to the dial with a clock icon and to the scroll picker with a swipe icon. **Why:** none stated. **Kind:** expectation
- **MD-time-pickers-11** Follow the system's 24-hour setting automatically (remove AM/PM, add the inner dial; the 24th hour returns to 00 on the outer ring). **Why:** none stated. **Kind:** system-behaviour **vs Apple:** HIG-pickers-01 agrees (picker values follow device settings)
- **MD-time-pickers-12** Use a time picker only when any minute can be chosen; for preset times or intervals use a simpler component: a button group when some times are unavailable, a menu or combo box for a limited range (15-minute slots). **Why:** Simpler, smaller components suit restricted choices. **Kind:** usability **Evidence:** FI-15 agrees (visible options or menus for short sets); FI-16 differs (its design implication keeps the picker with a coarser minute interval) **vs Apple:** HIG-pickers-05 conflicts (Apple keeps the picker and sets a minute interval that divides 60)

### Customisation
- **MD-time-pickers-13** Typography may be customised (stretched, narrowed, rounded); with narrower, larger numerals use taller scroll fields so neighbouring values stay at least half visible. **Why:** So people can still see there are more values. **Kind:** usability
- **MD-time-pickers-14** When customising colour, keep active and inactive values at the required contrast with the scroll field background. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-01 agrees
- **MD-time-pickers-15** In a modal, the picker container is always visible above other elements in front of a scrim; inline pickers usually need no container. **Why:** none stated. **Kind:** aesthetic
- **MD-time-pickers-16** An icon button must let people switch from a dial or scroll picker to the input picker; do not remove the built-in toggle without placing another nearby. **Why:** It is the path to typed entry. **Kind:** accessibility **Evidence:** AX-10 agrees

### Placement and adaptive design
- **MD-time-pickers-17** Place time pickers inline rather than in a modal whenever possible; inline pickers may be shown and hidden to save space. **Why:** People can refer to other content on the page while deciding. **Kind:** usability **vs Apple:** HIG-pickers-04 agrees
- **MD-time-pickers-18** On touch devices, if inline is impossible, consider a scroll time picker in a menu. **Why:** none stated. **Kind:** usability
- **MD-time-pickers-19** Use modal time pickers rarely, when the UI is too crowded for more components; the dial picker is modal only. **Why:** Modals block all other actions, though they save space. **Kind:** usability
- **MD-time-pickers-20** Scroll and input pickers resize to their container, each field evenly; in larger panes the scroll fields grow. **Why:** Larger fields give larger tap targets. **Kind:** accessibility
- **MD-time-pickers-21** Swap the dial's orientation or variant by breakpoint and vertical space, and never make it scroll or cut it off: horizontal at larger sizes, landscape dial when a phone is rotated, and a scroll or input picker when vertical space is very limited or the UI is zoomed. **Why:** To avoid scrolling or cutting off the dial. **Kind:** usability **Evidence:** AX-11 agrees (support rotation); AX-06 agrees (survive zoom)

### Behaviour
- **MD-time-pickers-22** Scroll picker: swipe the fields, values snap on release, tap an inactive value to move to it, keyboard icon switches to input. **Why:** none stated. **Kind:** system-behaviour
- **MD-time-pickers-23** Dial picker: opens with the hour field selected; after an hour is picked, the minute field becomes active; selecting a field reactivates its dial. **Why:** none stated. **Kind:** system-behaviour
- **MD-time-pickers-24** Input picker: tapping a field activates keyboard entry; show errors below the picker and mark the invalid field with the error colour scheme. **Why:** none stated. **Kind:** usability **Evidence:** FI-08 agrees (error at the field); AX-05 related (the error text below carries the meaning beyond colour)
- **MD-time-pickers-25** Modal pickers use dialog-style transitions; OK confirms and closes; Cancel or tapping the scrim discards changes and closes. **Why:** none stated. **Kind:** expectation **Evidence:** NG-09 agrees (dismissal closes the overlay)

### Accessibility
- **MD-time-pickers-26** Time pickers must allow direct text entry in addition to the scroll and dial selectors; the toggle is built in. **Why:** Text input is easier for people using keyboards rather than touch. **Kind:** accessibility **Evidence:** AX-10 agrees; FI-16 agrees (do not force wheel scrolling)
- **MD-time-pickers-27** Inactive scroll values need targets at least 48dp tall; AM/PM buttons and the input toggle at least 48x48dp; each dial item at least 48x48dp. **Why:** none stated. **Kind:** accessibility **Values:** 48dp; 48x48dp **Evidence:** TT-03 agrees
- **MD-time-pickers-28** Keyboard: Tab to the next non-disabled element, Shift+Tab back; arrows move between hours or minutes once a field is selected, between AM and PM in that radio group, and up/down through a scroll field; Space or Enter activates, allows typing in input, and confirms hour and minute. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-time-pickers-29** Roles: dial hour and minute fields are toggles, input fields are text inputs, scroll fields are rotors, AM/PM is a radio group; label dial values "Hour 7 of 12" (12-hour), "Hour 23" (24-hour) and "Minute 24 of 60"; toggles are "Toggle input picker", "Toggle dial picker", "Toggle scroll picker". **Why:** Only one of AM and PM can be selected. **Kind:** accessibility **Evidence:** AX-04 agrees (the page's table lists the minute dial as a rotor, inconsistent with its own prose)
- **MD-time-pickers-30** Initial focus lands on the hour field; on the dial Tab moves through hour, minute and AM/PM; Enter on a field allows choosing a number; dial focus starts at minute 0 or hour 12; Right or Down moves clockwise, Left or Up anticlockwise; Enter confirms. **Why:** none stated. **Kind:** accessibility
- **MD-time-pickers-31** Assistive-technology users must be able to choose or type hours, minutes, seconds or milliseconds and pick 12- or 24-hour format. **Why:** none stated. **Kind:** accessibility

## Scroll fields (`components/scroll-fields`)
Source: https://m3.material.io/components/scroll-fields

### Overview and specs
- **MD-scroll-fields-01** Scroll fields offer two input modes (scroll and typed input), three sizes (small 1-2 digits, medium 3, large 4), finite or looping lists, and can be combined for multiple values or units. **Why:** none stated. **Kind:** system-behaviour
- **MD-scroll-fields-02** Scroll fields hug their content down to a minimum size; in larger windows they may fill the container or take a fixed size. **Why:** none stated. **Kind:** aesthetic

### Usage
- **MD-scroll-fields-03** Use scroll fields to pick from a list of options, mainly numbers (distance, weight, temperature), alongside controls such as button groups; for time, use a time picker instead. **Why:** none stated. **Kind:** usability
- **MD-scroll-fields-04** When several scroll fields sit side by side tracking different values, label each one (hours, minutes, seconds). **Why:** none stated. **Kind:** usability **Evidence:** FI-01 agrees (every input labelled)
- **MD-scroll-fields-05** Provide a button next to the scroll field to switch to typed input (built into the scroll time picker). **Why:** For accessibility, for keyboard users. **Kind:** accessibility **Evidence:** AX-10 agrees; FI-16 agrees (do not force wheel scrolling)

### Behaviour
- **MD-scroll-fields-06** Swipe the field to scroll, or tap the value above or below to move to it; items snap to the vertical centre and the active value is darker and larger. **Why:** none stated. **Kind:** system-behaviour **Evidence:** AX-10 agrees (tap is a non-swipe route)
- **MD-scroll-fields-07** In text input mode use the numeric or standard keyboard; for strings, auto-complete from the first character typed. **Why:** none stated. **Kind:** usability **Evidence:** FI-06 agrees (keyboard matched to content)
- **MD-scroll-fields-08** Show errors below the scroll fields and highlight the incorrect value. **Why:** none stated. **Kind:** usability **Evidence:** FI-08 agrees (error next to the field)

### Sizing
- **MD-scroll-fields-09** Use up to four digits; minimum widths are 100dp (small, 1-2 digits), 144dp (medium, 3 digits) and 186dp (large, 4 digits). **Why:** none stated. **Kind:** aesthetic **Values:** 4 digits; 100dp / 144dp / 186dp
- **MD-scroll-fields-10** Avoid very long lists such as consecutive values of five or more digits; add intervals between values or use a text field for precise entry. **Why:** Values should be quick to reach; long lists mean long scrolling. **Kind:** usability **Values:** 5 or more digits **Evidence:** FI-16 agrees (spinners slow for long ranges)

### Placement and adaptive design
- **MD-scroll-fields-11** Place scroll fields inline with content whenever possible (camera ISO, shutter and aperture). **Why:** People can see the surrounding content. **Kind:** usability **vs Apple:** HIG-pickers-04 agrees
- **MD-scroll-fields-12** If inline is impossible, use a non-modal dialog; use a modal dialog rarely, only when the UI is too cluttered (caution). **Why:** none stated. **Kind:** usability
- **MD-scroll-fields-13** On larger screens, make scroll fields taller and wider to fill their container. **Why:** To fit the larger layout more comfortably. **Kind:** aesthetic
- **MD-scroll-fields-14** When customising size, crop inactive values visibly and keep the corner radius at 16dp or more. **Why:** Cropped values show that more values are available by scrolling. **Kind:** usability **Values:** 16dp minimum corner

### Accessibility
- **MD-scroll-fields-15** Assistive-technology users must be able to choose or type values and units, including by manual entry. **Why:** none stated. **Kind:** accessibility
- **MD-scroll-fields-16** Every scroll field needs a typed-input route, such as a toggle button beside it or a separate text field. **Why:** none stated beyond keyboard input. **Kind:** accessibility **Evidence:** AX-10 agrees
- **MD-scroll-fields-17** Inactive values need targets at least 48dp tall, which by default extend beyond the container. **Why:** none stated. **Kind:** accessibility **Values:** 48dp **Evidence:** TT-03 agrees
- **MD-scroll-fields-18** Keyboard: Tab focuses the field; Space or Enter activates it; Up and Down select the value above or below. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees

## Lists (`components/lists`)
Source: https://m3.material.io/components/lists

### Overview and specs
- **MD-lists-01** Use lists to help people find an item and act on it; order items logically (alphabetical, numerical); keep items short and scannable; show icons, text and actions in a consistent format. **Why:** none stated. **Kind:** usability **Evidence:** RT-09 agrees (scannable) **vs Apple:** HIG-lists-and-tables-04 agrees (succinct rows); HIG-pickers-03 agrees (logical order)
- **MD-lists-02** Use the expressive list (standard or segmented style, highlighted selection, flexible slots) for new designs; baseline lists are not recommended. Style is a visual choice and does not change behaviour. **Why:** none stated. **Kind:** aesthetic
- **MD-lists-03** Baseline list item height is set by its tallest element: 56, 72 or 88dp; elements are middle-aligned, but top-aligned when the item is 88dp or taller or has three or more lines. **Why:** For more consistent padding and spacing. **Kind:** aesthetic **Values:** 56 / 72 / 88dp
- **MD-lists-04** A list has one selection mode at a time (single-action, multi-action, single-select or multi-select); it may switch modes but cannot combine them. **Why:** none stated. **Kind:** expectation
- **MD-lists-05** Lists can expand and collapse and, on Android Views only, swipe to reveal actions. **Why:** System behaviour. **Kind:** system-behaviour

### Slots
- **MD-lists-06** Custom slots (leading, content, trailing) are not accessible by default: follow list structure and interaction patterns, use standard padding, keep targets at least 48x48dp, and do not add interactive elements that make the item hard to navigate, especially with a screen reader; reserve slots for cases that keep the list accessible (caution). **Why:** Slots need custom code you must build and maintain. **Kind:** accessibility **Values:** 48x48dp **Evidence:** TT-03 agrees
- **MD-lists-07** Leading and trailing slots are narrower than the content slot, which is the widest and sits in the middle; leading slots hold an avatar, checkbox, icon, image, radio, switch or video thumbnail; trailing slots hold a checkbox, icon, icon button, radio, switch or trailing text; avoid long lines of text in the content slot. **Why:** Long lines harm readability. **Kind:** usability
- **MD-lists-08** Use only one selection interaction per list item; do not combine a leading checkmark with a trailing bookmark. **Why:** none stated. **Kind:** usability

### Shape and baseline layout
- **MD-lists-09** Selected items morph to 16dp corners all round; unselected segmented items have 4dp inner and 16dp outer corners. **Why:** To highlight the active item. **Kind:** aesthetic **Values:** 4dp / 16dp
- **MD-lists-10** Baseline layout: 16dp label and leading padding, 16dp trailing left padding, 24dp trailing right padding, leading icon top padding 8dp (12dp at 88dp or taller), no padding around dividers, 48dp targets, inset dividers 16dp left and 24dp right. **Why:** none stated. **Kind:** aesthetic **Values:** as listed **Evidence:** TT-03 agrees (48dp)

### Usage
- **MD-lists-11** Lists are vertical groups of text, icons and images optimised for reading comprehension; items may carry several actions (selection, icon buttons, overflow menus). **Why:** none stated. **Kind:** usability **vs Apple:** HIG-lists-and-tables-01 agrees (rows suit scannable text)
- **MD-lists-12** Use lists to communicate or select discrete items (choosing a colour with swatch, name and checkbox). **Why:** none stated. **Kind:** usability
- **MD-lists-13** Keep supporting visuals and primary text in the same position in every item; do not vary element positions within a list. **Why:** So the list is easy to scan. **Kind:** usability **vs Apple:** HIG-right-to-left-05 agrees (one alignment for all list items)
- **MD-lists-14** Label text, and supporting text below it, may wrap or truncate when they do not fit on one line. **Why:** none stated. **Kind:** usability **Evidence:** AX-06 related (wrapping is the safer choice at large text sizes) **vs Apple:** HIG-lists-and-tables-05 related (keep truncated text distinguishable)

### Anatomy
- **MD-lists-15** List item size follows its tallest element; with an image, consider a content-based colour scheme on the item container, for the enabled state or on interaction. **Why:** none stated. **Kind:** aesthetic
- **MD-lists-16** Keep label text brief; limit supporting text to one to three lines and truncate it according to screen size. **Why:** To keep items scannable. **Kind:** usability **Values:** 1-3 lines **Evidence:** RT-09 agrees; RT-10 agrees (front-load before truncation) **vs Apple:** HIG-lists-and-tables-04 agrees
- **MD-lists-17** A leading icon gives a quick visual cue related to the label; a trailing icon shows status (locked, pinned) and is not interactive; for a trailing action use an icon button, and for selection or settings use selection controls. **Why:** The leading icon helps people scan. **Kind:** usability
- **MD-lists-18** Anchor leading media (avatar, image, video) to the leading edge; avoid placing visuals in the middle of a row (caution); video thumbnails may open a player or play in the list. **Why:** Leading-edge visuals improve scanning; central visuals make the list hard to scan and align. **Kind:** usability **vs Apple:** HIG-lists-and-tables-08 agrees (small leading image then label)
- **MD-lists-19** Use circular or expressive-shaped images for people or entities and square or rectangular images for other content such as products or videos. **Why:** none stated. **Kind:** expectation
- **MD-lists-20** Use size and colour to emphasise the most important part of the item, usually the primary action area; put more distinguishing content first. **Why:** none stated. **Kind:** usability **Evidence:** RT-10 agrees (front-load)
- **MD-lists-21** Use trailing text for supplemental details such as price, count or date. **Why:** none stated. **Kind:** usability
- **MD-lists-22** Put selection controls at the leading or trailing end: checkboxes to select several items, switches to toggle settings, radio buttons for one item. **Why:** none stated. **Kind:** usability
- **MD-lists-23** Separate items and groups with gaps in contained lists; limit dividers to uncontained or complex lists that need stronger separation (caution). **Why:** Gaps use expressive shape and containment. **Kind:** aesthetic **vs Apple:** HIG-lists-and-tables-07 differs (iOS grouped style uses headers, footers and extra space)

### Adaptive design
- **MD-lists-24** In fluid layouts avoid very long lines as containers widen: adjust margins and typography, size the container to the line length, or switch to multiple columns; do not scale components without adjusting text length. **Why:** Long lines make reading difficult. **Kind:** usability **Evidence:** RT-04 agrees (cap lines on wide layouts)
- **MD-lists-25** Aim for 40 to 60 characters per line; large screens can accommodate up to 120, and near 120 increase line height. **Why:** none stated beyond readability. **Kind:** usability **Values:** 40-60 characters; up to 120 **Evidence:** RT-04 conflicts in part (it rejects any fixed optimum, found better comprehension at about 55 than 100 characters, and caps wide lines for comfort, so 120 is above its comfort cap); RT-05 agrees (more leading on long lines) **vs Apple:** HIG-typography-16 agrees (loose leading for wide columns) **vs Impeccable:** IMP-floor-09 conflicts (65-75ch body measure; Material's ideal ends at 60), IMP-operate-08 conflicts (65-75ch prose)
- **MD-lists-26** At compact widths show less information per item; at expanded widths a list can become part of a two-column layout, show more content (supporting text, larger images), adjust margins, spacing or density, or be swapped for cards or a carousel. **Why:** To use the available space. **Kind:** usability **Evidence:** NG-11 related (carousels are low-visibility)
- **MD-lists-27** At compact widths lists run edge to edge and selecting an item opens a detail page; at medium and expanded widths show list and detail side by side. **Why:** none stated. **Kind:** usability

### Behaviour
- **MD-lists-28** The selected state applies to the whole item, so both the item and its checkbox show as selected. **Why:** none stated. **Kind:** usability
- **MD-lists-29** Single-select items (radio buttons) support no multiple or nested secondary actions and should not use checkboxes. **Why:** none stated. **Kind:** expectation
- **MD-lists-30** Multi-select items pair with checkboxes or switches, have no nested secondary actions and should not use radio buttons. **Why:** none stated. **Kind:** expectation
- **MD-lists-31** In a single-action list the whole item does one thing (such as navigating); it has no nested actions and cannot stay in a persistent selected state. **Why:** none stated. **Kind:** expectation **vs Apple:** HIG-lists-and-tables-03 conflicts (Apple keeps the selected row highlighted in a list used to navigate a hierarchy; this matters in list-detail layouts)
- **MD-lists-32** In a multi-action list the primary action takes most of the leading and content space and secondary actions (bookmark, menu) sit at the trailing end, limited to two or three. **Why:** none stated. **Kind:** usability **Values:** 2-3 trailing actions **vs Apple:** HIG-lists-and-tables-10 related (trailing controls compete for space)
- **MD-lists-33** Non-interactive lists organise information for scanning and cannot be acted on or selected. **Why:** none stated. **Kind:** usability
- **MD-lists-34** Items containing other items expand and collapse like folders; expanding uses a container-transform transition across the screen. **Why:** none stated. **Kind:** usability **Evidence:** PF-14 agrees (animate layout changes so people can track them)
- **MD-lists-35** On Android, swiping can reveal buttons in a mix of styles; the primary action is the last, end-aligned option and a full swipe triggers it and clears the item; swipeable items need another route to hidden actions, such as a more icon. **Why:** none stated beyond visual interest and hierarchy for the button mix. **Kind:** usability **Evidence:** NG-08 agrees (never swipe-only) **vs Apple:** HIG-gestures-10 agrees (custom gesture never the only way) **vs Impeccable:** IMP-adapt-10 agrees with NG-08's caveat

### Accessibility
- **MD-lists-36** Assistive-technology users must be able to reach and select list items. **Why:** none stated. **Kind:** accessibility
- **MD-lists-37** Do not show selection by colour alone; add radio buttons or checkboxes, leading or trailing icons, or a non-colour style such as underlining (for example a check plus a filled colour). **Why:** So selection is clear to everyone. **Kind:** accessibility **Evidence:** AX-05 agrees **vs Apple:** HIG-accessibility-15 agrees; HIG-lists-and-tables-03 agrees (checkmark) **vs Impeccable:** IMP-rubric-100 agrees (meaning by colour alone is a red flag)
- **MD-lists-38** Show a ripple on tap and a hover state with a cursor. **Why:** They give interaction feedback and show the item is interactive. **Kind:** usability **Evidence:** PF-04 agrees
- **MD-lists-39** Tabbing into a single-action list shows a focus indicator on the first item; Space or Enter performs its action. **Why:** It shows that the item is focused and can be acted on. **Kind:** accessibility
- **MD-lists-40** Give swipeable items another route to hidden actions, such as a more icon, single tap, double tap, long press or other single-point interaction. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-10 agrees (single-pointer alternative); NG-08 conflicts in part (double tap and long press are themselves unsignified, so only the visible more icon meets NG-08)
- **MD-lists-41** Focus goes to the first item, or to the selected item if there is one; arrow keys move within the list; every item can be activated with Space or Enter. **Why:** none stated. **Kind:** accessibility **Evidence:** AX-23 agrees
- **MD-lists-42** In multi-action lists the item itself is not selectable, only its actions: Tab focuses the first element, Down/Right move to the next action (or the first action of the next item), Up/Left to the previous (or the last action of the previous item), Space or Enter activates. **Why:** none stated. **Kind:** accessibility
- **MD-lists-43** Keyboard: Tab moves to the first list item, the last, or out of the list; Down/Right and Up/Left move to the next or previous element and wrap at the ends; Space or Enter selects an unselected item. **Why:** none stated. **Kind:** accessibility
- **MD-lists-44** The accessibility label is normally the label plus supporting text; on web the container is a List box labelled with the selection type and items are Options (Selected/Not selected); on Android Views and Compose items are Radio buttons or Checkboxes (Checked/Not checked); Compose applies the role to the whole item, Views to the contained control; non-selectable lists read the label without a role. **Why:** Labels, roles and states depend on platform. **Kind:** accessibility **Evidence:** AX-04 agrees

## Cross-check

Counts: 10 pages; 282 entries (text fields 39, chips 42, checkbox 15, radio button 18, switch 19, sliders 27, date pickers 29, time pickers 31, scroll fields 18, lists 44); entries with a stated reason: 106 (entries whose **Why:** begins "none stated", "System behaviour" or "n/a" are not counted, including 17 "none stated beyond..." entries that carry only a fragment); entries citing research: 0. One entry (MD-checkbox-14) records a page error rather than a guideline.

### Conflicts with Apple HIG
- MD-text-fields-13 vs HIG-typography-29: Material forbids a text-field label from wrapping or truncating; Apple lets labels use as many lines as needed to avoid truncation (partial: Apple's rule is for labels in general).
- MD-chips-34 vs HIG-accessibility-11: Material sets 3:1 for chip label text; Apple's table needs 4.5:1 for text up to 17 pt.
- MD-date-pickers-07 vs HIG-pickers-06: Material bars the calendar picker for distant dates such as a birth date; Apple calls its date picker efficient with no such caution.
- MD-date-pickers-12 vs HIG-pickers-04: Material recommends a full-screen modal date picker on phones; Apple says not to switch views to show a picker but to show it in context near the field.
- MD-time-pickers-12 vs HIG-pickers-05: for preset intervals (such as 15-minute slots) Material says do not use a time picker, use a button group, menu or combo box; Apple keeps the picker and sets a minute interval that divides 60.
- MD-lists-31 vs HIG-lists-and-tables-03: Material says a single-action (navigation) list item cannot keep a persistent selected state; Apple keeps the selected row highlighted in a list used to navigate a hierarchy (matters in list-detail layouts).

### Conflicts with Impeccable
- MD-chips-34 vs IMP-floor-05: 3:1 for chip label text against Impeccable's 4.5:1 for body-size text.
- MD-lists-25 vs IMP-floor-09 / IMP-operate-08: Material's ideal line length is 40-60 characters (up to 120 on large screens); Impeccable sets 65-75ch for body text and prose.

### Conflicts with the graded evidence
- MD-text-fields-12 vs FI-04 (and FI-02): Material mandates the floating label (inside the field, moving up on focus), a pattern graded D as unproven against a static label above the field, which FI-02 and FI-04 recommend as the default (partial: Material agrees with FI-01 that the label stays visible).
- MD-text-fields-13 vs AX-06: a label that may never wrap or truncate cannot always survive 200% text scaling (partial).
- MD-text-fields-14 vs FI-18: Material allows marking only required or only optional fields; FI-18 (B) asks for both to be marked.
- MD-chips-34 vs AX-01: chip label text at 3:1 is below the 4.5:1 required for small text.
- MD-date-pickers-12 vs FI-16: full-screen date picker on phones against FI-16's design implication to show pickers in place near the field (that part of FI-16 rests on Apple guidance, grade C).
- MD-lists-25 vs RT-04: a fixed 40-60 character ideal and an allowance of 120 characters on large screens, against RT-04's finding that no fixed optimum is supported and its comfort cap on wide lines (partial: Material's 40-60 is near the preferred 55).
- MD-lists-40 vs NG-08: double tap and long press offered as alternatives to swipe are themselves unsignified gestures; only the visible more icon meets NG-08 (partial).

### Internal inconsistencies on the Material pages
- MD-chips-04 vs MD-chips-42: the default chip outline was softened to outline variant, while the Accessibility tab asks for the outline role to reach 3:1.
- MD-chips-34 vs MD-text-fields-32: chips set 3:1 for label text; text fields set 4.5:1.
- MD-radio-button-10 vs MD-radio-button-13: "always one option pre-selected" against "a group can start with none selected".
- MD-time-pickers-02 vs MD-time-pickers-31: "hours and minutes only" against seconds and milliseconds in the accessibility use cases.
- MD-checkbox-14: the checkbox keyboard table is a copy of the chips table.
- MD-time-pickers-29: the role table lists the minute dial as a rotor while the prose says dial fields are toggles.

### Gaps against the forms evidence
- None of these pages says which keyboard type to invoke for a field (FI-06), apart from "numeric or standard keyboard" in scroll fields (MD-scroll-fields-07) and number keys in date input (MD-date-pickers-10). Autocorrect, autocapitalisation and autofill (FI-06, FI-17) are not mentioned.
- The text-field page gives no validation timing (FI-07); the only timing rule is the date input's "format after Enter or leaving the field" (MD-date-pickers-20), which agrees with FI-07.
- Placeholder text is not discussed on the text-field page; the date-picker page asks the accessibility label to match the placeholder when empty (MD-date-pickers-27).
- No stepper component appears in these pages; sliders mention stepper icon buttons only for labelling (MD-sliders-27).

### Where Google gestures at research
No page in this set cites a study, participant count, "our research" or an outside source. Reasons that sound empirical are stated without evidence: vertical range sliders add "cognitive load" and people "are used to" horizontal sliders (MD-sliders-06); drop-downs cost "cognitive effort" (MD-radio-button-07); chip labels over 20 characters cause "fatigue" (MD-chips-27); the calendar icon as sole entry point "improves efficiency" for screen-reader users (MD-date-pickers-19); input masks "can cause confusion" for screen-reader users (MD-date-pickers-20). The only field-shape research Google is known for (enclosed versus line fields) is not cited on the text-field page; it is reported second-hand in FI-04.

## Skipped
- Token tables, colour-role lists and anatomy part lists on all ten pages: no rule or checkable number beyond those recorded.
- Availability and resources tables, and M2-to-M3 change notes where they carry no guidance.
- Hover and cursor-only behaviour is recorded only where it sits beside touch behaviour (switch, slider, list); desktop-only notes (checkbox "turn an item on or off in a desktop environment" is recorded as MD-checkbox-04 for completeness; fixed-height text areas "on web" kept in MD-text-fields-10).
- High-contrast mode on the scroll-fields page: a pointer to the general high-contrast guidance, no component rule.
- Platform availability notes (Wiz clear-button support in progress, badges not supported on web, sizes available only as tokens on some platforms): implementation status, not design guidance.
