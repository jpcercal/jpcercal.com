# Accessibility audit — jpcercal.com (top 10 issues)

Standard: WCAG 2.2 AA. Audited commit: `origin/main` @ `0de494132`.

Two passes:

1. **Live site** (`https://jpcercal.com`, PT and EN): axe-core 4.x via Playwright
   (Chromium), DOM/computed-style probes, keyboard tab-through, 320 px viewport, light
   and dark themes. Pages: home, post (`revisiting-the-layout-and-the-blog-project`),
   search, authors list, 404. Raw data: `data/axe-*.json`, `data/struct-*.json`,
   `data/audit-b.json`.
2. **Recheck on a local production build** of the same commit. It adds axe's
   `target-size` rule (off by default), the author, category, categories and tags
   pages, a 375 px viewport, and every English post with code. Every recipe below was
   then applied to that build and measured again: axe reports **0 violations** on all
   ten page types (desktop light, desktop dark, mobile light). Raw data:
   `data/recheck.json` (`before` / `withFixes`).

Screenshots: `evidence/`. In `data/axe-*.json` the `nodes` arrays are cut at 12 entries;
`count` is the real total.

**Not done:** no real screen reader (VoiceOver/NVDA), Safari or Firefox test.
Screen-reader statements come from Chromium's accessibility tree. No automated tool
proves accessibility.

Ranking = (user impact × how many pages are affected) ÷ fix cost.

## Summary

| # | Issue | Severity | WCAG | Scope |
|---|-------|----------|------|-------|
| 1 | No `<main>` landmark and no skip link | High | 2.4.1, 1.3.1 | every page |
| 2 | Search results are silent; input named only by its placeholder | High | 4.1.3, 3.3.2 | `/search/`, `/en/search/` |
| 3 | Secondary text fails contrast (3.03:1, 2.67:1) | High | 1.4.3 | home, lists, search, author, header |
| 4 | Links in post text: the non-colour cue is too faint (1.75:1) | Medium | 1.4.1 | all posts |
| 5 | Language switch: dead `href="#"`, bare "PT"/"EN" | Medium | 2.4.4, 3.1.2 | header, every page |
| 6 | Code blocks: line numbers are read aloud, focusable and indexed | Medium | 1.3.1, 1.3.2 | posts with code |
| 7 | Code blocks inherit the inline-code red; numbers and comments too dark | Medium | 1.4.3 | 30 of 33 EN posts with code |
| 8 | Stacked 22 px links | Medium | 2.5.8 | categories, tags and authors lists |
| 9 | Redundant cover alt; share links untranslated and open new tabs silently | Low | 1.1.1, 3.1.2, 3.2.5 (AAA, advisory) | cards, search results, posts |
| 10 | Headings: author page has no `h1`; flat 404 outline | Low–Medium | 1.3.1 | author page, 404 |

What passes (so nobody "fixes" it): `lang` on `<html>` is correct per locale; every
`<img>` has `alt`; the theme toggle has a name and a live status, and is a real
`<button>`; keyboard order follows visual order; focus is visible in both themes on the
header and card links (the theme toggle draws its ring on the inner track, so the
button's own `outline` reads as transparent); wide tables scroll in a labelled, focusable
wrapper; `prefers-reduced-motion` is respected; no horizontal page overflow at 320 px
(`post-en-320.png`, `home-en-320.png`); the dark theme has no axe contrast failures
outside code blocks; copying code does not copy line numbers; the brand link, author
link, card category and share buttons pass axe's `target-size` through size or spacing.

---

## 1. No `<main>` landmark and no skip link — High

- **Where:** every layout. List-type pages wrap their content in
  `<section class="container">`; posts use `<article class="container">` in
  `layouts/partials/post/article.html`. `partials/head.html` opens `<body>` with no
  skip link.
- **Evidence:** axe `landmark-one-main` on every page; `region` on 21 nodes on home and
  4 on the post. Six tab stops (search, brand, theme toggle, two language links, GitHub
  corner) come before the first post (`data/audit-b.json` → `tab-home`,
  `focus-home-tab1..4.png`).
- **Why:** keyboard and screen-reader users cannot jump to the content and must tab
  through the header on every page load.
- **Fix:**
  1. In `partials/head.html`, right after `<body>` (one edit covers every page):
     ```html
     <a class="skip-link" href="#main">{{ i18n "skipToContent" }}</a>
     ```
  2. **Wrap** the existing container in `<main id="main" tabindex="-1">…</main>` in
     `index.html`, `404.html`, `search/list.html`, `authors/single.html`,
     `_default/taxonomy.html`, `_default/terms.html`, `taxonomy/authors.terms.html`,
     `design-system/{list,single}.html`, and around the `post/article.html` call in
     `posts/single.html`. Do not *replace* `<section>` with `<main>`: `article.scss`
     scopes the author header under `article, section { header … }`, so the author page
     loses its fonts and colours.
  3. Add `skipToContent` to `i18n/en.yaml` and `i18n/pt.yaml`, and:
     ```scss
     .skip-link {
       position: absolute;
       left: -9999px;

       &:focus {
         left: 8px;
         top: 8px;
         z-index: 100;
         padding: 0.5rem 1rem;
         background: var(--color-surface);
         color: var(--color-ink);
         outline: 2px solid var(--color-ink);
       }
     }

     main:focus {
       outline: none;
     }
     ```
- **Verify:** axe `landmark-one-main` and `region` clear; Tab then Enter moves focus to
  `#main`, and the next Tab reaches the first post (add an e2e test).

## 2. Search results are silent; the input is named by its placeholder — High

- **Where:** `layouts/search/list.html`, `assets/js/search.js`.
- **Evidence:** `data/audit-b.json` → `search.labels: []`, and `#search-results` has no
  `role` or `aria-live`. The field's accessible name is the placeholder,
  `Example "PHP" or "Javascript".` (`search-focus.png`, `search-results.png`). axe's
  `label` rule accepts a placeholder, so it passes today and cannot verify this fix.
- **Why:** nothing tells a screen-reader user that results, or no results, appeared, and
  the field's name is an example rather than a label.
- **Fix:**
  ```html
  <form role="search" onsubmit="return false;">
    <label class="sr-only" for="search">{{ i18n "searchFor" }}</label>
    <ul id="search-hint" class="search-info mt-6 mb-6">…</ul>
    <input id="search" type="search" aria-describedby="search-hint" …>
  </form>
  <div id="search-status" class="sr-only" role="status"></div>
  <div id="search-results" class="mt-6 mb-4"></div>
  ```
  The label is `sr-only` because the `<h1>` right above already shows the same words. In
  `search.js`, after rendering, write "5 results found" / "1 result found" / "No results
  found" into `#search-status`, using new keys in its `createTranslator` map.
  `autofocus` can stay: this page exists only to search, and the field now has a name.
- **Verify:** Playwright finds `getByRole("searchbox", { name: "Search for" })`
  ("Pesquisar" in PT) and asserts the `#search-status` text with and without results.

## 3. Secondary text fails colour contrast — High

- **Where:** `assets/scss/themes.scss`, light tokens. `--color-muted` renders as `#949494`
  (**3.03:1**): card date, word count, reading time and category, author bio, search
  hints and placeholder. `--color-locale-idle` renders as `#9e9e9e` (**2.67:1**): the
  inactive language link.
- **Evidence:** axe `color-contrast`, desktop light: 41 nodes on home (EN and PT), 41 on
  404, 9 on search with results, 243 on the author page. 0 in the dark theme
  (`data/recheck.json`, `home-en-light.png`).
- **Why:** text this size needs 4.5:1, and the inactive language link is a control.
- **Fix:** in `$light-tokens` set `"muted": #6b6b6b` and `"locale-idle": #6b6b6b`
  (5.33:1 on white, 4.59:1 on the `#eee` hover fill). Going darker costs distinctions the
  design uses: `#595959` is almost `--color-ink-soft`, and anything darker than about
  `#5f5f5f` inverts the language link's hover. Leave the dark tokens alone. Update the
  `--color-muted` row in `design-system/tokens.md` and the "~3:1 on white" comment in
  `article.scss`.
- **Verify:** axe `color-contrast` returns 0 on `/`, `/en/`, `/en/search/`, 404 and the
  author page.

## 4. Links in post text: the non-colour cue is too faint — Medium

- **Where:** `assets/scss/article.scss`, `.article-content a`.
- **Evidence:** links are tinted, rounded chips with a 1 px bottom line
  (`post-en-light.png`), and that line is the documented non-colour cue. It is
  `--color-link-line` at 40 % opacity, about **1.75:1** against the chip. Link against
  text is 2.8:1 in light and 2.64:1 in dark (3:1 needed without another cue). axe
  `link-in-text-block`: 15 nodes on the post in each theme. axe does not count
  `box-shadow` as a cue.
- **Why:** readers with low vision or poor colour perception depend on a line they can
  barely see.
- **Fix:** keep the chip and swap the shadow line for a real underline:
  ```scss
  text-decoration: underline;
  text-decoration-thickness: 0.08em;
  text-underline-offset: 0.18em;
  // remove: box-shadow: inset 0 -1px 0 var(--color-link-line);

  &:hover {
    text-decoration-thickness: 0.14em; // replaces the 2px box-shadow
  }
  ```
  `--color-link-line` is then unused: drop it from `themes.scss` and `tokens.md`.
  **This breaks two existing tests** ("post body links use the GitHub accent in the
  light/dark theme"), which assert the `box-shadow`. Change them to assert
  `textDecorationLine === "underline"` in the same PR.
- **Verify:** axe `link-in-text-block` clears in both themes; the two updated tests pass.

## 5. Language switch: weak semantics — Medium

- **Where:** `layouts/partials/navbar.html`, `assets/scss/header.scss`.
- **Evidence:** the current language is a focusable `<a href="#">`
  (`data/audit-b.json` → `tab-home`). Below `lg`, the links are named only "PT"/"EN". The
  other language is written in the page's language ("Portuguese" on EN pages). The
  `<nav aria-label="Language selection">` also contains the theme toggle and its status
  region (`focus-toggle-crop.png`).
- **Why:** a dead link is announced as a link, readers look for their language by its own
  name, and the landmark name misdescribes the theme button.
- **Fix:**
  1. Current language: `<span aria-current="true" lang="…">`, not a link.
  2. Other language: one link instead of two copies, with the language's own name
     (`index (index $locales $lang).title $lang` already returns it):
     ```html
     <a href="…" hreflang="pt" lang="pt" data-locale-switch><span class="lg:hidden">PT<span class="sr-only">, </span></span><span class="sr-only lg:not-sr-only">Português</span></a>
     ```
     Do not use `aria-label="Português"` on a link that shows "PT": the name would no
     longer contain the visible text (WCAG 2.5.3).
  3. Put the theme toggle and its `role="status"` in a plain wrapper `<div>` beside the
     `<nav>`. In `header.scss`, move the `.header-end nav` rules to that wrapper and
     change `.locale-list-item a` to `.locale-list-item > *`, so the `<span>` keeps the
     pill style.
- **Verify:** the accessibility tree shows one link, "Português" on desktop and
  "PT, Português" on mobile; no overflow at 320 px; the language-switch e2e tests pass.

## 6. Code blocks: line numbers are read aloud, focusable and indexed — Medium

- **Where:** Chroma with `lineNos: true` and `lineNumbersInTable: true` in `config.yaml`
  puts every highlighted block in `<table class="lntable">`.
- **Evidence:** the accessibility tree has a table whose first cell is
  "1 2 3 … 13", followed by the code (`code-en-320.png`). Both `<pre>` elements have
  `tabindex="0"`, so each block is two tab stops, one of them only numbers
  (`data/audit-b.json` → `post-misc.pre`). Pagefind indexes the numbers too: search
  excerpts read "1 2 3 4 5 public function…" (`search-results.png`).
- **Why:** the numbers are decoration. They delay the code for screen-reader users, add a
  useless tab stop per block and pollute search excerpts for everyone.
- **Fix:** add `layouts/_default/_markup/render-codeblock.html`:
  ```go-html-template
  {{- $html := (transform.HighlightCodeBlock .).Wrapped -}}
  {{- $html = replace $html `<table class="lntable">` `<table class="lntable" role="presentation">` -}}
  {{- $html = replaceRE `<td class="lntd">\s*<pre tabindex="0" class="chroma"><code><span class="lnt` `<td class="lntd" aria-hidden="true" data-pagefind-ignore><pre class="chroma"><code><span class="lnt` $html -}}
  {{- $html | safeHTML -}}
  ```
  It matches Chroma's exact markup, so re-check it when Hugo is upgraded. Approaches that
  do not work:
  - `lineNumbersInTable: false` mixes the numbers into the code
    ("1 --- 2 draft: false 3 author…");
  - CSS counters are still exposed in Chromium's accessibility tree;
  - `role="region" aria-label="Code"` on every block creates identical landmarks (axe
    `landmark-unique`).

  Land it after #1: without a `<main>`, `role="presentation"` raises axe's `region` count
  on the post from 4 to 50.
- **Verify:** the accessibility tree shows only the code; one tab stop per block; search
  excerpts have no number runs.

## 7. Code colours fail contrast — Medium

- **Where:** `assets/scss/syntax-highlight.scss`, on `$syntax-bg` `#282c34`.
- **Evidence:** three causes. axe found 530 failing nodes in the light theme, in 30 of the
  33 English posts with code, and 339 in the dark theme (`data/recheck.json`,
  `code-en-light.png`, `code-en-320.png`):
  - **Inherited red** `#bd4147` (2.67:1, light theme only). It is not a One Dark colour:
    `.article-content code` sets `--color-code-fg`, meant for inline code, and
    `div.highlight code` never resets it. Any text Chroma leaves untokenised turns red, in
    79 of 122 blocks.
  - **Line numbers** `#55595f` (1.99:1), both themes.
  - **Comments** `#7f848e` (3.73:1), both themes.
- **Why:** code is the content on a technical blog, and comments often carry the
  explanation.
- **Fix:** reset the inherited colour in the existing `div.highlight code` rule:
  ```scss
  code {
    color: inherit; // .chroma's #abb2bf, 6.57:1
    background-color: transparent;
  ```
  and add overrides *below* the generated block, which stays verbatim:
  ```scss
  .chroma .ln, .chroma .lnt { color: #9aa0a6 } /* 5.30:1 */
  .chroma .c, .chroma .ch, .chroma .cm, .chroma .c1, .chroma .cs,
  .chroma .cp, .chroma .cpf { color: #949ba6 } /* 5.00:1 */
  ```
  Leave `.s*` alone: strings are already green (`#98c379`) and pass.
- **Verify:** axe `color-contrast` returns 0 inside `div.highlight` on every post with
  code, in both themes. One post is not enough: the rich post has no comments.

## 8. Stacked 22 px links — Medium

- **Where:** the post links in `/categories/`, `/tags/` and `/authors/`
  (`_default/terms.html`, `taxonomy/authors.terms.html`, `assets/scss/post-list.scss`).
- **Evidence:** axe `target-size` on desktop: 76 nodes on `/en/categories/`, 198 on
  `/en/tags/`, 77 on `/en/authors/`. It returns 0 on every other page checked
  (`data/recheck.json`, `tags-en-light.png`).
- **Why:** SC 2.5.8 needs 24×24 CSS px or equivalent spacing. These links are 22 px high
  and stacked with no gap, so a tap easily opens the wrong post.
- **Fix:** in `post-list.scss`:
  ```scss
  li a {
    display: inline-block;
    line-height: 24px;
  }
  ```
  Do not set `display` on `.post-card--category`: it relies on Tailwind's
  `hidden md:inline`, unlayered SCSS always wins over layered utilities, and the badge
  would reappear on phones on top of the post titles.
- **Verify:** axe with `target-size` enabled returns 0 on the three lists, desktop and
  mobile.

## 9. Redundant alt text; share links — Low

- **Where:** covers in `layouts/partials/post-card.html` **and** `renderHtml` in
  `assets/js/search.js`, which must stay the same shape; share links in
  `layouts/partials/post/article.html`.
- **Evidence:** every cover's `alt` repeats the title in the heading link beside it. Home
  has 21 `<img>`: 10 light/dark cover pairs, one of each pair rendered, plus the GitHub
  corner. The three share links have `target="_blank"` with no cue, and their names are
  hard-coded in English on Portuguese pages.
- **Why:** each card is announced twice, Portuguese readers hear "Share on Facebook", and
  the new tab comes as a surprise.
- **Fix:** `alt=""` on the covers in both files. For the share links, add an i18n
  `shareOn` key (`Share on {{ .Network }}` / `Compartilhar no {{ .Network }}`) for `alt`
  and `title`, and after each icon
  `<span class="sr-only"> {{ i18n "opensInNewTab" }}</span>`. Dropping `target="_blank"`
  is simpler if new tabs are not important. `rel="noopener"` is optional: current browsers
  imply it. The LinkedIn link also still uses `http://`.
- **Verify:** share links are named "Compartilhar no Facebook (abre em uma nova aba)" on
  PT pages; covers are absent from the accessibility tree on home and in search results.

## 10. Heading structure — Low–Medium

- **Where:** `layouts/authors/single.html`, `layouts/404.html`,
  `layouts/partials/post-card.html`.
- **Evidence:** the author page has no `<h1>` (axe `page-has-heading-one`). The author's
  name is an `<h2>` at the same level as every post card, inside a dead `<a href="#">`
  (`author-en-light.png`). On the 404 page the suggestions heading and its 10 cards are 11
  sibling `<h2>`s (`404-light.png`).
- **Why:** heading navigation is how many screen-reader users scan a page. The author page
  has no top level, and nothing says the 404 cards belong to the suggestions.
- **Fix:**
  1. Author page: `<h1 class="font-size-h6 mt-0 mb-0 author-name">{{ $author.name }}</h1>`
     without the link, and `a.author-name` → `.author-name` in `article.scss`.
  2. `post-card.html` receives the page itself today, so a heading level needs a new
     context. Start it with `{{ $level := .headingLevel | default 2 }}{{ with .page }}`,
     close it with `{{ end }}`, and print the tags with
     `` {{ printf `<h%d class="mt-0 mb-0 font-size-h4">` $level | safeHTML }} `` and
     `` {{ printf `</h%d>` $level | safeHTML }} ``.
  3. Update **all four** callers: `(dict "page" .)` in `index.html`, `authors/single.html`
     and `_default/taxonomy.html`; `(dict "page" . "headingLevel" 3)` in `404.html`.
- **Verify:** author page = h1 → h2 cards; 404 = h1 → h2 → 10×h3. Assert the outline in
  e2e: axe's `heading-order` already passes today.

---

## Suggested fix order

1. #1 + #10 (one template pass).
2. #3 + #4 + #7 + #8 (CSS only, plus the two test assertions in #4).
3. #6 (after #1) and #2.
4. #5, #9.
5. Keep it fixed. `e2e/smoke.spec.js` and LHCI run only after merge (`ci.yml`, push to
   `main`), so an axe scan there blocks the deploy, not the PR. Options, cheapest first:
   - raise LHCI's `categories:accessibility` from `warn` to `error` (it already runs axe,
     on three URLs);
   - add axe scans with `target-size` enabled to the smoke suite. A new
     `@axe-core/playwright` dependency means updating `package-lock.json` and
     `npmDepsHash` (see `AGENTS.md`).

With all recipes applied (including the test change in #4), `html-validate` passes and the
smoke suite has 45 passes and one failure, the slow-webfont test, which also fails on the
unmodified commit on the same machine (macOS). Regenerate the visual snapshots locally.

## Reproduce

`axe-core` is already in `node_modules` (a dependency of LHCI). From the repo root, in the
dev shell:

```bash
node - <<'JS'
const { chromium } = require("playwright");
(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage({ colorScheme: "light" });
  for (const path of ["/en/", "/en/tags/", "/en/authors/jpcercal/"]) {
    await page.goto(`https://jpcercal.com${path}`);
    await page.addScriptTag({ path: require.resolve("axe-core/axe.min.js") });
    const { violations } = await page.evaluate(() =>
      axe.run({ rules: { "target-size": { enabled: true } } }),
    );
    console.log(path, violations.map((v) => `${v.id}: ${v.nodes.length}`));
  }
  await browser.close();
})();
JS
```
