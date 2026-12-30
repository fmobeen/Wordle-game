# Wordle Clone

A four-letter take on Wordle: guess the hidden word in four tries, with a hint if you get stuck.

**Demo:** https://faria-wordle-clone.netlify.app/

## Tech Stack

- HTML, CSS and vanilla JavaScript
- Netlify Edge Functions (word list API)

## Features

- 4×4 board played with the keyboard
- Colour feedback: green (right spot), yellow (in the word, wrong spot), gray (not in the word)
- Hint for each word
- Dark mode toggle and a how-to-play panel
- Start Over button for a new word

## Project Structure

```text
index.html                                # page, hint, info and dark mode scripts
wordle.js                                 # game logic
style.css
netlify/edge-functions/api-v2/api-v2.js   # returns the words and hints
netlify.toml                              # maps /api to the edge function
```

## Run Locally

The game loads its words from `/api`, so opening `index.html` directly will not work. Use the Netlify CLI:

```bash
npx netlify-cli dev
```

## API

| Method | Path | Returns |
|---|---|---|
| `GET` | `/api` | `{ "dictionary": [{ "word": "...", "hint": "..." }] }` |
