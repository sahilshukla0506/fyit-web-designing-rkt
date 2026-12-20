# Practical 1: Use of Basic and Advanced Tags, Lists and Backgrounds

## (a) Basic HTML5 Structure

Every HTML5 document uses this base structure:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Web Page</title>
</head>
<body>
    <!-- Your content goes here -->
</body>
</html>
```

| Tag | Meaning |
| :--- | :--- |
| `<!DOCTYPE html>` | Declares HTML5 |
| `<html>` | Root element |
| `<head>` | Meta information and page title |
| `<title>` | Name shown on the browser tab |
| `<body>` | Visible page content |

---

## Files in This Practical

| Part | File | Description | Expected Output |
| :--- | :--- | :--- | :--- |
| (b) | [`formatting.html`](formatting.html) | Basic & advanced text formatting tags (`<b>`, `<i>`, `<u>`, `<sub>`, `<sup>`, `<pre>`) | Bold, italic, underline text; subscript & superscript; preformatted spacing preserved |
| (c) | [`lists.html`](lists.html) | Ordered (`<ol>`), unordered (`<ul>`), and definition (`<dl>`) lists | All three list types displayed properly |
| (d) | [`colors.html`](colors.html) | Background and foreground colors with inline CSS | Light blue background with black text |
| (e) | [`nested.html`](nested.html) | Nested list and HTML special character entities (`&copy;`, `&reg;`, `&lt;`, `&gt;`) | Nested bullet list and rendered symbols |
| (f) | [`cv.html`](cv.html) | Curriculum Vitae (CV) web page | Styled CV with headings, Education, Skills, Hobbies, and Signature |

## Common Mistakes & Fixes

| Mistake | Fix |
| :--- | :--- |
| Forgetting closing tags | Always close tags |
| Saving as `.txt` | Save as `.html` |
| Using uppercase tags | Use lowercase |
| Wrong list structure | Always wrap `<li>` inside `<ul>` or `<ol>` |
| No colors defined | Use CSS properly |

## Exam-Oriented Notes
- HTML supports:
  - Ordered list: `<ol>`
  - Unordered list: `<ul>`
  - Definition list: `<dl>`
- Background color is set using `style="background-color: ..."`
- Special characters are written using entities like `&copy;`, `&reg;`, `&lt;`, `&gt;`

## Practice Questions
1. Create a webpage with all three types of lists.
2. Create a nested list.
3. Set background color to light green.
4. Display `©` symbol.
5. Create your CV webpage.

## Viva Questions
1. What is `<ul>`?
2. Difference between `<ol>` and `<ul>`?
3. How to set background color?
4. What is a nested list?
5. How to display `©` symbol?
