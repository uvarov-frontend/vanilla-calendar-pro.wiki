Version 3.4.0 makes optional calendar features and styles individually importable. This guide explains the changes when upgrading from 3.3.2.

## Who needs to change their code?

| How you use the calendar | What to change |
| --- | --- |
| ESM: `import { Calendar } from 'vanilla-calendar-pro'` | Import and register extensions for the optional features you use. |
| ESM with only core features | No extension registration is needed. |
| Classic browser script: `window.VanillaCalendarPro` | No extension registration is needed; the full build includes all five extensions. |
| CommonJS: `require('vanilla-calendar-pro')` | No extension registration is needed; the full build includes all five extensions. |
| Existing complete CSS imports | Keep them. Switching to smaller CSS parts is optional. |

Core includes input mode, single/multiple/range date selection, date restrictions, month/year pickers, localization, theme detection, keyboard navigation and ordinary weekday headings. Month/year pickers do **not** require `months`; that extension is for displaying multiple months together.

## 1. Keep your options and add the required extensions

Existing feature options and callbacks keep their names. The new step for ESM is importing extensions and registering them in the constructor.

### Before: 3.3.2

```js
import { Calendar } from 'vanilla-calendar-pro';
import 'vanilla-calendar-pro/styles/index.css';

new Calendar('#calendar', {
  animation: true,
  enableSwipe: true,
  selectionTimeMode: 24,
}).init();
```

### After: 3.4.0

```js
import { Calendar, motion, time } from 'vanilla-calendar-pro';
import 'vanilla-calendar-pro/styles/index.css';

new Calendar('#calendar', {
  extensions: [motion, time], // New: register the required extensions.
  animation: true,           // Existing options stay here.
  enableSwipe: true,
  selectionTimeMode: 24,
}).init();
```

Use `motion` and `time` directly, **without `()`**. They are reusable extension objects, not factories. Each calendar keeps its own state.

Registering an extension makes the feature available; your existing options still enable and configure it. For example, `extensions: [time]` does not show the time picker until `selectionTimeMode` is enabled.

## 2. Choose extensions from your existing options

All five extensions are named exports from `vanilla-calendar-pro`. No separate packages or per-feature JavaScript import paths are needed.

| Extension | Features and options |
| --- | --- |
| `motion` | Animations (`animation`), swipe navigation (`enableSwipe`) and drag gestures for collapse/expand. |
| `time` | Time selection (`selectionTimeMode`) and its existing time settings/callbacks. |
| `annotations` | Date popups and modifiers (`popups`), including range keys; selection range tooltips (`onCreateDateRangeTooltip`). |
| `weeks` | Week view (`type: 'week'`), collapse/expand (`enableCollapse`), week numbers (`enableWeekNumbers`), weekday/week-number interactions (`onClickWeekDay`, `onClickWeekNumber`). |
| `months` | Multiple-month view (`type: 'multiple'`) and its settings, such as `displayMonthsCount`. |

### How `weeks` and `motion` work together

- `weeks` alone provides week view and click-to-collapse/expand with immediate transitions.
- Add `motion` for drag gestures; enable `animation` for animated transitions.
- `motion` alone does not include week view or collapse controls.
- `enableCollapse` works with `type: 'default'` or `type: 'week'`, not `type: 'multiple'`.

### Example using all five extensions

Assuming your page contains `<div id="calendar"></div>`:

```js
import { Calendar, motion, time, annotations, weeks, months } from 'vanilla-calendar-pro';
import 'vanilla-calendar-pro/styles/index.css';

new Calendar('#calendar', {
  extensions: [motion, time, annotations, weeks, months],

  selectedYear: 2026,
  selectedMonth: 8, // September; months are zero-based.

  // months: show two months together.
  type: 'multiple',
  displayMonthsCount: 2,

  // motion: animate navigation and support swipes.
  animation: true,
  enableSwipe: true,

  // time: show the 24-hour time picker.
  selectionTimeMode: 24,

  // weeks: show week numbers.
  enableWeekNumbers: true,

  // annotations: add content to a date popup.
  popups: {
    '2026-09-22': { html: 'Event' },
  },
}).init();
```

This keeps every optional feature available. To let your application bundler remove unused features, remove their imports and entries from `extensions`.

## 3. Register features you enable later

The extension list is fixed when you construct a calendar. Register extensions for features you plan to enable through `set()` or `update()`, even if those features start disabled.

```js
import { Calendar, time } from 'vanilla-calendar-pro';
import 'vanilla-calendar-pro/styles/index.css';

const calendar = new Calendar('#calendar', {
  extensions: [time],
});
calendar.init();

// Later, for example in a user interaction handler:
calendar.set({ selectionTimeMode: 24 });
```

You can change feature settings with the existing methods, but you cannot add or remove extensions through `set()`/`update()`. Create a new calendar if you need a different extension list.

Enabling a feature without its extension produces a descriptive error. For example:

```text
The "selectionTimeMode" option requires time. Import { time } from 'vanilla-calendar-pro' and add it to extensions: [time].
```

Reading `calendar.context`, including selected dates and current state, works as before. `context` is not a configuration option: do not pass it into the constructor or `set()`.

## 4. Keep complete CSS or load only the parts you need

**No CSS import changes are required for migration.** Existing complete files stay available:

```js
import 'vanilla-calendar-pro/styles/index.css';
```

`styles/layout.css` and `styles/themes/light.css`, `dark.css` and `slate-light.css` also remain complete stylesheets.

For smaller CSS, use `core` plus the parts for your enabled features. Each family provides `core`, `motion`, `time`, `annotations`, `weeks` and `months`:

| Complete file | Optional parts | Contents |
| --- | --- | --- |
| `styles/index.css` | `styles/{part}.css` | Layout plus light/dark themes. |
| `styles/layout.css` | `styles/layout/{part}.css` | Layout only, with no theme. |
| `styles/themes/{theme}.css` | `styles/themes/{theme}/{part}.css` | One theme only: `light`, `dark` or `slate-light`. |

### Core + time, with light and dark themes

```js
import { Calendar, time } from 'vanilla-calendar-pro';
import 'vanilla-calendar-pro/styles/core.css';
import 'vanilla-calendar-pro/styles/time.css';

new Calendar('#calendar', {
  extensions: [time],
  selectionTimeMode: 24,
}).init();
```

### Core + time, with only the light theme

```js
import { Calendar, time } from 'vanilla-calendar-pro';
import 'vanilla-calendar-pro/styles/layout/core.css';
import 'vanilla-calendar-pro/styles/layout/time.css';
import 'vanilla-calendar-pro/styles/themes/light/core.css';
import 'vanilla-calendar-pro/styles/themes/light/time.css';

new Calendar('#calendar', {
  extensions: [time],
  selectionTimeMode: 24,
  selectedTheme: 'light',
}).init();
```

For a custom theme, import the required layout parts and your own theme CSS. Load every theme your calendar can switch to.

- JavaScript registration does not inject CSS. Include styles for features enabled later too.
- Choose either complete files or parts for each layer to avoid duplicating the same rules.
- If you use all features, keep the complete stylesheet: it compresses better than all six parts together.
- The downloadable `package.zip` contains the five complete stylesheets. Modular CSS is available from npm and through direct CDN file URLs.
- Layout dimensions now use `rem`; check the scale if your site changes the root font size from `16px`.

## Other upgrade notes

Configuration text is escaped when rendered. For intentional custom HTML, use the documented HTML options and callbacks; sanitize untrusted HTML with `sanitizerHTML`.

Browser minimums and runtime dependencies are unchanged. Updated development tooling does not raise the browser requirements for applications using the package.

## Reference

- [Extensions and installation](https://vanilla-calendar.pro/docs/learn/installation-and-usage#extensions)
- [Extension settings](https://vanilla-calendar.pro/docs/reference/settings#extensions)
- [Modular CSS](https://vanilla-calendar.pro/docs/reference/styles#modular-css)
- [Changes since 3.3.2](https://github.com/uvarov-frontend/vanilla-calendar-pro/compare/v3.3.2...v3.4.0)
