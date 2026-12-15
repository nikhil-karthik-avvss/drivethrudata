# DriveThruData Website (plain HTML + CSS)

A one-page static website: `index.html` + `css/style.css`. **No JavaScript, no build step, no Node.**
Upload the contents of this folder to any web host (for example `public_html`) and it works.
Hosts that allow commercial use for free include Cloudflare Pages (no build command, output directory `/`).

## Structure

| Path | Purpose |
| ---- | ------- |
| `index.html` | The whole site (sidebar, hero, solutions, platforms, industries, about, careers, footer with contact details) |
| `css/style.css` | All styles |
| `logos/` | Platform logos (AWS, Google Cloud, Azure, Snowflake, Databricks, Microsoft Fabric) |
| `logo-transparent.png`, `favicon.*` | Brand assets |

## Page flow

Sidebar (desktop) or top bar (mobile) → Hero → **Solutions** (4 groups) → **Platforms** → **Industries** → About → Careers → Footer (phone, emails, address).

## How the interactive parts work (no scripts)

- **Flip cards** (solutions, platforms, industries): each card is a hidden checkbox plus a clickable label. Clicking flips the card; clicking again flips it back. Keyboard: Tab to a card, press Space.
- **Careers and founder**: native `<details>` / `<summary>` expanders.
- **Navigation**: plain `#anchor` links with smooth scrolling. On phones the sidebar becomes a sticky top bar with a swipeable link row.

## Editing content

Solution cards are repeated blocks in `index.html`. Copy an existing one (the whole `<div class="flip">…</div>`) to add another, and give its checkbox a **new unique `id`** and the same `id` in both `<label for="...">` attributes.
Group colours (`blue`, `purple`, `teal`, `orange`) are set by the `group--…` class and defined at the top of `css/style.css`.

Wording for "Objective" and "Results you can expect" on each solution card is descriptive of what the service aims to deliver. It contains no customer numbers or case studies. Review it before publishing.

## Photo, hero image and sidebar

- **Leadership photo:** the photo is `images/cto.png` (square). To replace it, overwrite that file; if it is missing, the silhouette `images/person.svg` shows instead.
- **Hero background:** `images/hero.svg` (a road toward the horizon). Replace it with any image of the same name or edit the `.hero` rule in `css/style.css`.
- **Sidebar:** hidden by default; the hamburger button links to `#menu`, which opens it with the CSS `:target` selector. Clicking any link, the X or the dimmed backdrop closes it. No JavaScript.
