# dopagaki-theme

![dopagaki-theme screenshot](https://raw.githubusercontent.com/ogreload3d/dopagaki-theme/main/images/screenshot.png)

An old-style, typography-first Hugo theme for a personal blog:
one column, big editorial titles for the heavy pieces, quiet
ones for the fluff, and a layout that works on a smartphone.

**This theme is a fork.** It started as
[neopost](https://github.com/salatine/neopost) by salatine and
was heavily modified for [dopagaki.party](https://dopagaki.party/).
Like the original, it is licensed under GPL-3.0 (see `LICENSE`).

## Quickstart (the normal way)

You need Hugo **0.146.0 or newer**. The standard build is
enough — no Hugo Extended, no Go, no Node, no build step.
Check yours with `hugo version`.

Clone the theme into your site's `themes/` folder:

```sh
cd my-site            # your Hugo site folder
git clone https://github.com/ogreload3d/dopagaki-theme themes/dopagaki-theme
```

Tell Hugo to use it. Add this line to `hugo.toml` in your
site root (create the file if you don't have one):

```toml
baseURL = "https://example.com/"   # your real address
title = "My Blog"
theme = "dopagaki-theme"
```

That's it. Run it:

```sh
hugo server
```

Open <http://localhost:1313/>. Done. Everything below is
optional seasoning.

> **The folder name matters.** It must be exactly
> `themes/dopagaki-theme`, matching `theme = "dopagaki-theme"`
> in your config. If Hugo says `module "dopagaki-theme" not
> found`, one of those two spellings is wrong. See
> [Troubleshooting](#troubleshooting).

### Starting from zero? Steal the example site

No site yet and want demo posts, a sidebar and a specimen
page to poke at? Copy the bundled example over a fresh site:

```sh
hugo new site my-site
cd my-site
git clone https://github.com/ogreload3d/dopagaki-theme themes/dopagaki-theme
cp -r themes/dopagaki-theme/exampleSite/. .
sed -i '/^themesDir/d' hugo.toml
hugo server
```

That `sed` line matters. The copied example config contains
`themesDir = "../.."` so the exampleSite can run from inside
the theme repo (and on the Hugo themes gallery). In your own
site that line points Hugo at the folder *beside* your site,
and the build dies with `module "dopagaki-theme" not found`.
Delete the line (by hand on Windows; macOS `sed -i '' ...`)
and Hugo uses the default `themes/` folder, where the clone
already is. Keep the `theme = "dopagaki-theme"` line.

The `cp` overwrites the starter `hugo.toml`/`content/` from
`hugo new site` with the example site, so you start from a
working blog instead of a blank one.

### Updating

```sh
cd themes/dopagaki-theme
git pull
```

That's the whole update procedure. Your content and config
live outside the theme folder, so pulling never touches them.

## Settings

> **The setting is king.** Features are opt-in: if a setting
> is not in your config, the feature is **off**. Nothing
> turns itself on behind your back, and there is no magic
> default you have to discover and disable. The few defaults
> that exist are plain presentation fallbacks (a date format,
> a colour), listed honestly in the table below.

All settings live under `[params]` in your site's
`hugo.toml`. Every one is optional.

| Setting | Type | Default if unset | What it does | Example |
|---|---|---|---|---|
| `colorScheme` | string | `"light-pink"` | Colour scheme: `light-yellow`, `baby-blue`, `light-gray`, `light-pink` or `dark-plum`. Schemes live in the theme's `data/themes.yaml`; copy one there to make your own. | `colorScheme = "dark-plum"` |
| `author` | string | empty | Your name. The post archetypes stamp it into new posts' front matter. | `author = "Your Name"` |
| `description` | string | empty | One line about the site, for search engines and link previews. A post's own `description` wins. | `description = "Essays and games."` |
| `homeTitle` | string | your site `title` | Homepage `<title>` and `og:title`, when you want it longer than the site name. | `homeTitle = "My Blog — essays and notes"` |
| `favicon` | string | `"flower.png"` (shipped with the theme) | Browser-tab icon and link-preview fallback image. A square file in your `static/`, 512×512 recommended. | `favicon = "images/avatar.png"` |
| `dateFormat` | string | `"2 Jan 2006"` | How post dates are shown, everywhere. A Go reference-date layout: write the date "2 Jan 2006" the way you want every date to look. | `dateFormat = "2006-01-02"` |
| `readMoreText` | string | `"Read more"` | Button under each post summary on the homepage. There is no "read less": summaries never expand inline. | `readMoreText = "Keep reading"` |
| `showRSS` | bool | `false` (off) | RSS discovery link in every page head + visible RSS subscribe button in the footer. See [RSS](#rss-for-people-who-have-never-rssed). | `showRSS = true` |
| `rssTitle` | string | `"<site title> RSS feed"` | Name of the feed shown in feed readers. Only matters with `showRSS = true`. | `rssTitle = "My Blog RSS feed"` |
| `showTOC` | bool | `false` (off) | Allows a table of contents at the top of posts. Each post must also opt in. See [Table of contents](#table-of-contents). | `showTOC = true` |
| `avatar` | table | unset = no portrait | Profile picture in the sidebar. Sub-settings below. | see config example |
| `avatar.path` | string | empty = no portrait | Image file in your `static/`. Ship it at twice the display size, under 100 KB. | `path = "images/avatar.png"` |
| `avatar.alt` | string | `"<site title> portrait"` | Alt text for the portrait. | `alt = "Your Name portrait"` |
| `avatar.width` | integer | `160` | Display width in px. | `width = 320` |
| `avatar.height` | integer | same as `width` | Display height in px. | `height = 320` |

### Copy-paste config

The whole thing, comments and all. Delete what you don't
want — unset means off. (These comments are identical to
`exampleSite/hugo.toml`, so the two never drift apart.)

```toml
[params]
  # Colour scheme from data/themes.yaml: light-yellow,
  # baby-blue, light-gray, light-pink, dark-plum.
  # Default if unset: "light-pink".
  colorScheme = "light-pink"
  # Your name; the post archetypes stamp it into new posts.
  # Default if unset: empty.
  author = "Your Name"
  # One line about the site, for search engines and link
  # previews. A post's own description wins.
  # Default if unset: empty.
  description = "One line about the site, for search engines."
  # Homepage <title> and og:title.
  # Default if unset: your site title.
  homeTitle = "My Blog — essays and notes"
  # How post dates are shown, everywhere. A Go
  # reference-date layout: write the date "2 Jan 2006"
  # the way you want every date to look.
  #   dateFormat = "2006-01-02"        -> 2026-12-20
  #   dateFormat = "January 2, 2006"   -> December 20, 2006
  #   dateFormat = "2 Jan 2006 15:04"  -> 20 Dec 2026 11:51
  # Default if unset: "2 Jan 2006".
  dateFormat = "2 Jan 2006"
  # Button under each post summary on the homepage.
  # Default if unset: "Read more".
  readMoreText = "Read more"
  # RSS discovery link + footer subscribe button.
  # showRSS = true   # default: off — set true to show RSS discovery link + footer button
  # rssTitle = "My Blog RSS feed"  # default: "<site title> RSS feed"
  # Table of contents at the top of posts that enable it
  # (per-post front matter: table-of-contents = true).
  # showTOC = true   # default: off — set true to allow table of contents
  # Browser-tab icon: a square file in static/, 512x512
  # recommended (it is scaled down everywhere it shows).
  # Default if unset: "flower.png", shipped with the theme.
  favicon = "images/avatar.png"

  # Profile picture in the sidebar. Unset = no portrait.
  # path is in static/; width/height are the display size
  # in px, so ship the file at twice that (this example:
  # 640x640 file shown at 320x320) and keep it under 100 KB.
  # Defaults if unset: alt = "<site title> portrait",
  # width = 160, height = same as width.
  [params.avatar]
    path = "images/avatar.png"
    alt = "Your Name portrait"
    width = 320
    height = 320
```

### Site config the theme expects

These are Hugo's own settings, not theme params. The
exampleSite ships with them; add them to your `hugo.toml`
if you started from the minimal quickstart config:

```toml
enableRobotsTXT = true
summaryLength = 1

ignoreLogs = ["warning-goldmark-raw-html"]

[pagination]
  pagerSize = 5   # homepage posts per page (Hugo native)

[markup.goldmark.renderer]
  unsafe = true   # shortcodes emit raw HTML

[taxonomies]
  category = "categories"  # the lanes: essays/projects/notes
  tag = "tags"             # freeform topics
```

## RSS, for people who have never RSSed

RSS is how readers follow your blog without an account or an
algorithm: they paste your feed link into a feed reader app
(Feedly, Inoreader, NetNewsWire, …) and new posts show up
there. Hugo already generates the feed at `/index.xml`; this
theme just makes it findable.

Turn it on in `hugo.toml` (opt-in, off by default):

```toml
[params]
  showRSS = true
```

You get two things: a discovery link in every page's head,
so feed readers auto-detect the feed from any page, and a
visible **RSS** button in the footer with a one-line
"paste this into your feed reader" hint for humans. Rename
the feed with `rssTitle` if you like; the default is
`"<site title> RSS feed"`.

## Table of contents

Also opt-in, and it takes **two** switches — both, on
purpose, so it never appears where you didn't ask:

1. Site-wide, in `hugo.toml`: `showTOC = true` under
   `[params]`.
2. Per post, in the post's front matter:
   `table-of-contents = true`.

The TOC sits at the top of the post, under the title. On
phones it's a tap-to-expand tab, closed by default, so it
never pushes your first paragraph off the screen; on desktop
it starts open. Posts with no headings get no TOC. Add
`toc-auto-numbering = true` in front matter to number the
entries.

## Content

- `content/posts/` — posts. Exactly one category each
  (`essays`, `projects` or `notes` — the lane); `tags`
  are freeform topics, as many as you like or none.
- `content/specimen.md` — every typography feature on one
  page (from the exampleSite). Keep it as a reference or
  delete it; your call. Quick access:
  `localhost:1313/specimen/`
- `content/sidebar/bio.md`, `content/sidebar/basic-info.md` —
  the little sidebar boxes. Each is optional, in any
  combination: keep both, either one, or neither. Delete
  `basic-info.md` (or `bio.md`) to disable that box; no
  params or config needed, and no empty box is left behind.
- `content/sidebar/code-and-contact.md` — the Code &
  contact header (`title`) and links (`name`, `link`,
  `note` per link). Delete the file to hide the block.
  The portrait itself is `[params.avatar]` in `hugo.toml`
  (see Settings).
- `content/sidebar/_index.md` — Hugo plumbing only
  (`headless: true`, no public `/sidebar/` page); the
  editable files are the named ones beside it.

### Creating posts

The examples below have the files with the timestamp first,
so posts sort in the file manager. The timestamp is stripped
back off for the title. This is especially handy once your
blog grows past 10 posts, and you won't need to guess which
post was created when!

A post starts off with draft set to true (`draft = true`).
If you can't see your post, make sure you have set
`draft = false`!

Plain post, one file:

```sh
hugo new content -k post posts/$(date +%Y%m%d_%H%M%S)-my-title.md
```

Page bundle (folder with `index.md`, images dropped next to
it, listed in `title-images`):

```sh
hugo new content -k imaged-post posts/$(date +%Y%m%d_%H%M%S)-my-title
```

### Post front matter

The archetypes fill these in for you; this is what each one
means. Everything is optional except `title` and `date`.

| Field | Type | Default | What it does |
|---|---|---|---|
| `title` | string | from filename | Post title. |
| `date` | date | creation time | Publish date; sorts the homepage. |
| `author` | string | `[params] author` | Stamped by the archetypes. |
| `draft` | bool | `true` in archetypes | Drafts don't build or publish. Flip to `false` when ready. |
| `categories` | list | `['notes']` | Exactly one lane: `essays`, `projects` or `notes`. Sets the kicker and title size. |
| `tags` | list | `[]` | Freeform topics, as many as you like or none. |
| `description` | string | empty | One sentence, ~155 characters, for search results and link previews. Empty = the summary above the `<!--more-->` divider. |
| `images` | list | `[]` | Link-preview image (`og:image`), first entry wins. 1200×630, under 100 KB. Empty = first `title-images` entry, else the favicon. |
| `title-images` | list | `[]` | Shown under the summary on homepage and post page (max 2). 800×450, under 100 KB. |
| `ending-images` | list | `[]` | Shown at the end of the post (max 3). |
| `table-of-contents` | bool | `false` | TOC at the top of this post. Also needs site-wide `showTOC = true`. |
| `toc-auto-numbering` | bool | `true` in archetypes | Number the TOC entries. |
| `projects` | list of tables | unset | Big PLAY button(s). See below. |

### Project posts

Put your projects front and center! The theme renders a big
PLAY button on the homepage and the post page:

```toml
[[projects]]
name = "My Game"                          # button label
slug = "my-game"                          # plays /projects/my-game/
github = "https://github.com/you/my-game" # optional
download = "/files/my-game.zip"           # optional
```

The game file lives at `static/projects/my-game/index.html`;
if it is missing the build fails loudly instead of shipping a
dead button. No slug? Use `play = "/somewhere.html"` instead.
Repeat the `[[projects]]` block for two games in one post.

## Screenshots

Five colour schemes, desktop and mobile (`colorScheme` in
`hugo.toml`): `light-yellow`, `baby-blue`, `light-gray`,
`light-pink` (default), `dark-plum`.

![All five colour schemes, desktop and mobile](https://raw.githubusercontent.com/ogreload3d/dopagaki-theme/main/images/readme-colors.jpg)

Views: the typography specimen (every shortcode with its
copyable code), the projects category with its PLAY button,
the specimen in dark-plum, and mobile with the category /
code-and-contact folds closed so content comes first.

![Specimen, projects category and mobile views](https://raw.githubusercontent.com/ogreload3d/dopagaki-theme/main/images/readme-views.jpg)

## What changed from neopost

- Typographic hierarchy: posts carry one category lane
  (`essays` / `projects` / `notes`); essay and project
  category titles will be shown large, notes will be shown
  small. Kickers will tell you which is which.
- Tags are freeform topics: a counted second row under the
  category buttons in the homepage fold, post footers, and a
  counted index. No tags yet = no row.
- Mobile-friendly. Smartphone view will have a very compact
  categories/contacts tab, and your readers will get straight
  to the content that matters.
- New editorial shortcodes: `dropcapped-intro`, `dropcap`,
  `smallcaps`, `initial`, `ornament`, `editorial/pullquote`,
  `layout/center`, `layout/columns` + `layout/column`,
  `layout/overline`, `img` (captioned figure), `vid`
  (responsive 16:9 embed). See the specimen page in
  exampleSite — I got really inspired by "Thinking With
  Type" by Ellen Lupton, amazing book. I tried my best to
  follow the guidelines when adding these typographic
  features.
- Booktabs-style tables, Slack-style blockquotes and code,
  real list markers. No data jails! Thanks Ellen!
- SEO basics right out the box: canonical URLs, Open Graph,
  robots.txt, sitemap, unique page titles, one h1 per post.
  This should get your blog on the search engines!
- RSS that beginners can actually find, and a table of
  contents that behaves on phones. Both opt-in: off unless
  you set `showRSS = true` / `showTOC = true`. The setting
  is king.

## Troubleshooting

**`module "dopagaki-theme" not found`**
The theme folder and the config disagree. Check all three:
the folder is exactly `themes/dopagaki-theme` inside your
site, `hugo.toml` says `theme = "dopagaki-theme"`, and there
is no leftover `themesDir = "../.."` line (that one is only
for running the exampleSite inside the theme repo — delete
it in your own site).

**The page loads but there's no styling / it looks broken**
Usually the theme isn't being picked up at all — same checks
as above. If the layout is there but colours look wrong,
check `colorScheme` is spelled exactly as one of
`light-yellow`, `baby-blue`, `light-gray`, `light-pink`,
`dark-plum`. An unknown name falls back quietly.

**My post doesn't show up**
It's probably still `draft = true` in the front matter.
Flip it to `false`. Drafts don't build or publish.

**No table of contents on my post**
TOC needs both switches: `showTOC = true` under `[params]`
in `hugo.toml` **and** `table-of-contents = true` in the
post's front matter. The post also needs actual headings
(`##`, `###`) for there to be anything to list.

**No RSS button**
RSS is opt-in: set `showRSS = true` under `[params]` in
`hugo.toml`. The feed itself always exists at `/index.xml`;
the setting controls the discovery link and footer button.

**Shortcodes render as raw HTML text / warnings about raw HTML**
Add the renderer setting from
[Site config the theme expects](#site-config-the-theme-expects):
`unsafe = true` under `[markup.goldmark.renderer]`.

**PLAY button build error: `project slug ... has no static/projects/...`**
Working as intended — a dead PLAY button is worse than a
loud error. Put the game at
`static/projects/<slug>/index.html`, or use
`play = "/somewhere.html"` in the `[[projects]]` block
instead of a slug.

## Advanced: Hugo Modules

Most people should use the themes folder (above) and stop
reading here. This section is for the minority who manage
their site as a Hugo Module — it's how dopagaki.party
itself runs in production. The theme is fetched from GitHub
and pinned in `go.mod`; no `themes/` folder at all. Needs Go
installed.

```sh
hugo new site my-site
cd my-site
git clone --depth 1 https://github.com/ogreload3d/dopagaki-theme /tmp/dopagaki-theme
cp -r /tmp/dopagaki-theme/exampleSite/. .
sed -i '/^theme =/d; /^themesDir/d' hugo.toml
```

The clone above is only to steal the example content/config;
delete `/tmp/dopagaki-theme` afterwards. The `sed` removes
the themes-folder settings, because a module import replaces
them. Then add the import to `hugo.toml`:

```toml
[module]
  [[module.imports]]
    path = "github.com/ogreload3d/dopagaki-theme"
```

and fetch it:

```sh
hugo mod init github.com/you/my-site   # any module path you like
hugo mod get github.com/ogreload3d/dopagaki-theme@latest
hugo serve
```

Update later by bumping the pin:
`hugo mod get github.com/ogreload3d/dopagaki-theme@latest`
(or `@v0.1.1` for a specific version), then commit
`go.mod`/`go.sum`.

## License

GPL-3.0, same as neopost. Fonts in `static/fonts/` keep
their own OFL licenses, included next to them. The
background tile is an original generated seigaiha-style
pattern for this theme.
