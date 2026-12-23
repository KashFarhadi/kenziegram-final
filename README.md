# Kenziegram (final)

## Run it

Needs Node.js 18 or later (tested with Node 24).

```sh
npm ci
node app.js
```

Then open http://localhost:3000. Uploads are saved in `public/Uploads`. Run it from the repository root. It relies on a case-insensitive file system (the macOS default): the code looks for `public/uploads`, but the folder is named `Uploads`.
