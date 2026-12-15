<p align="center">
  <img src="elements/filtreur.png" alt="Filtreur.js">
</p>

# Filtreur.js

Declarative user interface library for filtering elements on a web page.

## Demo & Documentation

Visit [**achrafkassioui.com/filtreur**](https://www.achrafkassioui.com/filtreur/).

## Change Log

### 0.92

- Added macOS Command modifier exception to keyboard shortcuts.
- Keyboard shortcuts ignore held keys and typing in fields.

### 0.9 beta

- First public version.

## To Do

- Feature: `filtreur.url` in the form of `?collection=filter`. It would support history, reload maintaining scroll position, and maybe multiple filters.
- Bug: on the Reading List page, clicking multiple filters in a row sometimes shows nothing.
- Refactor: sanitize() and getKeyboardShortcuts().
- Bug: hitting Escape to unfilter a select box does not always select the "all" option.
- Maybe: add `unselected_filter` CSS class?
- Maybe: should controls accept multiple filters?
- Better filter matching. For example, "programming" and "pro" should not be both selected.

## License

Filtreur.js is published under the [GNU General Public License](https://www.gnu.org/licenses/gpl-3.0.en.html).
