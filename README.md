# UI component checklist

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25165774.svg)](https://doi.org/10.5281/zenodo.25165774)

The checks a button, form field, menu, dialog or any other interface part should pass before it ships: keyboard
access, visible focus, high-contrast mode, contrast, small screens, long text, layout shift, motion, and the states each
kind of element needs. 35 rules, each with why it matters, how it is checked and the standard it comes from.

This is the production standard behind [WebTopic](https://www.webtopic.com/), a free library of UI parts and effects: every design
there is checked against these rules in a real browser before it is published. The same rules, with examples, are on
[How we make and test every design](https://www.webtopic.com/how-we-make-and-test/).

Standard version 2027-01. The same list as data: [`checklist.json`](checklist.json).

## How to use it

1. Check anything you build against **Every element**.
2. Add the rules for its kind: a dropdown is a form control, a toast is status and feedback, a dialog is an overlay.
3. If people use it on a phone, add **Phones and tablets**. For a React Native component, add **React Native**.

Paste the sections you need into an issue or a pull request and tick them off as you go.

## Contents

- [Every element](#every-element)
- [Buttons](#buttons)
- [Form controls](#form-controls)
- [Status and feedback](#status-and-feedback)
- [Navigation](#navigation)
- [Overlays](#overlays)
- [Disclosure](#disclosure)
- [Carousels](#carousels)
- [Conversation](#conversation)
- [Surfaces](#surfaces)
- [Text effects](#text-effects)
- [Decorative effects](#decorative-effects)
- [Gestures](#gestures)
- [Phones and tablets](#phones-and-tablets)
- [React Native](#react-native)
- [State conventions](#state-conventions)
- [Credit and licence](#credit-and-licence)

## Every element

Whatever you build, these apply.

- [ ] **Visible keyboard focus**\
  Keyboard users have to see where they are. A removed outline with nothing in its place leaves them lost (WCAG 2.4.7).\
  How it is checked: Tabs to every focusable element and compares screenshots: each one must look different while focused.\
  Based on: [WCAG 2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html), [:focus-visible pseudo-class](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus-visible)
- [ ] **Focus that survives high-contrast mode**\
  Forced colours drop box shadows and background colours, so a focus ring drawn only with them disappears for the people who rely on it most.\
  How it is checked: Repeats the focus test with forced colours on, as Windows high-contrast themes do.\
  Based on: [forced-colors media feature](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/forced-colors)
- [ ] **Everything clickable is reachable by keyboard**\
  A div with a click handler works for a mouse and does nothing for a keyboard or switch user (WCAG 2.1.1).\
  How it is checked: Finds every element with a pointer cursor and confirms it can be reached with Tab, or sits inside or wraps something that can.\
  Based on: [WCAG 2.1.1 Keyboard](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)
- [ ] **Targets at least 24 by 24 pixels**\
  Small targets are missed on touch screens and by anyone with a tremor (WCAG 2.5.8).\
  How it is checked: Measures every control (a visually hidden checkbox is measured by its label). A smaller one passes only with nothing else to click within 12 px of its centre, as WCAG allows.\
  Based on: [WCAG 2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- [ ] **Fits a 320 px screen**\
  320 px is the narrowest common phone width and what a 1280 px screen shows at 400% zoom (WCAG 1.4.10).\
  How it is checked: Renders the design in a 320 px wide window and fails on any sideways scrolling.\
  Based on: [WCAG 1.4.10 Reflow](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html)
- [ ] **Survives long text**\
  Real labels are longer than demo labels, and translations are longer still (German runs about a third longer than English).\
  How it is checked: Makes every piece of editable text as long as its limit allows (up to three times the default) at 320 px, and fails if anything spills out sideways.\
  Based on: [Text size in translation, W3C Internationalization](https://www.w3.org/International/articles/article-text-size)
- [ ] **No layout shift while loading**\
  Content that jumps as it loads makes people click the wrong thing, and it counts against Core Web Vitals (CLS).\
  How it is checked: Records layout shifts for the first three seconds; the total must stay under 0.05.\
  Based on: [Cumulative Layout Shift (CLS)](https://web.dev/articles/cls)
- [ ] **Stops looping motion for reduced motion**\
  Motion can trigger nausea and migraines; people who ask their system for less motion should get it (WCAG 2.3.3).\
  How it is checked: Loads the design with prefers-reduced-motion and fails if an endless animation still moves anything.\
  Based on: [WCAG 2.3.3 Animation from Interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html), [prefers-reduced-motion media feature](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)
- [ ] **Readable text contrast**\
  Low-contrast text is unreadable in sunlight and for people with low vision (WCAG 1.4.3).\
  How it is checked: Runs axe on the default look; text must reach 4.5:1 (3:1 for large text), and no serious accessibility error may remain.\
  Based on: [WCAG 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html), [axe-core accessibility engine](https://github.com/dequelabs/axe-core)

## Buttons

Actions people click or tap.

- [ ] **Hover state**\
  A button that does not react under the pointer reads as disabled or as plain text.\
  How it is checked: Moves the pointer over each button and compares screenshots.
- [ ] **Pressed state**\
  A press that shows nothing feels broken, so people click again and submit twice.\
  How it is checked: Holds the mouse button down and compares with the hover state.
- [ ] **Disabled state**\
  Forms disable their submit button until they are valid; a disabled button that still looks clickable invites frustrated clicks.\
  How it is checked: Adds the disabled attribute: the button must look different, lose its pointer cursor, and not react to hover.\
  Based on: [disabled attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/disabled)
- [ ] **Loading state**\
  Saving and sending take time. Without a loading state people click again; a button that changes size makes the layout jump.\
  How it is checked: Sets aria-busy="true": the button must look different, keep its size within a pixel, and keep an accessible name.\
  Based on: [aria-busy attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-busy)

## Form controls

Fields, switches, checkboxes, pickers and the forms built from them.

- [ ] **Checked and unchecked look different**\
  The whole point of a control is showing its value at a glance.\
  How it is checked: Clicks each checkbox, radio and switch: its state must flip and the screenshot must change.\
  Based on: [Checkbox pattern, ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/), [Switch pattern, ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/switch/)
- [ ] **Disabled state**\
  Forms disable fields that do not apply; they have to look unavailable, not just ignore input.\
  How it is checked: Adds the disabled attribute to every field and button: the design must look different and lose its pointer cursor.\
  Based on: [disabled attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/disabled)
- [ ] **Error state**\
  Validation errors need a visible state on the field itself, not only a message somewhere else.\
  How it is checked: Sets aria-invalid="true" on each text field: its look must change.\
  Based on: [WCAG 3.3.1 Error Identification](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html), [aria-invalid attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-invalid)

## Status and feedback

Loaders, progress, toasts and counters that report what the product is doing.

- [ ] **Announced to screen readers**\
  A spinner or a progress bar that a screen reader never mentions leaves its user waiting without knowing why.\
  How it is checked: Looks for role="status", "alert", "progressbar", "meter" or "log", aria-live, or a <progress> or <output> element.\
  Based on: [WCAG 4.1.3 Status Messages](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html), [ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions)
- [ ] **Says what is happening**\
  "Progress bar, 40%" is meaningless without knowing what is progressing.\
  How it is checked: That element must have an accessible name or text, such as "Loading" or "Upload progress".\
  Based on: [WCAG 4.1.2 Name, Role, Value](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html)

## Navigation

Menus, tabs, breadcrumbs, pagination and the bars that hold them.

- [ ] **Navigation structure**\
  Screen reader users jump between landmarks and widgets; unmarked links are a flat, unexplained list.\
  How it is checked: Looks for a <nav>, or a tablist, menu, menubar or tree role.\
  Based on: [Landmark regions, ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/), [<nav> element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/nav)
- [ ] **Current item marked**\
  The highlighted "you are here" item must be stated, not only coloured.\
  How it is checked: One item must carry aria-current or aria-selected="true".\
  Based on: [aria-current attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-current)

## Overlays

Dialogs, sheets, tooltips and palettes that sit above the page.

- [ ] **Overlay role and name**\
  Without the role, a screen reader announces an overlay as more page content, and the user does not know focus moved into it.\
  How it is checked: Looks for a named dialog (role="dialog", "alertdialog" or <dialog>) or a tooltip (role="tooltip").\
  Based on: [Dialog (modal) pattern, ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/), [Tooltip pattern, ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/)

## Disclosure

Accordions and FAQs that show and hide content.

- [ ] **Open and closed are stated**\
  A screen reader says "collapsed" or "expanded" only if the trigger tells it.\
  How it is checked: Clicks each trigger with aria-expanded (or each <summary>): its state must flip.\
  Based on: [Disclosure pattern, ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/), [aria-expanded attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded)

## Carousels

Content that pages through slides.

- [ ] **Controls to change slides**\
  Swipe alone shuts out keyboard and mouse users.\
  How it is checked: Needs named previous and next buttons, or a slide picker (radio buttons or tabs), so slides change without swiping.\
  Based on: [Carousel pattern, ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/carousel/)
- [ ] **Pause for auto-play**\
  Anything that moves on its own for more than five seconds needs a way to stop it (WCAG 2.2.2).\
  How it is checked: Watches the design for six seconds without input; if it changes by itself, it needs a button named pause, stop or play.\
  Based on: [WCAG 2.2.2 Pause, Stop, Hide](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html)

## Conversation

Chat windows and message threads.

- [ ] **New messages are announced**\
  A screen reader user otherwise never hears the reply arrive.\
  How it is checked: The message list must be role="log" or aria-live.\
  Based on: [ARIA log role](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Roles/log_role)

## Surfaces

Cards, panels and page sections that hold content.

- [ ] **Hover state on clickable surfaces** (recommended)\
  Clickable cards that do not react under the pointer read as static content.\
  How it is checked: Moves the pointer over each link and button and compares screenshots.

## Text effects

Animated and styled headings and words.

- [ ] **Read as words, not letters**\
  Effects that split text into a span per letter are often read out letter by letter, or not at all.\
  How it is checked: Reads the accessibility tree: each piece of editable text must be in it as written.

## Decorative effects

Backgrounds, patterns and shapes that carry no content.

- [ ] **Decoration hidden from screen readers**\
  A background announced as a pile of empty elements is noise between the content people came for.\
  How it is checked: The root must be aria-hidden="true", or role="img" with a name, or role="presentation".\
  Based on: [Decorative images, Web Accessibility Initiative](https://www.w3.org/WAI/tutorials/images/decorative/), [aria-hidden attribute](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-hidden)

## Gestures

Swipe and pull interactions.

- [ ] **A button for every gesture**\
  Swiping and dragging are impossible for many people with motor impairments (WCAG 2.5.7).\
  How it is checked: The design must include at least one named button that does what the gesture does.\
  Based on: [WCAG 2.5.7 Dragging Movements](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html), [WCAG 2.5.1 Pointer Gestures](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html)

## Phones and tablets

For anything people use with a finger. Dense desktop parts (tables, toolbars) can skip them.

- [ ] **Touch targets at least 44 by 44 pixels**\
  44 px is the smallest target Apple's guidelines allow and close to Android's 48 dp; smaller ones are missed by thumbs.\
  How it is checked: Measures every control on a phone profile in WebKit and Chromium; each tappable area must be at least 44 px in both directions.\
  Based on: [Accessibility, Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/accessibility), [Make apps more accessible, Android Developers](https://developer.android.com/guide/topics/ui/accessibility/apps), [WCAG 2.5.5 Target Size (Enhanced)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html)
- [ ] **Nothing that only works on hover**\
  Phones and tablets have no hover, so anything shown only on hover is unreachable there (WCAG 1.4.13).\
  How it is checked: On WebKit and Chromium phone profiles, hovers each part that hides content, then turns hover off and taps it and focuses it; fails if the content appears only on hover.\
  Based on: [WCAG 1.4.13 Content on Hover or Focus](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html)

## React Native

For a React Native build of the component, on top of its kind's rules.

- [ ] **Every pressable has a role and a name**\
  VoiceOver and TalkBack read the role and name; without them a button is announced as nothing.\
  How it is checked: Finds every Pressable and Touchable in the rendered build; each needs accessibilityRole and a label or text.\
  Based on: [Accessibility, React Native](https://reactnative.dev/docs/accessibility)
- [ ] **States change the look and are announced**\
  A state people can see but a screen reader cannot hear, or the reverse, misleads one of them.\
  How it is checked: Sets each state the kind needs through its prop (disabled, loading, checked, invalid, expanded) and compares pictures; the source must also put it in accessibilityState (or the matching aria-* prop), which react-native-web does not write into the page.\
  Based on: [Accessibility, React Native](https://reactnative.dev/docs/accessibility)
- [ ] **Tap areas at least 44 by 44 points**\
  Apple's guidelines ask for 44 points and Android's for 48 dp; hitSlop lets a small icon keep a large tap area.\
  How it is checked: Measures every pressable, adding its hitSlop; each must reach 44 in both directions.\
  Based on: [Pressable and hitSlop, React Native](https://reactnative.dev/docs/pressable), [Accessibility, Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/accessibility)
- [ ] **Animation follows the reduce-motion setting**\
  People who turn on Reduce Motion get sick from movement; the app has to ask the system, there is no CSS media query.\
  How it is checked: A build that animates must read AccessibilityInfo.isReduceMotionEnabled (or listen for reduceMotionChanged).\
  Based on: [AccessibilityInfo, React Native](https://reactnative.dev/docs/accessibilityinfo)

## State conventions

How a component shows each state in its code, so tests, scripts and assistive technology can find it:

| State | Web | React Native prop |
|---|---|---|
| Disabled | the native disabled attribute on the button or field | `disabled={true}` |
| Loading | aria-busy="true" on the button; it keeps its size and its name | `loading={true}` |
| Error | aria-invalid="true" on the field | `invalid={true}`; the error shows as text |
| Checked | the native checked state, or aria-checked / aria-pressed on a switch or toggle button | `checked={true}` |
| Open | aria-expanded on the trigger, or the open attribute on details | `expanded={true}` |

## Credit and licence

Made by Sudipta Gupta, founder of [WebTopic](https://www.webtopic.com/) ([about](https://www.webtopic.com/about/)).

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may use, adapt and share it, also
commercially, as long as you give credit. Please credit it as:

> UI component checklist by Sudipta Gupta, WebTopic (https://www.webtopic.com/how-we-make-and-test/), CC BY 4.0

Found a rule that is wrong, or one that is missing? Open an issue.
