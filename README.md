<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="design/wordmark-dark.svg">
    <img src="design/wordmark.svg" width="237" alt="md3">
  </picture>
</h1>

<p align="center"><b>Make your website look like Android.</b><br>Material Design 3, with nothing to install.</p>

<p align="center">
  <img src="preview/thumbnail.png" width="640" alt="Buttons, chips, top bars and a navigation rail made with md3, in soft greens and creams.">
</p>


md3 gives you buttons, cards, menus and more, ready to copy. You pick one colour, or a picture, and everything matches it.

## What you get

- Buttons, floating buttons, cards and chips.
- Dialogs, menus and messages that pop up.
- Top bars, side drawers, and a navigation bar that moves to the side on big screens.
- Text boxes, checkboxes, sliders and tables.
- Light and dark mode. It starts with the one your visitor uses.

[See all of them, with code to copy](docs/details.md)

## Get md3

Save this as `index.html`, and open it in your browser:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/dejesusbg/md3@main/styles/styles.css" />
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/dejesusbg/md3@main/styles/components.css" />
  </head>
  <body>
    <button class="md3-btn md3-btn--filled" onclick="toggleDarkMode()">Light or dark</button>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/chroma-js/2.4.2/chroma.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/vibrant.js/1.0.0/Vibrant.min.js"></script>
    <script src="https://cdn.jsdelivr.net/gh/dejesusbg/md3@main/script/monet.js"></script>
    <script src="https://cdn.jsdelivr.net/gh/dejesusbg/md3@main/script/material-you.js"></script>
    <script>
      colorScheme("#6750A4");
    </script>
  </body>
</html>
```

## How to use it

- **Change the colour:** `colorScheme("#6750A4")`, with any colour you like. Add a second one if you want: `colorScheme("green", "orange")`.
- **Take the colour from a picture:** `colorSchemeImg("photo.jpg")`.
- **Switch between light and dark:** `toggleDarkMode()`.
- **Open a dialog:** `openDialog("my-dialog")`.
- **Use the colours in your own CSS:** `var(--primary-40)`, `var(--neutral-90)` and so on.

## Questions

**Do I need React, or to install something?** No. It's plain CSS and JavaScript.

**Where are the icons?** They're Google's [Material Symbols](https://fonts.google.com/icons). Add this to your `<head>`, and write
`<i class="material-symbols-rounded">home</i>`:

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200" />
```

**Why doesn't the colour of my picture work?** The browser has to be allowed to read it. Use a picture from your own website.

**I only want the colours.** Use [monet](https://github.com/dejesusbg/monet). It works with Tailwind too.

**Is it made by Google?** No. It follows the ideas of [Material Design 3](https://m3.material.io), but it isn't official.

## Want to help?

[Open an issue](https://github.com/dejesusbg/md3/issues) if a component looks wrong or is missing.

Made with md3: [notes](https://github.com/dejesusbg/notes) · [bulls and cows](https://github.com/dejesusbg/bulls-and-cows) · [acme](https://github.com/dejesusbg/acme-voting) · [MIT license](LICENSE)
