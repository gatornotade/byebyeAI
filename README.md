# ByeByeAI

A standalone userscript that removes AI-generated summaries and answer cards from search engine results and forces Google Search into Web-only mode.

---

## Features

* **Google Web Mode:** Enforces the Web-only parameter `udm=14` on Google search URLs when a query is present.
* **Engine-Specific Cleanup:** Includes selectors for Google, Bing/Copilot, DuckDuckGo, Brave Search, Yahoo, and Ecosia.
* **Early CSS Defusal:** Injects display and overflow rules at `document-start` to hide known AI overview containers.
* **Dynamic DOM Removal:** Uses a `MutationObserver` to remove AI summary elements as they are inserted.
* **Zero Permissions:** Runs with no userscript grants or third-party dependencies.

---

## How It Works

```mermaid
flowchart TD
    Start["Page Navigation"] --> Google{"Google Search URL?"}
    Google -->|YES| Query{"Has Query & No udm/tbm?"}
    Query -->|YES| Web["Add udm=14 & Reload"]
    Query -->|NO| CSS["Inject AI Selector CSS"]
    Google -->|NO| CSS
    CSS --> Observe["Observe DOM Mutations"]
    Observe --> Match{"Element Matches AI Selector?"}
    Match -->|YES| Remove["Hide or Remove Element"]
    Match -->|NO| Pass["Leave Element Unchanged"]
```

---

## Installation

1. Install [Tampermonkey](https://www.tampermonkey.net/) or [Violentmonkey](https://violentmonkey.github.io/) for your browser.
2. Open [`ByeByeAI.userscripts.js`](./ByeByeAI.userscripts.js).
3. Select **Raw** in GitHub and confirm installation in your userscript manager.

Direct userscript URL:

```text
https://raw.githubusercontent.com/gatornotade/byebyeAI/main/ByeByeAI.userscripts.js
```

---

## Configuration & Metadata

```javascript
// ==UserScript==
// @name         Universal AI Search Cleaner (ByeByeAI)
// @namespace    https://github.com/gatornotade
// @version      2.0.0
// @description  Forces Google Web Mode (udm=14) and strips AI summaries across all search engines.
// @match        *://*/*
// @run-at       document-start
// @grant        none
// ==/UserScript==
```

---

## Privacy

ByeByeAI does not make network requests and does not collect, store, or transmit search data. It only reads the current URL and modifies matching page elements.

---

## Limitations

Search engines frequently change their markup. AI panels may remain visible if they use selectors not currently recognized by the script. Existing `udm` or `tbm` parameters are left unchanged.

---

## License

Distributed under the [Apache License 2.0](./LICENSE).
