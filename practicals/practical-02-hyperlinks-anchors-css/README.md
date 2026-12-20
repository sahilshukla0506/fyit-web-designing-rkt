# Practical 2: Creating Hyperlinks, Anchors and Style Sheets

## Files in This Practical

| Part | File(s) | Description | Expected Output |
| :--- | :--- | :--- | :--- |
| (a) | [`home.html`](home.html), [`about.html`](about.html), [`contact.html`](contact.html) | Multi-page navigation using hyperlinks | Clicking links moves between pages |
| (b) | [`redirect.html`](redirect.html) | Automatic redirect using `<meta http-equiv="refresh">` | Redirects to Google after 5 seconds |
| (c) | [`email.html`](email.html) | Email hyperlink using `mailto:` | Clicking opens the default email app |
| (d) | [`nested_style.html`](nested_style.html) | Styling nested tags (`p b`) | Only bold text inside `<p>` turns red |
| (e) | [`link_style.html`](link_style.html) | Styling hyperlinks and `:hover` state | Green link without underline; turns red on hover |
| (f) | [`style.css`](style.css), [`external.html`](external.html) | Creating and linking an external stylesheet | Light yellow background, blue centered heading, purple link |

## Common Mistakes & Fixes

| Mistake | Fix |
| :--- | :--- |
| Wrong file name in `href` | Match exact filename |
| Missing quotes in `href` | Use double quotes |
| Not linking CSS properly | Check file path |
| Forgetting meta refresh syntax | Follow correct format |
| Broken email link | Use `mailto:` correctly |

## Exam-Oriented Notes
- Hyperlinks are created using `<a>` tag
- `href` defines the destination
- `mailto:` creates an email link
- External CSS is linked using `<link rel="stylesheet" href="style.css">`
- Nested CSS selectors target specific elements

**Likely 5-mark questions:**
1. Explain hyperlinks with examples.
2. Explain internal vs external CSS.

## Practice Questions
1. Create 3 linked web pages.
2. Create an auto-redirect page.
3. Create an email hyperlink.
4. Style a nested tag with CSS.
5. Link an external CSS file.

## Viva Questions
1. What is `<a>` tag?
2. What is `href`?
3. What is `mailto:`?
4. Difference between internal and external CSS?
5. Why use external CSS?
