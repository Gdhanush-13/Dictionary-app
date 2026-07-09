# Dictionary App

A clean, responsive dictionary web app that fetches word definitions, phonetics, synonyms, antonyms, and example sentences in real time using a free dictionary API.

## Features

- Search any English word instantly
- Displays definitions grouped by part of speech (noun, verb, adjective, etc.)
- Phonetic pronunciation guide
- Synonyms and antonyms
- Example sentences in context
- Error handling for words not found
- Fully responsive layout

## Tech Stack

| Layer | Technology |
|-------|------------|
| Structure | HTML5 |
| Styling | SCSS / CSS3 |
| Logic | JavaScript (Fetch API) |
| Data | [Free Dictionary API](https://dictionaryapi.dev/) |

## Getting Started

`ash
git clone https://github.com/Gdhanush-13/Dictionary-app.git
cd Dictionary-app
`

Open **index.html** in any modern browser â€” no build step or API key required.

## How It Works

`js
fetch(https://api.dictionaryapi.dev/api/v2/entries/en/)
  .then(res => res.json())
  .then(data => renderDefinitions(data));
`

The Free Dictionary API returns a JSON array of meanings, phonetics, and examples which are rendered dynamically into the DOM.

## Project Structure

`
Dictionary-app/
â”œâ”€â”€ index.html   # App layout
â”œâ”€â”€ style.scss   # SCSS styles
â”œâ”€â”€ style.css    # Compiled CSS
â””â”€â”€ script.js    # API calls and DOM rendering
`

## License

MIT â€” free to use and modify.