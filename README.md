# English with me

A small offline-friendly web app for practising English words and early reading
(Hebrew instructions plus simple English). Works in the browser on Android tablets
and phones, and can be added to the home screen.

- Progress is stored only on the device (browser localStorage), separately for each first name.
- Word lists are shared by everyone on the device and can be edited in the app
  (tab "רשימות מילים"): one by one, or several pasted at once, one per line:
  `word | Hebrew | emoji | sentence with *word* | short English clue`.
- `words.js` holds the starting lists, used only the first time the app opens on a device.
- `book.js` holds the word lists of the school book units; each list is added once to every device.
- Handwriting on screen (trace, copy, write from sound) and book-style exercises, from the practice tab.
- Backup and restore of all progress from the "who is learning" screen.
- Uses the browser's built-in speech (text-to-speech) and, where available, speech recognition.

After changing files, bump `VERSION` in `sw.js` so installed copies update.
