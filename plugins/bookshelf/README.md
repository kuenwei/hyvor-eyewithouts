# Bookshelf plugin data

`books.json` is the public book list rendered by the bookshelf page on the Hyvor blog.

- Public fields only: title, subtitle, author, translator, publisher, publish date, ISBN, category, format, platform, cover URL, reading status and progress. No notes, prices, purchase info, shelf locations or reading notes.
- Updated automatically once a day (Taipei morning) from the owner's book collection app; unchanged content is not re-uploaded.
- Do not edit `books.json` manually — the next automatic update will overwrite it.
- `generatedAt` in the JSON is the list update time shown on the blog page.
