# CS50W Project 0: Search

A simple front-end clone of Google Search, Image Search, and Advanced Search built with HTML and CSS.

## Pages

- `index.html` - Main Google Search page with links to Image Search and Advanced Search.
- `image.html` - Google Image Search page with a link back to Google Search.
- `advanced.html` - Google Advanced Search page with four stacked filter fields.
- `styles.css` - Shared stylesheet for layout, colors, and buttons.

## Features

- Centered rounded search bar matching Google's layout.
- Standard Google Search using the `q` query parameter.
- "I'm Feeling Lucky" button using the `btnI` parameter.
- Image Search sending `tbm=isch` to Google Images.
- Advanced Search supporting all four fields (`as_q`, `as_epq`, `as_oq`, `as_eq`) with a blue submit button.
- Top-right navigation links on every page.
