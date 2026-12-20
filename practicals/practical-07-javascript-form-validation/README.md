# Practical 7: JavaScript — Validating User Fields (Forms)

## Files in This Practical

| Part | File | Description |
| :--- | :--- | :--- |
| (a) | [`doc_methods.html`](doc_methods.html) | Demonstrate `document.getElementById()` and dynamic content change |
| (b) | [`validate_form.html`](validate_form.html) | Validate text input, dropdown (`<select>`), and checkboxes |
| (c) | [`validate_radio_multi.html`](validate_radio_multi.html) | Validate radio buttons and multi-select list box |
| (d) | [`prompt_name.html`](prompt_name.html) | Prompt for user name and display greeting on screen |

## Common Mistakes & Fixes

| Mistake | Fix |
| :--- | :--- |
| Forgetting `return false` | Add it to stop form submission |
| Wrong `id` name | Match exactly with HTML |
| Missing `name` attribute in radio | Add same `name` for group |
| Not using `.checked` | Use `.checked` for checkbox |
| Not validating dropdown | Check empty value |

## Exam-Oriented Notes
- Use `document.getElementById()`
- Use `onsubmit="return validate()"`
- Validate text fields, dropdowns, checkboxes, and radio buttons

**Likely 5-mark questions:**
1. Write JS to validate form fields.
2. Explain use of the `document` object.

## Practice Questions
1. Validate empty text field.
2. Validate dropdown selection.
3. Validate checkbox selection.
4. Validate radio buttons.
5. Display name using `prompt()`.

## Viva Questions
1. What is `document.getElementById()`?
2. Why use form validation?
3. What is `onsubmit`?
4. How to check a checkbox in JS?
5. What does `return false` do?
