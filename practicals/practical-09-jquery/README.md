# Practical 9: jQuery (Effects, Events, Traversal & Manipulation)

> **Important:** Every jQuery program includes the jQuery CDN inside `<head>` (internet connection required):
> ```html
> <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
> ```

## Files in This Practical

| Part | File | Description |
| :--- | :--- | :--- |
| (a) | [`jquery_effects.html`](jquery_effects.html) | Effects: `hide()`, `show()`, `fadeOut()`, `slideUp()` |
| (b) | [`jquery_on_data.html`](jquery_on_data.html) | Passing & reading custom data with `.on()` (`event.data.msg`) |
| (c) | [`jquery_events.html`](jquery_events.html) | Events: `mouseenter` and `mouseleave` |
| (d) | [`jquery_traversal.html`](jquery_traversal.html) | Traversal (`:first`, `:last`) and manipulation (`.text()`) |

## Common Mistakes & Fixes

| Mistake | Fix |
| :--- | :--- |
| Forgetting jQuery CDN link | Always include it |
| Using `$` before loading jQuery | Place script after CDN |
| Wrong `id`/class | Match exactly |
| Missing `$(document).ready()` | Always use it |
| Wrong method name | Check spelling |

## Exam-Oriented Notes
- jQuery simplifies JavaScript
- Basic syntax: `$(selector).action();`
- Common effects: `hide()`, `show()`, `fadeOut()`, `slideUp()`
- Traversal examples: `:first`, `:last`
- Manipulation: `.text()`, `.html()`

**Likely 5-mark question:** *"Explain jQuery effects and traversal with examples."*

## Practice Questions
1. Hide/show a `div` using jQuery.
2. Fade out a box.
3. Change color on `mouseenter`.
4. Select the first list item.
5. Change text of a `div`.

## Viva Questions
1. What is jQuery?
2. What does `$()` mean?
3. What is `$(document).ready()`?
4. Name two jQuery effects.
5. What is traversal?
