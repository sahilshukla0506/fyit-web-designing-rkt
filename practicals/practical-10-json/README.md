# Practical 10: JSON Basics and Working with JSON

## Files in This Practical

| Part | File(s) | Description |
| :--- | :--- | :--- |
| (a) | [`json_create.html`](json_create.html) | Creating a JSON object and printing key/value properties |
| (b) | [`json_parse.html`](json_parse.html) | Parsing a JSON string using `JSON.parse()` |
| (c) | [`json_store.html`](json_store.html) | Persisting JSON with `localStorage` and `JSON.stringify()` |
| (d) | [`json_array.html`](json_array.html) | Iterating over an array of JSON objects |
| (e) | [`data.json`](data.json), [`read_json.html`](read_json.html) | Reading an external JSON file using `fetch()` |

> **Important for part (e):** Run `read_json.html` using **VS Code Live Server** or **XAMPP** (not by double-clicking the file directly), otherwise `fetch("data.json")` will be blocked by browser CORS rules.

## Common Mistakes & Fixes

| Mistake | Fix |
| :--- | :--- |
| Using single quotes in JSON | Use only double quotes `"` |
| Missing commas | Add commas properly |
| Not parsing JSON | Use `JSON.parse()` |
| Running `fetch()` directly from `file://` | Use Live Server |
| Wrong file path | Keep `data.json` in same folder |

## Exam-Oriented Notes
- JSON = **JavaScript Object Notation**
- `JSON.parse()` → JSON string to JS object
- `JSON.stringify()` → JS object to JSON string
- Use `localStorage` to persist data
- Use `fetch()` to read a JSON file

**Likely 5-mark questions:**
1. Explain JSON with example.
2. Explain parsing and persisting JSON.

## Practice Questions
1. Create your own JSON object.
2. Convert an object to JSON.
3. Parse a JSON string.
4. Store JSON in `localStorage`.
5. Read a JSON file and display data.

## Viva Questions
1. What is JSON?
2. What is `JSON.parse()`?
3. What is `JSON.stringify()`?
4. Why use `localStorage`?
5. Why use `fetch()`?
