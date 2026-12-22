# Link Portal

A lightweight static link portal that lists tools and server information in a compact, searchable UI.

Live site: https://benmullaney.github.io/link-portal/

## Features

- Single-file static site (`index.html`)
- Responsive layout using **Bootstrap 5**
- Client-side search and highlighting using **mark.js** (press `/` to focus search)
- Simple, themeable CSS variables in `:root`

## Usage

- Open `index.html` directly in your browser.
- Or serve locally with a simple HTTP server (recommended for correct favicon/CORS behavior):

  ```bash
  python -m http.server 8000
  # then open http://localhost:8000/
  ```

- Search: type terms to filter and highlight matching cards; press `/` to focus the search box.

## Development

- Edit links in the `card-grid` sections in `index.html`.
- Change colors or theme by editing CSS variables at the top of the file (`:root`).
- Dependencies: none required to run; `mark.js` and Bootstrap are included via CDN in the file.

## Contributing

PRs and issues are welcome — keep changes small and descriptive.

## License

No license specified. Add a `LICENSE` file if you want to choose an open-source license.
