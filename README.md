# Kishore Kanna S — Auto-Discovering Confluence-Style Notebook

Hosted on GitHub Pages at **https://skishorekanna.github.io/**.

## How to add a new page (Zero edits to `index.html` or `pages.json`!)

1. Name your new HTML file with a date prefix:
   `pages/YYYY-MM-DD-your-topic-slug.html`
   *(Example: `pages/2027-02-14-llm-eval-rubrics.html`)*
2. Upload it to the **`pages/`** folder in this repo and commit.
3. Done! `index.html` queries GitHub's public Contents API to automatically detect every `.html` file in `pages/`, sort it **Latest → Oldest**, add it to the left sidebar, and wire **Previous / Next** navigation.

*(Optional: `pages.json` is kept as an automatic fallback if a visitor ever hits GitHub's unauthenticated API rate limit.)*
