# Biglietto 🎟️

**A personal English-to-Italian vocabulary app built to help me learn
the words I actually use in everyday life.**

Biglietto is a browser-based language-learning app where you can build
your own vocabulary and sentence library, practise in different ways,
and review items when they are due.

## Why I built it

After moving to Italy, I wanted a way to save the Italian words and
sentences I came across in everyday life and practise them on my own
terms. Instead of following a fixed vocabulary course, I wanted to build
a learning tool around the things I actually need to remember.

## Features

-   **Personal vocabulary library** --- add, browse, search, edit, and
    organise English--Italian words and sentences by category.
-   **Five practice modes**
    -   Flashcards
    -   Type the answer
    -   Make a sentence using one of your words
    -   Translate sentences from your library
    -   Word scramble
-   **Spaced repetition** --- a simplified SM-2-inspired review
    schedule. Grade each item Again, Hard, Good, or Easy to adjust its
    next review.
-   **Context-based practice** --- sentence translation gives priority
    to sentences containing vocabulary that is due for review.
-   **Grammar and spelling feedback** --- check written answers with the
    LanguageTool API when online.
-   **Pronunciation** --- uses the browser's Web Speech API and selects
    an available Italian voice where possible.
-   **Difficult list** --- keep track of words that need extra practice.
-   **Daily goals and progress** --- track new words, new sentences, and
    reviews.
-   **Local image support** --- attach images to vocabulary cards.
-   **Local data storage** --- IndexedDB stores the learning library in
    the browser; localStorage keeps settings and daily progress.
-   **Backup and restore** --- export your library and learning data to
    a JSON backup, then import it later.
-   **Storage protection request** --- Biglietto can ask the browser for
    persistent storage to reduce the chance of automatic storage
    eviction.
-   **Offline-friendly** --- the core app and saved library work in the
    browser without an account or app backend. Grammar checking and
    externally hosted fonts require an internet connection.

## Tech stack

-   HTML
-   CSS
-   Vanilla JavaScript
-   IndexedDB --- vocabulary, sentences, images, categories, and review
    data
-   localStorage --- settings and daily progress
-   Web Speech API --- pronunciation
-   LanguageTool API --- grammar and spelling feedback
-   Browser Storage API --- storage estimate and persistent-storage
    request
-   JSON --- portable library backup and restore

No framework, build step, or application server is required.

## Run locally

1.  Download or clone this repository.
2.  Make sure the main HTML file is named `index.html`.
3.  Open `index.html` in a modern browser.

For the best experience, run it from a local development server rather
than opening the file directly. For example, with the VS Code **Live
Server** extension, right-click `index.html` and choose **Open with Live
Server**.



## Important notes about saved data

-   Words, sentences, images, settings, and review progress are stored
    locally in the browser using IndexedDB and localStorage.
-   Your data stays in that browser on that device. It does not
    automatically sync to another device or browser.
-   Deploying a new version on the same Vercel domain normally keeps the
    browser's existing site data, provided the site's origin remains the
    same.
-   Moving from a local file or localhost to the Vercel website creates
    a different browser origin. Export a backup from the old origin and
    import it into the new one to move your library.
-   The **Export library backup** option downloads a JSON file. Keep a
    copy somewhere safe and export regularly.
-   The **Import backup** option restores data from a Biglietto JSON
    backup. Avoid importing the same backup repeatedly, as this can
    create duplicate entries.
-   Biglietto can request persistent browser storage, but the browser
    decides whether to grant it. This does not protect data from
    manually clearing browser data, device failure, or losing the
    device. Keep separate backups.
-   Grammar checking sends the text being checked to the LanguageTool
    service. Do not enter sensitive or private text into the grammar
    checker.

## Project structure

``` text
Biglietto/
├── index.html       # App markup, styles, and JavaScript
├── logo.png         # App logo 
└── README.md        # Project documentation
```

## Current limitations

-   No user accounts or cloud synchronisation.
-   No automatic backup to the cloud or across devices.
-   Backup files must be downloaded and stored safely by the user.
-   Italian speech voices depend on the voices installed and exposed by
    the user's browser or operating system.
-   Grammar feedback requires an internet connection and is automated,
    so it may miss context or valid alternative phrasing.

## Ideas for future improvements

-   Add more practice and listening exercises.
-   Add optional scheduled backup reminders.
-   Add more detailed learning statistics.
-   Improve vocabulary import options.

## Feedback

If you try Biglietto, I'd love to hear what would make it more useful
for learning a language.

------------------------------------------------------------------------

*Built as a personal project while learning Italian and practising web
development.*
