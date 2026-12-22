# Omni Web Manager (`web`)

# About

`web` is a browser, hierarchical bookmark (`marks`), URL protocol policy, and search engine manager for the [Omni Shell Framework](https://github.com/omnishell/omni). Configuration is scoped per Omni environment in `$OMNIRC`, allowing different workspaces (e.g., `main`, `work`, `research`) to maintain their own default browsers, bookmark hierarchies, allowed URL schemes, and custom search engines.

## Key Features

- **Environment-Scoped Browsers (`web browsers`)**: Register multiple browser commands (including private/incognito launch commands), switch default browsers per environment, and prune broken browser entries.
- **Hierarchical Dot-Completed Bookmarks (`web marks`)**: Store bookmarks with dot-separated namespaces (e.g., `dev.github`, `docs.bash`) that can be invoked or tab-completed as multi-word arguments (`w dev github`), optionally bound to a specific browser.
- **Protocol Allow/Deny Policy (`web protocols`)**: Control which URL schemes (`http`, `https`, `ftp`, `file`, etc.) are permitted to open in each environment.
- **Custom Search Engines (`web engines`)**: Define custom search URL templates using `...` as the query placeholder (with built-in support for `google`, `bing`, and `ddg`/`duckduckgo`).
- **Ergonomic Aliases**: Exports `w` (`web open`), `wa` (`web marks set`), `wd` (`web marks rm`), and `ws` (`web search`) with full tab completion.

---

# Install

## Via the Official `omni` Provider

```bash
omni providers install omni
omni tools use web --provider omni
```

## From a Local Directory

```bash
omni tools use -p /path/to/omni/web
```

## Directly from GitHub

```bash
omni tools use -u https://github.com/omnishell/web.git
```

---

# Usage

```bash
web <browsers|marks|protocols|engines|open|search> [subcommand] [options]
```

## Shell Aliases

| Alias | Equivalent Command | Description |
| :--- | :--- | :--- |
| `w` | `web open` | Open a bookmark or direct URL |
| `wa` | `web marks set` | Add or update a bookmark |
| `wd` | `web marks rm` | Delete a bookmark |
| `ws` | `web search` | Search using the active or specified search engine |

---

## 1. Managing Browsers (`web browsers`)

The first browser registered for an environment becomes its default browser.

```bash
# Register a browser (if -c/--command is omitted, <browser> binary name is used)
web browsers set <browser> [-c|--command <cmd>] [-p|--private <private_cmd>] [-e|--env <env>]

# List browsers for the current environment (* marks default; use la or -a for details/all envs)
web browsers ls [-e|--env <env>] [-a|--all]
web browsers la [-e|--env <env>] [-a|--all]

# Remove a registered browser
web browsers rm <browser> [-e|--env <env>]

# Remove any registered browsers whose executable is no longer installed in $PATH
web browsers prune [-e|--env <env>]
```

**Example:**

```bash
web browsers set firefox -c "firefox" -p "firefox --private-window"
web browsers set chromium -c "chromium" -p "chromium --incognito"
```

---

## 2. Managing Bookmarks (`web marks`)

Bookmarks support hierarchical names: passing multiple words like `dev github` automatically stores the bookmark as `dev.github` and enables multi-level tab completion.

```bash
# Add or update a bookmark (optionally pin it to a specific browser)
web marks set <name...> <url> [-b|--browser <browser>] [-e|--env <env>]
web marks set <name...> -u|--url <url> [-b|--browser <browser>] [-e|--env <env>]
wa <name...> <url>

# List all bookmarks in the environment
web marks ls [-e|--env <env>]

# Remove a bookmark
web marks rm <name...> [-e|--env <env>]
wd <name...>
```

**Examples:**

```bash
# Create hierarchical bookmarks under `dev`
wa dev github https://github.com
wa dev omni https://github.com/omnishell/omni -b firefox

# List bookmarks
web marks ls

# Remove a bookmark
wd dev github
```

---

## 3. Opening Bookmarks & URLs (`web open` / `w`)

Open a saved bookmark (using either dot notation or space-separated words) or a direct URL (checked against the environment's allowed protocols):

```bash
web open <mark_or_url...> [-b|--browser <browser>] [-e|--env <env>]
w <mark_or_url...> [-b|--browser <browser>] [-e|--env <env>]
```

**Examples:**

```bash
# Open a hierarchical bookmark using space-separated words (supports tab completion)
w dev omni

# Open using dot notation and override the browser
w dev.omni -b chromium

# Open a direct URL
w https://news.ycombinator.com
```

---

## 4. Search Engines & Searching (`web engines` & `web search` / `ws`)

Search engine URL templates use `...` as the placeholder where query terms (joined by `+`) are inserted. Built-in fallbacks are included for `google`, `bing`, and `ddg` (`duckduckgo`).

```bash
# Register a search engine (the first engine registered becomes the environment default)
web engines set <engine> -u|--url "<url_with_...>" [-e|--env <env>]

# List configured search engines (* marks default)
web engines ls [-e|--env <env>] [-a|--all]
web engines la [-e|--env <env>] [-a|--all]

# Remove a search engine
web engines rm <engine> [-e|--env <env>]

# Perform a web search
web search <query_terms...> [-s|--engine <engine>] [-b|--browser <browser>] [-e|--env <env>]
ws <query_terms...> [-s|--engine <engine>] [-b|--browser <browser>]
```

**Examples:**

```bash
# Set DuckDuckGo as the default engine and add GitHub code search
web engines set ddg -u "https://duckduckgo.com/?q=..."
web engines set gh -u "https://github.com/search?q=..."

# Search using the default engine
ws bash associative arrays

# Search using a specific engine and browser
ws -s gh omnishell -b firefox
```

---

## 5. Protocol Policies (`web protocols`)

By default, `http` and `https` are allowed. You can permit or block specific URL schemes per environment:

```bash
# Allow a protocol in the current (or target) environment
web protocols allow <protocol> [-e|--env <env>]

# Deny a protocol in the current (or target) environment
web protocols deny <protocol> [-e|--env <env>]
```

**Example:**

```bash
web protocols allow file
web protocols deny ftp
```
