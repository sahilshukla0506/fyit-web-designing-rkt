# Practical 8: JavaScript — Handling Events

## Files in This Practical

| Part | File | Events Demonstrated |
| :--- | :--- | :--- |
| (a) | [`events1.html`](events1.html) | `onBlur`, `onChange`, `onClick`, `onDblClick` *(note: `onAbort` is rarely triggered consistently by modern browsers)* |
| (b) | [`events2.html`](events2.html) | `onError`, `onFocus` *(uses intentionally missing `wrong.jpg` so the `onerror` alert fires)* |
| (c) | [`events3.html`](events3.html) | `onKeyDown`, `onKeyPress`, `onKeyUp`, `onLoad`, `onReset`, `onResize`, `onSelect`, `onSubmit`, `onUnload` |
| (d) | [`events4.html`](events4.html) | `onMouseDown`, `onMouseMove`, `onMouseOut`, `onMouseOver`, `onMouseUp` *(note: `onMove` mainly applies to windows, not elements)* |
| (e) | [`events5.html`](events5.html) | Key events recheck (`onKeyDown`, `onKeyPress`, `onKeyUp`) displayed in DOM |

> **Tip:** Press `F12` → **Console** to view `console.log()` output for keyboard and mouse move events in `events3.html` and `events4.html`.

## Common Mistakes & Fixes

| Mistake | Fix |
| :--- | :--- |
| Wrong event name | Use correct spelling |
| Missing quotes | Add quotes in HTML |
| Using same `id` twice | Use unique `id` |
| Not linking JS properly | Place script correctly |
| No console open | Use `F12` → Console |

## Exam-Oriented Notes
- **Mouse:** `onClick`, `onMouseOver`, `onMouseOut`
- **Keyboard:** `onKeyDown`, `onKeyPress`, `onKeyUp`
- **Form:** `onSubmit`, `onReset`, `onChange`
- **Window:** `onLoad`, `onResize`, `onUnload`

**Likely 5-mark question:** *"Explain JavaScript events with examples."*

## Practice Questions
1. Change color on mouse hover.
2. Alert on form submit.
3. Detect keypress.
4. Show message on page load.
5. Validate input on blur.

## Viva Questions
1. What is an event?
2. What is `onClick`?
3. Difference between `onKeyDown` and `onKeyPress`?
4. What is `onSubmit`?
5. What is `onLoad`?
