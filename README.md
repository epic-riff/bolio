# Bolio
A standalone, installable vocabulary and slang learning PWA for Hindi, Gujarati, Punjabi (Gurmukhi), and English.

## Features
- Built-in offline expression dictionary with native script, Roman spellings, informal meanings, usage notes and examples.
- Translate via optional MyMemory machine translation (all four languages, exact availability and quality depend on the provider). Script detection handles Devanagari, Gujarati and Gurmukhi. For Roman-script text, select the source language if ambiguous.
- Save, edit, delete, search and filter words on-device; flip and shuffle flashcards.
- Export UTF-8 tab-delimited text to Anki, copy tab-delimited terms to Quizlet. Export/restore JSON as a local backup.
- Light/dark mode, responsive layout, manifest, icons, and offline service worker. Native device voices vary by browser.

## Install
Open the deployed GitHub Pages URL in Safari or Chrome. On iOS: Share → Add to Home Screen. On compatible desktop/Android browsers: Install from the browser menu. Visit once online before using offline.

## Privacy and limitations
No accounts or server. Vocabulary is stored in the browser's localStorage; clearing site data, switching browsers, or reinstalling may erase it, so make JSON backups. Words are not published to GitHub. The optional online translation sends the requested phrase and language pair to MyMemory; don't enter private information. Its public API has usage limits and a 500 UTF-8 byte request limit. It may translate colloquial or Roman-script input incorrectly. The curated dictionary is a small starting collection, not an exhaustive slang translator. Punjabi is Gurmukhi-focused; users can enter Roman spellings. Local translations are English glosses; general and cross-language translations need network access. TTS relies on device voice support.

## Deploy
This is a static site with no dependencies or build step. In GitHub repository Settings → Pages, use Deploy from a branch, main, / (root), and Save.
For development, run `python -m http.server 8000` in this directory then open `http://localhost:8000`.

## Dictionary
`dictionary.js` stores reviewed starter expressions in the form: language, script, Roman spelling, pipe-separated aliases, English meaning, usage note, example. Add entries directly and increment the service worker cache version whenever updating assets.
