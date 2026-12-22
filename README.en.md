# ⛺ What should I pack for the trip?

[🇬🇷 Ελληνικά](README.md) · 🇬🇧 English

A page for scouts and parents: pick a trip and see **what you need to bring** and **where each item goes in your backpack**.

🌐 **Visit the page:** [e-efodia.gr](https://e-efodia.gr)

> The page itself is in Greek.

---

## ✨ Features

- **Packing list per trip**, grouped into categories: Uniform, Clothing, Sleeping, Cooking & eating, Hygiene, Optional.
- **Animated backpack**: tap any part of it (lid, side pockets, bottom, etc.) to see what goes there and why.
- **Summit pack**: on trips that need it, a small daypack appears next to the big backpack.
- **Check-off list**: tick what you've packed and the item "drops" into the backpack. Once everything is packed, the zipper closes 🎉.
- **"My own items"**: add your own items to the list.
- **Copy list**: copy the list to send it in a message.
- Checkmarks are saved **only on your own device**.
- **Visit statistics**: measured with Google Analytics, which uses cookies. It starts **only if you press "Συμφωνώ" (I agree)**, and the page works normally without it. You can change your mind at any time from "🍪 Ρυθμίσεις cookies" (cookie settings) at the bottom of the page.

## 🎒 Trips

| Button | Key in the code | Status |
|---|---|---|
| ☀️ One-day trip (Μονοήμερο) | `day` | 🔒 closed |
| 🍂 Two-day trip, autumn / winter (Διήμερο φθινόπωρο / χειμώνας) | `d2fw` | 🔒 closed |
| ❄️ Winter trip (Χειμερινή εκδρομή) | `winter` | ✅ open |
| 🐣 Easter trip (Πασχαλινή εκδρομή) | `easter` | 🔒 closed |
| 🌸 Two-day trip, spring (Διήμερο άνοιξη) | `d2sp` | 🔒 closed |
| 🌞 Two-day trip, summer (Διήμερο καλοκαίρι) | `d2su` | 🔒 closed |
| 🏕️ Summer camp (Κατασκήνωση) | `camp` | 🔒 closed |

The **two-day autumn / winter trip** and the **winter trip** follow the group's official packing sheets exactly.

---

## 🛠️ How to edit the page

The whole page is **a single file**: `index.html`. Open it in VS Code and search with **Ctrl+F**:

### Open / close a trip button
```js
const OPEN_TRIPS = ['winter'];
```
Add or remove keys from the table above, e.g. `['winter', 'day']`.

### Change the items
| Trip | Search for |
|---|---|
| Winter trip | `const W_ITEMS` |
| Two-day autumn / winter trip | `const D2_ITEMS` |
| All other trips | `const ITEMS` |

Each item is one line:
```js
{c:'clothes', z:'front', e:'🧦', t:'Κάλτσες', q:'x5', note:'Ζεστές'},
```
- `c` → category: `uniform`, `clothes`, `sleep`, `food`, `hygiene`, `gear`, `optional`
- `z` → spot in the backpack: `lid`, `front` (light items), `middle` (heavy items, against your back), `bottom`, `side` (side pockets), `outside` (sleeping mat), `daypack` (summit pack), `wear` (you wear it)
- `e` → emoji
- `t` → name
- `q` → quantity *(optional)*
- `note` → small note underneath *(optional)*

### Change the Tips text
Search for `id="tipsW"` (winter trip) or `id="tipsD2"` (two-day trip).

---

## 🚀 Publishing changes

**From the GitHub website:**
1. **Add file → Upload files**
2. Drag in the new `index.html`
3. **Commit changes**

**Or from the terminal:**
```bash
git add index.html
git commit -m "Update packing list"
git push
```

Changes go live on [e-efodia.gr](https://e-efodia.gr) within 1–2 minutes. If you still see the old version, press **Ctrl+Shift+R**.

## 🌍 Hosting

- **GitHub Pages** from the `main` branch, `/ (root)` folder
- **Domain:** `e-efodia.gr` (Papaki), with HTTPS

---

Be prepared! ⚜️
