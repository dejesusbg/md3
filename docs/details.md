# Every component

[Back to the README](../README.md)

`md3` provides the HTML structure and CSS classes for a wide variety of Material components. The necessary JavaScript for interactive components is included in `material-you.js`.

| Component                 | Class/Element                |
| ------------------------- | ---------------------------- |
| **Buttons**               | `.md3-btn`                   |
| – Elevated | `.md3-btn--elevated`         |
| – Filled   | `.md3-btn--filled`           |
| – Tonal    | `.md3-btn--filled-tonal`     |
| – Outlined | `.md3-btn--outlined`         |
| – Text     | `.md3-btn--text`             |
| – Icon     | `.md3-btn--icon`             |
| **Floating Action Button** | `.md3-btn--fab`              |
| **Cards**                 | `.md3-card`                  |
| **Chips**                 | `.md3-chip`                  |
| **Dialogs**               | `<dialog class="md3-dialog">` |
| **Menus**                 | `.md3-menu`                  |
| **Navigation Bar**        | `.md3-nav`                   |
| **Navigation Drawer**     | `.md3-drawer`                |
| **Top App Bar**           | `.md3-topbar`                |
| **Snackbars**             | `.md3-snackbar`              |
| **Inputs**                | `.md3-input--*`              |
| **Tables**                | `.md3-table`                 |

## Examples

### Cards

![Card](../preview/card.png)

```html
<div class="md3-card md3-card--outlined">
    <img class="md3-card__media" src="path/to/image.jpg">
    <span class="md3-card__headline">Headline</span>
    <span class="md3-card__subhead">Subhead</span>
    <p class="md3-card__text">
        This is the supporting text for the card, providing more details.
    </p>
    <button class="md3-btn md3-btn--text md3-card__btn">Action</button>
</div>
```

### Dialogs

Use the `openDialog('dialog-id')` function to open a dialog.

![Dialog](../preview/dialog.png)

```html
<!-- Button to open the dialog -->
<button class="md3-btn md3-btn--filled" onclick="openDialog('my-dialog')">Open Dialog</button>

<!-- Dialog element -->
<dialog class="md3-dialog" id="my-dialog">
    <span class="md3-dialog__headline">Dialog Title</span>
    <p class="md3-dialog__text">
        This is the content of the dialog. You can put any text or elements here.
    </p>
    <div class="md3-dialog__btn">
        <button class="md3-btn md3-btn--text" onclick="closeDialog()">Action 1</button>
        <button class="md3-btn md3-btn--text" onclick="closeDialog()">Action 2</button>
    </div>
</dialog>
```

### Menus

Attach a menu to a trigger element using the `click` or `contextmenu` attribute.

![Menu](../preview/menu.png)

```html
<!-- Trigger button -->
<button class="md3-btn md3-btn--icon" click="my-menu">
    <i class="material-symbols-rounded">more_vert</i>
</button>

<!-- Menu element -->
<div class="md3-menu" id="my-menu">
    <a href="#"><div class="md3-menu__item">Item 1</div></a>
    <a href="#"><div class="md3-menu__item">Item 2</div></a>
    <hr class="md3-menu__divider">
    <div class="md3-menu__item" disabled="true">Disabled Item</div>
</div>
```

### Navigation Bar

The navigation bar automatically adapts from a bottom bar on mobile to a side rail on larger screens.

![Navbar](../preview/navbar.png)

```html
<div class="md3-nav">
  <input type="radio" name="nav-group" id="nav-1" class="md3-nav__item-radio" checked>
  <a href="#page1" class="md3-nav__item">
      <label for="nav-1" class="md3-nav__item__label">
          <i class="material-symbols-rounded md3-nav__item__icon">home</i>
          <span class="md3-nav__item__text">Home</span>
      </label>
  </a>

  <input type="radio" name="nav-group" id="nav-2" class="md3-nav__item-radio">
  <a href="#page2" class="md3-nav__item">
      <label for="nav-2" class="md3-nav__item__label">
          <i class="material-symbols-rounded md3-nav__item__icon">explore</i>
          <span class="md3-nav__item__text">Explore</span>
      </label>
  </a>
</div>
```
