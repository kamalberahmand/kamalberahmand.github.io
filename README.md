# kamalberahmand.github.io

Personal academic website of **Dr Kamal Berahmand** — Research Fellow (Level B) & Machine Learning Lead,
School of Computing Technologies, RMIT University, Melbourne.

Live at **https://kamalberahmand.github.io**

## Files

| File | Purpose |
|---|---|
| `index.html` | All page content — bio, news, research interests, publications, projects, service, contact |
| `styles.css` | All styling, including the light/dark theme and responsive layout |
| `script.js` | Theme toggle, mobile menu, scrollspy, publication filter, scroll animations |
| `assets/profile.jpg` | Profile photo (640 × 640) |
| `favicon.svg` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

Plain HTML, CSS and JavaScript — no build step, no dependencies. Edit a file, commit, and the live site
updates within a minute or two.

## How to update the site

### Add a news item
In `index.html`, find `<!-- ============ NEWS ============ -->` and add a new row at the top of the list:

```html
<li><span class="date">Mar 2027</span><p>Paper accepted at <strong>NeurIPS 2027</strong> <span class="chip chip-core">CORE A*</span></p></li>
```

### Add a publication
Find `<!-- ============ PUBLICATIONS ============ -->` and copy an existing `<li class="pub">` block.
Set `data-type` to one of `journal`, `conference` or `forthcoming` so the filter buttons pick it up.

```html
<li class="pub" data-type="journal">
  <h3>Paper title</h3>
  <p class="authors"><strong>K. Berahmand</strong>, Co-author</p>
  <p class="venue"><em>Journal name</em>, volume, year</p>
  <p class="badges"><span class="chip chip-q1">Q1</span><span class="chip">IF 8.0</span></p>
  <p class="pub-links">
    <a href="https://doi.org/10.xxxx/xxxxx" target="_blank" rel="noopener">DOI</a>
    <a href="https://example.com/paper.pdf" target="_blank" rel="noopener">PDF</a>
    <a href="https://github.com/kamalberahmand/repo" target="_blank" rel="noopener">Code</a>
  </p>
</li>
```

Available badge styles: `chip` (plain), `chip-q1`, `chip-core`, `chip-cite`, `chip-new`, `chip-gold`.

### Change the photo
Replace `assets/profile.jpg` with a square image (640 × 640 or larger works well) under the same name.

### Change the colours
Edit the `--accent` and `--gold` variables at the top of `styles.css`. The dark theme has its own block
underneath (`html[data-theme="dark"]`).

## Custom domain

To serve the site from a domain such as `kamalberahmand.com`:

1. Add a file named `CNAME` to this repository containing only the domain name.
2. At the domain registrar, create four `A` records for the apex domain pointing to
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`,
   and a `CNAME` record for `www` pointing to `kamalberahmand.github.io`.
3. In **Settings → Pages → Custom domain**, enter the domain and tick **Enforce HTTPS**.

## Privacy note

Phone number and home address from the CV are deliberately **not** published. Contact is by university
email only.
