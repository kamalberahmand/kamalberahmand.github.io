# kamalberahmand.github.io

Personal academic homepage of **Dr Kamal Berahmand** — Research Fellow (Level B) & Machine Learning
Lead, School of Computing Technologies, RMIT University, Melbourne.

Live at **https://kamalberahmand.github.io**

Layout follows the AcadHomepage / Minimal Mistakes academic template: a masthead, a left author
sidebar (round photo, name, icon links) and a single content column.

## Files

| File | Purpose |
|---|---|
| `index.html` | All page content |
| `styles.css` | All styling and the responsive layout |
| `assets/profile.jpg` | Profile photo (640 × 640, shown as a 175 px circle) |
| `favicon.svg` | Browser tab icon |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

Plain HTML and CSS, no JavaScript, no build step. Edit a file, commit, and the live site updates
within a minute or two.

## Sections, in order

Personal Profile · Research Interests · News · Survey · Selected Publications ·
Other Publications · Research Projects · Honors and Awards · Academic Services ·
Academic Experiences · Collaborations

## How to update

### Add a news row
Find `<h1 id="news">` and add a row at the top of the table:

```html
<tr><td class="news-date">Mar. 2027</td><td>Our paper is accepted at <strong>NeurIPS'27</strong>.</td></tr>
```

### Add a publication
Copy an existing `<li>` inside the relevant `<ol>`. The three lines are title, venue, authors:

```html
<li>
  <a href="https://doi.org/10.xxxx/xxxxx" target="_blank" rel="noopener">Paper title</a><br>
  <em>Venue, Year</em><br>
  <strong>Kamal Berahmand</strong>, Co-author One, Co-author Two
</li>
```

Leave the title as plain text when there is no link yet. Bold your own name with `<strong>`.

### Change the photo
Replace `assets/profile.jpg` with a square image under the same name.

### Change the accent colour
Edit `--link` at the top of `styles.css` (currently `#52adc8`).

### Bust the cache after a CSS change
`index.html` loads `styles.css?v=10`. Bump that number so returning visitors get the new file.

## Custom domain

To serve from a domain such as `kamalberahmand.com`:

1. Add a `CNAME` file containing only the domain name.
2. At the registrar, point the apex domain at `185.199.108.153`, `185.199.109.153`,
   `185.199.110.153`, `185.199.111.153`, and `CNAME` the `www` host to `kamalberahmand.github.io`.
3. In **Settings → Pages → Custom domain**, enter the domain and tick **Enforce HTTPS**.

## Privacy note

Phone number and home address from the CV are deliberately **not** published, and the email address
is written as `AT` to slow down address harvesters.
