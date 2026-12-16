# World's Largest Cyclo site: API reference

The site is static (GitHub Pages, no server, no database, no keys). Its "API" is the contract between the two files:

- `index.html`: the page. It draws the retro computer and holds the 3D screen in an `<iframe>`.
- `embed.html`: the 3D cyclo, built from the model file by `make_embed.py`. It is configured with **URL parameters** and talks to the page with **`postMessage`**.

Anyone embedding `embed.html` elsewhere (for example on cyclology.org) uses the same contract.

---

## 1. Page URL options (`index.html`)

Optional query parameters on the page address, for previews and testing. With none, the page uses the live defaults.

| Parameter | Values | Default | What it does |
|---|---|---|---|
| `keys` | `1`–`5` | `4` | Phone key style (4 = joined key strip) |
| `views` | `1`–`5` | `5` | Phone view buttons placement (5 = printed on the bezel) |
| `dims` | `0`–`5` | `0` | Phone size-number style (0 = off, letter tags used instead) |
| `tags` | `0`–`5` | `1` | Size tags (1 = letter tags H / L / W) |
| `preset` | `0`–`5`, `a`–`e` | `e` | Size header style (e = green light, then undo icon) |
| `units` | `0`–`3` | `2` | Units control (2 = m / ft switch) |
| `cover` | `0`–`6` | `1` | "Click to explore" style (1 = grey pill with hand), computer only |
| `demo` | present / absent | absent | Opens Compare > Regular cyclo and a part label, for screenshots |
| `desk` | present / absent | absent | Previews only: force the computer layout |

Example: `https://worldlargestcyclo.com/?cover=4&units=1`

The page chooses the layout itself:

- **Phone, upright**: `(max-width:760px) and (max-aspect-ratio:4/5)` gives the Game Boy layout (`html.gb`)
- **Phone, sideways**: `(max-height:520px) and (min-aspect-ratio:5/4)` gives `html.gb.land`
- **Anything else**: the computer layout

Links (in `index.html`, `LINKS`):

| Key | URL | Used by |
|---|---|---|
| `go` | `https://test.cyclology.org/drivers` | Green display "SUPPORT ▸" |

---

## 2. 3D screen URL parameters (`embed.html`)

| Parameter | Values | What it does |
|---|---|---|
| `embed` | `1` | Embed mode: cover, Done button, panel closed at start. Required |
| `mini` | present | Small-screen mode for the computer site: lighter rendering, zoomed panel, posts `expand`/`active`/`idle` |
| `gb` | present | Phone (Game Boy) mode. The page then sends the `gb` message with screen and deck positions |
| `bezel` | present | Computer: view buttons live on the page's bezel, the on-screen view pill is hidden |
| `keys` | `1`–`5` | Phone key style |
| `views` | `1`–`5` | Phone view placement |
| `dims` | `0`–`5` | Phone size-number style |
| `tags` | `0`–`5` | Size tag style |
| `preset` | `0`–`5`, `a`–`e` | Size header style |
| `units` | `0`–`3` | Units control |
| `cover` | `0`–`6` | Cover style (computer) |
| `pz` | `0.3`–`1.2` | Panel zoom (computer, mini) |
| `pw` | `150`–`400` | Narrow panel width in px (mini) |
| `hint` | `0` | Turns off the green ring that circles the panel button after "Click to explore" (on by default in mini, not gb; hides once the panel button is clicked) |
| `theme` | `cyclology` | Cyclology colours (cyclology.org mock-up) |
| `demo` | present | Screenshot helper (see above) |

What the live page loads:

- Computer: `embed.html?embed=1&mini=1&bezel=1&tags=1&preset=e&units=2&cover=1`
- Phone: `embed.html?embed=1&mini=1&gb=1&keys=4&views=5&dims=0&tags=1&preset=e&units=2&cover=1`

Minimal embed on another site:

```html
<iframe src="https://worldlargestcyclo.com/embed.html?embed=1"
        title="World's Largest Cyclo 3D model"
        style="width:100%;aspect-ratio:16/10;border:0"
        allow="fullscreen"></iframe>
```

---

## 3. Messages (`postMessage`)

Every message is an object with a `cyclo` field. The page only accepts messages whose `source` is its own iframe.

### Page → 3D screen

| `cyclo` | Other fields | Effect |
|---|---|---|
| `view` | `v`: `34` (Above), `side`, `front`, `rear`, `top`, `bottom` | Moves the camera to that view (and starts exploring if the cover is showing). Answered with `viewNow` |
| `activate` | none | Starts exploring (same as clicking the cover) |
| `gb` | `s`, `d`: `[x, y, w, h]` of the screen and the deck; `r`: screen corner radius; optional `b`, `t`: bottom and top bezel rects | Phone only: places the 3D view in the screen and the controls in the deck. Sent on load, on resize and after `gbhello` |

### 3D screen → page

| `cyclo` | Other fields | Meaning |
|---|---|---|
| `gbhello` | none | Phone mode is ready; the page answers with `gb` |
| `viewNow` | `v` | The current view, so the page lights the right bezel button |
| `active` | none | The visitor clicked "Click to explore"; the page zooms in |
| `idle` | none | The visitor pressed Done; the page zooms out |
| `expand` | none | The expand button was pressed; the page toggles the big view |

Example, from the page:

```js
const f = document.querySelector('iframe');
f.contentWindow.postMessage({ cyclo: 'view', v: 'side' }, '*');
addEventListener('message', e => {
  if (e.source === f.contentWindow && e.data?.cyclo === 'viewNow') console.log(e.data.v);
});
```

---

## 4. Saved in the browser

| `localStorage` key | Value |
|---|---|
| `cycloCustom` | Last custom frame colour, hex without `#` (e.g. `1366b3`) |

---

## 5. Building `embed.html`

`embed.html` is generated and should not be edited by hand. After any change to the 3D model:

```bash
python3 -I make_embed.py worlds-largest-cyclo.html embed.html
```

`make_embed.py` also injects `cpk.css` and `cpk.js` (the Custom colour wheel), which must sit next to it. Then commit `embed.html` here; GitHub Pages publishes `main` automatically.

## 6. Hosting

- Repository: `samakyco/worldlargestcyclo`, branch `main`, folder `/`
- Domain: `worldlargestcyclo.com` (`CNAME` file: `www.worldlargestcyclo.com`)
- DNS at IONOS: A `@` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; CNAME `www` → `samakyco.github.io`
