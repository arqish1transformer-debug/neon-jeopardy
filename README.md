# Neon Jeopardy

A Jeopardy game for social nights, with a black background and neon text.

**Open it: https://arqish1transformer-debug.github.io/neon-jeopardy/**

No account is needed. Everyone who opens the link works on the same board, and edits show up for everyone within a couple of seconds.

- **Present:** click a point value, show the answer, give or take points for each team.
- **Edit:** add questions and answers, a picture from your device or a YouTube link, change point values, manage teams. Optional shared edit password.
- Full screen button (or press F).

## How it works

The board is stored in one row of a free Supabase database (table `board`). The page checks for changes every 2 seconds.
The key in `index.html` is the public anon key, which is meant to be in a web page.

Anyone with the link can edit the board. The edit password is a simple lock, not real security.
If two people type at the very same moment, the last save wins.
Pictures are shrunk before they are saved, and videos are added as YouTube links.
On Supabase's free plan a project can be paused when it hasn't been used for a while. Restore it from the Supabase dashboard if that happens.
