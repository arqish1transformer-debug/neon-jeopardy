# Neon Jeopardy

A Jeopardy game for social nights, with a black background and neon text.

**Open it: https://arqish1transformer-debug.github.io/neon-jeopardy/**

No Claude account is needed. Everyone who opens the link works on the same board, and edits show up for everyone.

- **Present:** click a point value, show the answer, give or take points for each team.
- **Edit:** add questions and answers, a picture from your device or a YouTube link, change point values, manage teams. Optional shared edit password.
- Full screen button (or press F).

## Setup

The shared board is stored in a free Firebase Firestore database. Put your Firebase web app settings in `firebase-config.js`.
Until that is done the site works, but only saves on each device.

The edit password is a simple lock, not real security. If two people type at the very same moment, the last save wins.
Pictures are shrunk before they are saved, and videos are added as YouTube links.
