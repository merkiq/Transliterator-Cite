# Transliterator

A web app that converts Russian Cyrillic text to Latin script using different standards, and back.

**Demo:** https://merkiq.github.io/Transliterator-Cite/

## Features

- 10 transliteration schemes, including a reversible one, ICAO Doc 9303, Wikipedia, Yandex Maps, Moscow Metro, GOST 7.79-2000 (ISO 9), GOST R 52290-2004, GOST R 7.0.34-2014, UNGEGN 1987 and telegraph
- Latin to Cyrillic conversion (designed for the reversible scheme)
- Converts as you type, up to 5000 characters
- Load text from a `.txt` file and download the result
- Light and dark themes

The interface is in Russian.

## Tech

HTML, CSS and JavaScript with no frameworks or build step. Icons by [Ionicons](https://ionic.io/ionicons).

## Run

Open `index.html` in a browser, or start a local server:

```bash
python3 -m http.server 8000
```
