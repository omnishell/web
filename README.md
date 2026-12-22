```python
                         /00
                        | 00
 /00  /00  /00  /000000 | 0000000
| 00 | 00 | 00 /00__  00| 00__  00
| 00 | 00 | 00| 00000000| 00  \ 00
| 00 | 00 | 00| 00_____/| 00  | 00
|  00000/0000/|  0000000| 0000000/
 \_____/\___/  \_______/|_______/
```

# About

`web` is a browser, bookmark, protocol, and search engine management tool for the [Omni framework](https://github.com/omnishell/omni). It provides environment-scoped browsers, hierarchical dot-completed bookmarks, protocol policies, and custom search engines.

# Install

## Dependencies

- `bash`
- `awk`
- A browser command (for example `firefox`, `chromium`) or `xdg-open`

## Installation

```bash
omni providers install omni
omni tools use web --provider omni
```

# Basic Usage

```bash
# Register a browser and a bookmark
web browsers set firefox -p "firefox --private-window"
wa dev github https://github.com

# Open the bookmark
w dev github

# Search the web
ws bash associative arrays
```

# Docs

For more details, see [docs/](docs/) or execute `omni doc web`.
