# dopagaki-theme


![dopagaki-theme screenshot](https://raw.githubusercontent.com/ogreload3d/dopagaki-theme/main/images/screenshot.png)
An old-style, typography-first Hugo theme for a personal blog:
one column, big editorial titles for the heavy pieces, quiet
ones for the fluff, and a layout that works on a smartphone.

**This theme is a fork.** It started as
[neopost](https://github.com/salatine/neopost) by salatine and
was heavily modified for [dopagaki.party](https://dopagaki.party/).
Like the original, it is licensed under GPL-3.0 (see `LICENSE`).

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
  (`essays` / `projects` / `notes`); essay and project category titles
  will be shown large, notes will be shown small.
  Kickers will tell you which is which.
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
  (responsive 16:9 embed). See the specimen page in exampleSite
  - I got really inspired by "Thinking With Type" by Ellen Lupton, 
  amazing book. I tried my best to follow the guidelines when
  adding these typographic features.
- Booktabs-style tables, Slack-style blockquotes and code,
  real list markers. No data jails! Thanks Ellen!
- SEO basics right out the box: canonical URLs, Open Graph, robots.txt,
  sitemap, unique page titles, one h1 per post.
- RSS that beginners can actually find: feed discovery link in
  every page head (readers auto-detect it) plus a visible RSS
  button in the footer with a one-line "paste this into Feedly /
  Inoreader / NetNewsWire" hint. Opt-in: off unless you set
  `showRSS = true`. `rssTitle` renames the feed
  (default: "<site title> RSS feed").
  - This should get your blog on the search engines!

## Install

Two normal ways to install, pick one:

### Option 1: themes folder (simplest, no Go needed)

The classic Hugo way: clone the theme into `themes/` and name
it in your config.

```sh
hugo new site my-site
cd my-site
git clone https://github.com/ogreload3d/dopagaki-theme themes/dopagaki-theme
cp -r themes/dopagaki-theme/exampleSite/. .
sed -i '/^themesDir/d' hugo.toml
hugo serve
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
working blog instead of a blank one. Update later with
`git -C themes/dopagaki-theme pull`.

### Option 2: Hugo Module (needs Go installed)

How dopagaki.party itself runs it in production. The theme is
fetched from GitHub and pinned in `go.mod`; no `themes/`
folder at all.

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

## Configuration

Everything lives under `[params]` in `hugo.toml`. All of it is
optional; the defaults are the sensible ones.

```toml
[params]
  colorScheme = "light-pink"  # light-yellow, baby-blue, light-gray,
                              # light-pink or dark-plum; schemes live
                              # in data/themes.yaml, add your own there
  author = "Your Name"        # used by the archetypes
  description = "One line about the site, for search engines."
  homeTitle = "My Blog — essays and notes"  # homepage <title>/og:title
  favicon = "images/avatar.png"  # square, in static/, 512x512 recommended;
                              # also the og:image fallback (per-post
                              # images = [...] wins)

  # Profile picture in the sidebar. path is in static/;
  # width/height are display px, ship the file at twice
  # that size, under 100 KB. The exampleSite ships a
  # 640x640 avatar shown at 320x320, plus an 800x450
  # title-image.png for posts (see hello-project.md).
  [params.avatar]
    path = "images/avatar.png"
    alt = "Your Name portrait"
    width = 320
    height = 320

  # How post dates are shown, everywhere. This is a Go
  # reference-date layout: write the date "2 Jan 2006" the way
  # you want every date to look.
  #   dateFormat = "2006-01-02"        -> 2026-12-20
  #   dateFormat = "January 2, 2006"   -> December 20, 2026
  #   dateFormat = "2 Jan 2006 15:04"  -> 20 Dec 2026 11:51
  dateFormat = "2 Jan 2006"

  # Button under each post summary on the homepage.
  # There is no "read less": summaries never expand inline.
  readMoreText = "Read more"

  # RSS discovery link + footer subscribe button.
  # showRSS = true   # default: off — set true to show RSS discovery link + footer button
  # rssTitle = "My Blog RSS feed"  # default: "<site title> RSS feed"

  # Table of contents at the top of posts that enable it
  # (per-post front matter: table-of-contents = true).
  # showTOC = true   # default: off — set true to allow table of contents

```

Your site config also wants:

```toml
enableRobotsTXT = true
summaryLength = 1

[pagination]
  pagerSize = 5   # homepage posts per page (Hugo native)

[markup.goldmark.renderer]
  unsafe = true   # shortcodes emit raw HTML

[taxonomies]
  category = "categories"  # the lanes: essays/projects/notes
  tag = "tags"             # freeform topics
```

## Content


- `content/specimen.md` — every typography feature on one
  page. Keep it as a reference or delete it; your call.
  - Quick access: `localhost:1313/specimen/`
- `content/posts/` — posts. Exactly one category each
  (`essays`, `projects` or `notes` — the lane); `tags`
  are freeform topics, as many as you like or none.
- `content/sidebar/code-and-contact.md` — the Code &
  contact header (`title`) and links (`name`, `link`,
  `note`). Delete the file to hide the block. The
  portrait itself is
  `[params.avatar]` in `hugo.toml` (see Configuration).
- `content/sidebar/_index.md` — Hugo plumbing only
  (`headless: true`, no public `/sidebar/` page); the
  editable files are the named ones beside it.
- `content/sidebar/bio.md`, `content/sidebar/basic-info.md` —
  the little sidebar boxes. Each is optional, in any
  combination: keep both, either one, or neither. Delete
  `basic-info.md` (or `bio.md`) to disable that box; no
  params or config needed, and no empty box is left behind.

### Creating posts

The examples below have the files with the timestamp first, so posts sort in the file manager. The timestamp is stripped back off for the title. 

This is especially handy once your blog grows past 10 posts, 
and you won't need to guess which post was created when!

A post starts off with draft set to true (`draft = true`). 
If you can't see your post, make sure you have set the `draft = false`!

Plain post, one file:

```sh
hugo new content -k post posts/$(date +%Y%m%d_%H%M%S)-my-title.md
```

Below: create a page bundle (folder with `index.md`, images dropped next to it, listed in `title-images`):

```sh
hugo new content -k imaged-post posts/$(date +%Y%m%d_%H%M%S)-my-title
```

## Project posts

Put your projects front and center! The theme renders
a big PLAY button on the homepage and the post page:

```toml
[[projects]]
name = "My Game"
slug = "my-game"   # plays /projects/my-game/
github = "https://github.com/you/my-game"  # optional
download = "/files/my-game.zip"            # optional
```

The game file lives at `static/projects/my-game/index.html`;
if it is missing the build fails loudly instead of shipping a
dead button. No slug? Use `play = "/somewhere.html"` instead.
Repeat the `[[projects]]` block for two games in one post.

## License

GPL-3.0, same as neopost. Fonts in `static/fonts/` keep their
own OFL licenses, included next to them. The background tile is an original generated seigaiha-style pattern for this theme.
