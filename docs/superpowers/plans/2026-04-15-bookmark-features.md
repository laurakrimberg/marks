# Bookmark Manager — Feature Expansion Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add categories, search, filtering, grouped display, and inline editing to the single-page bookmark manager, all persisted in localStorage.

**Architecture:** A central `state` object drives all rendering. Two localStorage keys — `marks_v1` (bookmarks) and `marks_cats` (categories). All state mutations call `render()` which rebuilds the UI from scratch. Inline edit mode replaces a card with an edit form in-place. No build tools — single `index.html`.

**Tech Stack:** Vanilla HTML/CSS/JS, localStorage, Pixelify Sans + IBM Plex Mono (Google Fonts).

---

## File Structure

Only one file changes: `index.html`. Three logical sections:

| Section | What changes |
|---------|--------------|
| `<style>` | Add CSS for search input, category filter bar, group headers, edit card, delete-category button |
| `<body>` | Add search input to header, category filter bar, category `<select>` to form |
| `<script>` | Replace entire script with state-driven architecture |

---

## Task 1: State-driven storage layer

**Files:**
- Modify: `index.html` — replace `<script>` block

- [ ] **Step 1: Replace the entire `<script>` block** with the new foundation

```javascript
// ── Constants ──────────────────────────────────────────────
const KEYS = { bookmarks: 'marks_v1', categories: 'marks_cats' };

// ── State ───────────────────────────────────────────────────
const state = {
  bookmarks:  [],   // { id, title, url, category, createdAt }
  categories: [],   // string[]
  filter:     null, // null = "All" | category name string
  search:     '',
  editingId:  null,
};

// ── Persistence ─────────────────────────────────────────────
function loadAll() {
  try { state.bookmarks  = JSON.parse(localStorage.getItem(KEYS.bookmarks))  || []; } catch { state.bookmarks  = []; }
  try { state.categories = JSON.parse(localStorage.getItem(KEYS.categories)) || []; } catch { state.categories = []; }
  // Migrate old bookmarks that lack category/createdAt
  state.bookmarks = state.bookmarks.map(b => ({ createdAt: Date.now(), category: null, ...b }));
}

function saveBookmarks()  { localStorage.setItem(KEYS.bookmarks,  JSON.stringify(state.bookmarks));  }
function saveCategories() { localStorage.setItem(KEYS.categories, JSON.stringify(state.categories)); }

// ── Bookmark CRUD ────────────────────────────────────────────
function genId() { return Date.now().toString(36) + Math.random().toString(36).slice(2); }

function addBookmark(title, url, category) {
  state.bookmarks.unshift({ id: genId(), title, url, category: category || null, createdAt: Date.now() });
  saveBookmarks();
}

function updateBookmark(id, title, url, category) {
  const b = state.bookmarks.find(b => b.id === id);
  if (!b) return;
  b.title = title; b.url = url; b.category = category || null;
  saveBookmarks();
}

function deleteBookmark(id) {
  state.bookmarks = state.bookmarks.filter(b => b.id !== id);
  saveBookmarks();
}

// ── Category CRUD ────────────────────────────────────────────
function addCategory(name) {
  const t = name.trim();
  if (!t || state.categories.includes(t)) return false;
  state.categories.push(t);
  saveCategories();
  return true;
}

function deleteCategory(name) {
  state.categories = state.categories.filter(c => c !== name);
  state.bookmarks  = state.bookmarks.map(b => b.category === name ? { ...b, category: null } : b);
  if (state.filter === name) state.filter = null;
  saveBookmarks();
  saveCategories();
}

// ── Filter / search helpers ───────────────────────────────────
function filteredBookmarks() {
  return state.bookmarks.filter(b => {
    const matchesCat    = state.filter === null || b.category === state.filter;
    const q             = state.search.toLowerCase();
    const matchesSearch = !q || b.title.toLowerCase().includes(q) || b.url.toLowerCase().includes(q);
    return matchesCat && matchesSearch;
  });
}

function groupByCategory(items) {
  const map = new Map();
  state.categories.forEach(c => map.set(c, []));
  map.set(null, []);
  items.forEach(b => {
    const key = state.categories.includes(b.category) ? b.category : null;
    map.get(key).push(b);
  });
  return [...map.entries()]
    .map(([cat, list]) => ({ category: cat, label: cat ?? 'Uncategorized', items: list }))
    .filter(g => g.items.length > 0);
}

// ── Utils ─────────────────────────────────────────────────────
function normalizeUrl(s) {
  const t = s.trim();
  return /^https?:\/\//i.test(t) ? t : 'https://' + t;
}
function validUrl(s)  { try { return Boolean(new URL(s)); } catch { return false; } }
function safeUrl(s)   { return /^javascript:/i.test(s.trim()) ? '#' : s; }
function domain(url)  { try { return new URL(url).hostname.replace(/^www\./, ''); } catch { return ''; } }
function esc(s) {
  return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}

// ── Toast ──────────────────────────────────────────────────────
let toastTimer;
function toast(msg) {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 1900);
}
```

- [ ] **Step 2: Open `index.html` in the browser. Open devtools console. Verify no errors.**

- [ ] **Step 3: In the console, run the smoke test:**

```javascript
// paste these lines one at a time
loadAll();
addBookmark('Test', 'https://example.com', null);
console.log(state.bookmarks); // should show 1 item
addCategory('Work');
console.log(state.categories); // should show ['Work']
deleteCategory('Work');
console.log(state.categories); // should show []
console.log(state.bookmarks[0].category); // should be null
```

- [ ] **Step 4: Commit**

```bash
git init   # skip if already a git repo
git add index.html
git commit -m "refactor: state-driven storage with category + search support"
```

---

## Task 2: Update HTML structure

**Files:**
- Modify: `index.html` — `<body>` section

- [ ] **Step 1: Update the header to include a search input**

Replace:
```html
<div class="hdr-row">
  <h1>Marks</h1>
  <span class="badge" id="count"></span>
</div>
```

With:
```html
<div class="hdr-row">
  <h1>Marks</h1>
  <div class="hdr-right">
    <div class="search-wrap">
      <span class="search-icon">⌕</span>
      <input id="search" type="text" placeholder="Search..." autocomplete="off">
    </div>
    <span class="badge" id="count"></span>
  </div>
</div>
```

- [ ] **Step 2: Add the category filter bar between the header rule and the form card**

```html
<!-- insert after <div class="rule"></div> -->
<div class="cat-bar" id="cat-bar"></div>
```

- [ ] **Step 3: Add a category `<select>` to the add form** (insert after the URL field group):

```html
<div class="field">
  <label for="inp-cat">Category</label>
  <select id="inp-cat">
    <option value="">— None —</option>
  </select>
</div>
```

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add search input, category filter bar, category select to form"
```

---

## Task 3: CSS for new elements

**Files:**
- Modify: `index.html` — `<style>` block

- [ ] **Step 1: Update `.hdr-row` and add `.hdr-right`**

Replace the existing `.hdr-row` rule with:
```css
.hdr-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 10px;
  gap: 12px;
}

.hdr-right {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}
```

- [ ] **Step 2: Add search input styles**

```css
.search-wrap {
  position: relative;
  display: flex;
  align-items: center;
}
.search-icon {
  position: absolute;
  left: 8px;
  color: var(--muted);
  font-size: 0.85rem;
  pointer-events: none;
}
#search {
  background: var(--card);
  border: var(--bw) solid var(--ink);
  box-shadow: var(--sh-sm);
  padding: 6px 10px 6px 26px;
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.7rem;
  color: var(--ink);
  outline: none;
  width: 170px;
  transition: box-shadow 100ms, width 180ms;
}
#search::placeholder { color: var(--muted); opacity: 0.45; }
#search:focus { box-shadow: 3px 3px 0 var(--accent); width: 210px; }
```

- [ ] **Step 3: Add category filter bar + pill styles**

```css
.cat-bar {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 8px;
  margin-bottom: 24px;
  min-height: 32px;
}
.cat-pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.6rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 5px 10px;
  border: var(--bw) solid var(--ink);
  box-shadow: var(--sh-sm);
  background: var(--card);
  color: var(--ink);
  cursor: pointer;
  transition: transform 80ms, box-shadow 80ms, background 80ms;
  user-select: none;
}
.cat-pill:hover  { transform: translate(-1px,-1px); box-shadow: var(--sh); }
.cat-pill:active { transform: translate(2px,2px); box-shadow: none; }
.cat-pill.active { background: var(--accent); color: #fff; }
.cat-pill-count {
  background: rgba(0,0,0,.1);
  padding: 1px 5px;
  font-size: 0.52rem;
}
.cat-pill.active .cat-pill-count { background: rgba(255,255,255,.25); }
.cat-pill-del {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 13px;
  height: 13px;
  font-size: 0.72rem;
  line-height: 1;
  margin-left: 1px;
  opacity: 0;
  transition: opacity 100ms;
}
.cat-pill:hover .cat-pill-del { opacity: 0.55; }
.cat-pill-del:hover             { opacity: 1 !important; }
.btn-add-cat {
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.6rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 5px 10px;
  border: var(--bw) dashed rgba(0,0,0,.25);
  background: transparent;
  color: var(--muted);
  cursor: pointer;
  transition: border-color 100ms, color 100ms;
}
.btn-add-cat:hover { border-color: var(--ink); color: var(--ink); }
```

- [ ] **Step 4: Add `<select>` styles**

```css
.field select {
  width: 100%;
  background: #F8F7F3;
  border: var(--bw) solid rgba(0,0,0,.18);
  padding: 9px 11px;
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.85rem;
  font-weight: 300;
  color: var(--ink);
  outline: none;
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='8' viewBox='0 0 12 8'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%23888' stroke-width='1.5' fill='none'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 10px center;
  transition: border-color 120ms, box-shadow 120ms;
}
.field select:focus { border-color: var(--accent); box-shadow: 3px 3px 0 var(--accent); }
```

- [ ] **Step 5: Add category group header styles**

```css
.cat-group        { margin-bottom: 24px; }
.cat-group-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 8px;
}
.cat-group-name {
  font-family: 'Pixelify Sans', sans-serif;
  font-size: 0.82rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  text-transform: uppercase;
  color: var(--muted);
  display: flex;
  align-items: center;
  gap: 8px;
}
.cat-group-name::before {
  content: '';
  display: inline-block;
  width: 9px; height: 9px;
  background: var(--accent);
  border: var(--bw) solid var(--ink);
}
.cat-group-count {
  font-size: 0.57rem;
  color: var(--muted);
  opacity: 0.55;
  letter-spacing: 0.06em;
}
.cat-group-items { display: flex; flex-direction: column; gap: 8px; }
```

- [ ] **Step 6: Add edit button styles (to be added to existing `.card-del` section)**

```css
.card-edit {
  flex-shrink: 0;
  opacity: 0;
  transition: opacity 120ms;
  margin-right: 4px;
}
.card:hover .card-edit { opacity: 1; }
.btn-edit {
  width: 28px; height: 28px;
  display: flex; align-items: center; justify-content: center;
  background: transparent;
  border: var(--bw) solid rgba(0,0,0,.18);
  box-shadow: 2px 2px 0 rgba(0,0,0,.12);
  color: var(--muted);
  cursor: pointer;
  font-size: 0.68rem;
  transition: background 100ms, border-color 100ms, color 100ms, transform 80ms, box-shadow 80ms;
}
.btn-edit:hover  { background: rgba(43,94,255,.07); border-color: var(--accent); color: var(--accent); }
.btn-edit:active { transform: translate(2px,2px); box-shadow: none; }
```

- [ ] **Step 7: Add inline edit card styles**

```css
.card-editing {
  background: var(--card);
  border: var(--bw) solid var(--accent);
  box-shadow: 4px 4px 0 var(--accent);
  padding: 16px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.edit-row   { display: flex; gap: 10px; align-items: flex-start; }
.edit-field { flex: 1; }
.edit-field label {
  display: block;
  font-size: 0.6rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 4px;
}
.edit-field input,
.edit-field select {
  width: 100%;
  background: #F8F7F3;
  border: var(--bw) solid rgba(0,0,0,.18);
  padding: 7px 9px;
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.8rem;
  font-weight: 300;
  color: var(--ink);
  outline: none;
  appearance: none;
  transition: border-color 100ms, box-shadow 100ms;
}
.edit-field input:focus,
.edit-field select:focus { border-color: var(--accent); box-shadow: 2px 2px 0 var(--accent); }
.edit-actions { display: flex; gap: 8px; justify-content: flex-end; }
.btn-edit-save {
  background: var(--accent);
  border: var(--bw) solid var(--ink);
  box-shadow: var(--sh-sm);
  color: #fff;
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.62rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 6px 14px;
  cursor: pointer;
  transition: transform 80ms, box-shadow 80ms;
}
.btn-edit-save:hover  { transform: translate(-1px,-1px); box-shadow: var(--sh); }
.btn-edit-save:active { transform: translate(2px,2px);   box-shadow: none; }
.btn-edit-cancel {
  background: transparent;
  border: var(--bw) solid rgba(0,0,0,.2);
  box-shadow: var(--sh-sm);
  color: var(--muted);
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.62rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  padding: 6px 14px;
  cursor: pointer;
  transition: transform 80ms, box-shadow 80ms, border-color 80ms, color 80ms;
}
.btn-edit-cancel:hover  { border-color: var(--ink); color: var(--ink); transform: translate(-1px,-1px); box-shadow: var(--sh); }
.btn-edit-cancel:active { transform: translate(2px,2px); box-shadow: none; }
```

- [ ] **Step 8: Add no-results state styles**

```css
.no-results {
  background: var(--card);
  border: var(--bw) solid var(--ink);
  box-shadow: var(--sh);
  text-align: center;
  padding: 40px 20px;
}
.no-results-h {
  font-family: 'Pixelify Sans', sans-serif;
  font-size: 1rem;
  font-weight: 600;
  color: var(--muted);
  margin-bottom: 4px;
}
.no-results-s { font-size: 0.62rem; color: var(--muted); opacity: 0.55; letter-spacing: 0.04em; }
```

- [ ] **Step 9: Reload browser. Verify layout looks correct (no broken styles).**

- [ ] **Step 10: Commit**

```bash
git add index.html
git commit -m "feat: CSS for search, filter bar, grouped list, inline edit, no-results"
```

---

## Task 4: Render functions

**Files:**
- Modify: `index.html` — `<script>` block (append after Task 1 code)

- [ ] **Step 1: Add `renderCategoryBar()`**

```javascript
function renderCategoryBar() {
  const bar = document.getElementById('cat-bar');

  // Counts per category (search-aware but filter-unaware, for pill badges)
  const searchFiltered = state.bookmarks.filter(b => {
    const q = state.search.toLowerCase();
    return !q || b.title.toLowerCase().includes(q) || b.url.toLowerCase().includes(q);
  });
  const counts = new Map();
  counts.set('__all__', searchFiltered.length);
  state.categories.forEach(c => counts.set(c, searchFiltered.filter(b => b.category === c).length));

  const pills = [
    `<button class="cat-pill${state.filter === null ? ' active' : ''}" data-filter="__all__">
       All <span class="cat-pill-count">${counts.get('__all__')}</span>
     </button>`,
    ...state.categories.map(c =>
      `<button class="cat-pill${state.filter === c ? ' active' : ''}" data-filter="${esc(c)}">
         ${esc(c)}
         <span class="cat-pill-count">${counts.get(c) ?? 0}</span>
         <span class="cat-pill-del" data-del-cat="${esc(c)}" title="Delete category">×</span>
       </button>`
    ),
    `<button class="btn-add-cat" id="btn-add-cat">+ Category</button>`,
  ];

  bar.innerHTML = pills.join('');
}
```

- [ ] **Step 2: Add `renderCategoryOptions(selectId)`**

```javascript
function renderCategoryOptions(selectId) {
  const sel = document.getElementById(selectId);
  if (!sel) return;
  const current = sel.value;
  sel.innerHTML =
    `<option value="">— None —</option>` +
    state.categories.map(c =>
      `<option value="${esc(c)}"${current === c ? ' selected' : ''}>${esc(c)}</option>`
    ).join('');
  if (current && state.categories.includes(current)) sel.value = current;
}
```

- [ ] **Step 3: Add `renderBookmarkCard(b)` — normal card HTML**

```javascript
function renderBookmarkCard(b) {
  const dom = domain(b.url);
  return `
    <div class="card" data-id="${esc(b.id)}">
      <div class="card-body">
        <a class="card-title" href="${esc(safeUrl(b.url))}" target="_blank" rel="noopener noreferrer">${esc(b.title)}</a>
        <div class="card-meta">
          <span class="card-url">${esc(b.url)}</span>
          ${dom ? `<span class="card-domain">${esc(dom)}</span>` : ''}
        </div>
      </div>
      <div class="card-edit">
        <button class="btn-edit" data-id="${esc(b.id)}" aria-label="Edit ${esc(b.title)}">✎</button>
      </div>
      <div class="card-del">
        <button class="btn-del" data-id="${esc(b.id)}" aria-label="Delete ${esc(b.title)}">✕</button>
      </div>
    </div>`;
}
```

- [ ] **Step 4: Add `renderEditCard(b)` — inline edit form HTML**

```javascript
function renderEditCard(b) {
  return `
    <div class="card-editing" data-id="${esc(b.id)}">
      <div class="edit-row">
        <div class="edit-field">
          <label>Title</label>
          <input class="edit-title" value="${esc(b.title)}" placeholder="Title">
        </div>
        <div class="edit-field" style="max-width:180px">
          <label>Category</label>
          <select class="edit-cat">
            <option value="">— None —</option>
            ${state.categories.map(c =>
              `<option value="${esc(c)}"${b.category === c ? ' selected' : ''}>${esc(c)}</option>`
            ).join('')}
          </select>
        </div>
      </div>
      <div class="edit-row">
        <div class="edit-field">
          <label>URL</label>
          <input class="edit-url" value="${esc(b.url)}" placeholder="https://">
        </div>
      </div>
      <div class="edit-actions">
        <button class="btn-edit-cancel" data-id="${esc(b.id)}">Cancel</button>
        <button class="btn-edit-save"   data-id="${esc(b.id)}">Save →</button>
      </div>
    </div>`;
}
```

- [ ] **Step 5: Add `updateCount()` and main `render()`**

```javascript
function updateCount() {
  const n = state.bookmarks.length;
  document.getElementById('count').textContent = n === 1 ? '1 saved' : `${n} saved`;
}

function render() {
  updateCount();
  renderCategoryBar();
  renderCategoryOptions('inp-cat');

  const items = filteredBookmarks();
  const list  = document.getElementById('list');

  if (state.bookmarks.length === 0) {
    list.innerHTML = `
      <div class="empty">
        <div class="empty-h">Nothing saved yet</div>
        <div class="empty-s">Add your first bookmark above</div>
      </div>`;
    return;
  }

  if (items.length === 0) {
    const msg = state.search
      ? `Nothing matches "${esc(state.search)}"`
      : 'No bookmarks in this category';
    list.innerHTML = `
      <div class="no-results">
        <div class="no-results-h">No results</div>
        <div class="no-results-s">${msg}</div>
      </div>`;
    return;
  }

  // Grouped when showing All with no search; flat otherwise
  const grouped = state.filter === null && !state.search;

  if (grouped) {
    const groups = groupByCategory(items);
    list.innerHTML = groups.map(g => `
      <div class="cat-group">
        <div class="cat-group-header">
          <span class="cat-group-name">${esc(g.label)}</span>
          <span class="cat-group-count">${g.items.length} bookmark${g.items.length !== 1 ? 's' : ''}</span>
        </div>
        <div class="cat-group-items">
          ${g.items.map(b => b.id === state.editingId ? renderEditCard(b) : renderBookmarkCard(b)).join('')}
        </div>
      </div>`).join('');
  } else {
    list.innerHTML = `
      <div class="cat-group-items">
        ${items.map(b => b.id === state.editingId ? renderEditCard(b) : renderBookmarkCard(b)).join('')}
      </div>`;
  }
}
```

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: render functions — grouped list, inline edit, search/filter"
```

---

## Task 5: Wire up all events

**Files:**
- Modify: `index.html` — `<script>` block (append after Task 4 code)

- [ ] **Step 1: Wire up the add form**

```javascript
document.getElementById('form').addEventListener('submit', e => {
  e.preventDefault();
  const tEl  = document.getElementById('inp-title');
  const uEl  = document.getElementById('inp-url');
  const cEl  = document.getElementById('inp-cat');
  const errT = document.getElementById('err-title');
  const errU = document.getElementById('err-url');

  const title = tEl.value.trim();
  const url   = normalizeUrl(uEl.value);
  const cat   = cEl.value || null;
  let ok = true;

  if (!title)                              { errT.classList.add('show'); if (ok) tEl.focus(); ok = false; }
  else                                       errT.classList.remove('show');
  if (!uEl.value.trim() || !validUrl(url)) { errU.classList.add('show'); if (ok) uEl.focus(); ok = false; }
  else                                       errU.classList.remove('show');
  if (!ok) return;

  addBookmark(title, url, cat);
  tEl.value = ''; uEl.value = ''; cEl.value = '';
  tEl.focus();
  render();
  toast('Saved ✓');
});
```

- [ ] **Step 2: Wire up the search input**

```javascript
document.getElementById('search').addEventListener('input', e => {
  state.search = e.target.value;
  render();
});
```

- [ ] **Step 3: Wire up the category filter bar**

```javascript
document.getElementById('cat-bar').addEventListener('click', e => {
  // Delete category
  const delCat = e.target.closest('[data-del-cat]');
  if (delCat) {
    e.stopPropagation();
    const name  = delCat.dataset.delCat;
    const count = state.bookmarks.filter(b => b.category === name).length;
    const msg   = count > 0
      ? `Delete "${name}"? ${count} bookmark${count !== 1 ? 's' : ''} will move to Uncategorized.`
      : `Delete category "${name}"?`;
    if (confirm(msg)) { deleteCategory(name); render(); toast(`"${name}" deleted`); }
    return;
  }

  // Filter pill
  const pill = e.target.closest('.cat-pill');
  if (pill) {
    state.filter = pill.dataset.filter === '__all__' ? null : pill.dataset.filter;
    render();
    return;
  }

  // Add category
  if (e.target.closest('#btn-add-cat')) {
    const name = prompt('Category name:');
    if (!name || !name.trim()) return;
    if (!addCategory(name)) { toast('Already exists'); return; }
    render();
    toast(`"${name.trim()}" added`);
  }
});
```

- [ ] **Step 4: Wire up the bookmark list (edit / save / cancel / delete)**

```javascript
document.getElementById('list').addEventListener('click', e => {
  // Enter edit mode
  const editBtn = e.target.closest('.btn-edit');
  if (editBtn) {
    state.editingId = editBtn.dataset.id;
    render();
    // Focus first field of the edit card
    document.querySelector('.edit-title')?.focus();
    return;
  }

  // Cancel edit
  if (e.target.closest('.btn-edit-cancel')) {
    state.editingId = null;
    render();
    return;
  }

  // Save edit
  const saveBtn = e.target.closest('.btn-edit-save');
  if (saveBtn) {
    const id   = saveBtn.dataset.id;
    const card = saveBtn.closest('.card-editing');
    const title = card.querySelector('.edit-title').value.trim();
    const url   = normalizeUrl(card.querySelector('.edit-url').value);
    const cat   = card.querySelector('.edit-cat').value || null;

    if (!title || !validUrl(url)) { toast('Check title and URL'); return; }

    updateBookmark(id, title, url, cat);
    state.editingId = null;
    render();
    toast('Updated ✓');
    return;
  }

  // Delete
  const delBtn = e.target.closest('.btn-del');
  if (delBtn) {
    const id   = delBtn.dataset.id;
    const card = delBtn.closest('.card');
    if (!card) return;
    card.classList.add('out');
    card.addEventListener('animationend', () => {
      deleteBookmark(id);
      if (state.editingId === id) state.editingId = null;
      render();
      toast('Removed');
    }, { once: true });
  }
});
```

- [ ] **Step 5: Wire up Escape to cancel edit**

```javascript
document.addEventListener('keydown', e => {
  if (e.key === 'Escape' && state.editingId) {
    state.editingId = null;
    render();
  }
});
```

- [ ] **Step 6: Boot**

```javascript
loadAll();
render();
```

- [ ] **Step 7: Full end-to-end smoke test in browser:**
  1. Add a bookmark without category → appears under "Uncategorized"
  2. Add a category ("Work") via "+ Category" button
  3. Add a bookmark with "Work" category → appears under "Work" group
  4. Click "Work" filter pill → only Work bookmarks shown (flat, no group headers)
  5. Click "All" → grouped view returns
  6. Type in search → list filters live by title and URL
  7. Clear search → returns to grouped view
  8. Click edit (✎) on a bookmark → card becomes edit form, Title field focused
  9. Change title/URL/category → Save → card updates
  10. Press Escape → edit cancelled
  11. Delete a bookmark → card animates out
  12. Delete "Work" category → confirm dialog → its bookmarks move to Uncategorized

- [ ] **Step 8: Commit**

```bash
git add index.html
git commit -m "feat: wire up search, filter, add/edit/delete with categories"
```

---

## Summary of all new localStorage keys

| Key | Type | Shape |
|-----|------|-------|
| `marks_v1` | `JSON array` | `{ id, title, url, category: string\|null, createdAt: number }[]` |
| `marks_cats` | `JSON array` | `string[]` |

Existing `marks_v1` data is automatically migrated on first load (adds `category: null` and `createdAt` if missing).
