# Contributing to Curiosity

Thank you for wanting to add to this curiosity journal! Here's how entries are structured and how to add new ones.

## Philosophy

This repository is a **personal knowledge journal**, not a wiki. Entries should:

- Reflect genuine curiosity — something interesting, surprising, or thought-provoking.
- Be concise and readable. Aim for 300–600 words per entry.
- Link to further reading where possible.
- Be written in plain Markdown.

## Directory Structure

```
curiosity/
├── README.md                  ← Main index
├── CONTRIBUTING.md            ← This file
├── science/
│   ├── README.md              ← Category index
│   └── topic-name.md          ← Individual entry
├── technology/
├── history/
├── philosophy/
├── nature/
└── art-culture/
```

## Adding a New Entry

1. Choose the appropriate category folder (or create a new one if needed).
2. Create a new Markdown file with a descriptive kebab-case name: `my-topic-name.md`.
3. Use the entry template below.
4. Add a link to your entry in the category's `README.md`.

## Entry Template

```markdown
# Title of Entry

One-sentence hook about why this is interesting.

## Section Heading

Content...

## Another Heading

More content...

## Further Reading

- [Link title](URL)
```

## Adding a New Category

1. Create a new folder with a kebab-case name (e.g., `mathematics/`).
2. Add a `README.md` inside it with a brief description and list of entries.
3. Add a row for the new category to the table in the root `README.md`.
