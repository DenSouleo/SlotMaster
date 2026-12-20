# SLOTMASTER

A slot results tracker that runs in the browser. Everything a user enters (results, plays, bet sizes, their own games) is stored only in their own browser on their own device. Nothing is sent anywhere.

## Files

- `index.html` is the app
- `library.json` is the list of games users can add to their list (name and photo of each game)
- `manifest.webmanifest`, `sw.js` and the `.png` icons let people install it on a phone home screen and use it offline
- There are no folders: every file sits next to `index.html`

## Releasing more games

Export a new `library.json` from the admin version, then upload it here and replace the old one (Add file > Upload files, same name). Users get the new games the next time they open the app with an internet connection.

## Open it

It has to be opened from the web address of the site (GitHub Pages). Opening `index.html` straight from a folder will not load the game library.
