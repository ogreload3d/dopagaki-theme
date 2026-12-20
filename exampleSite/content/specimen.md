---
title: "Typography Specimen"
date: 2026-11-23
draft: false
---

# Typography Specimen

*A little publishing laboratory. Every live example below is paired with the exact code that made it — copy, paste, done. No bs.*

```
{{</* layout/center */>}}
{{</* smallcaps */>}}EXAMPLE PRESS · ESTABLISHED 2026{{</* /smallcaps */>}}

Issue No. 001 · November 23rd, 2026
{{</* /layout/center */>}}
```

{{< layout/center >}}
{{< smallcaps >}}EXAMPLE PRESS · ESTABLISHED 2026{{< /smallcaps >}}

Issue No. 001 · November 23rd, 2026
{{< /layout/center >}}

---

## 01. Type specimens

```markdown
Normal body text. The quick brown fox jumps over the lazy dog.

{{</* smallcaps */>}}small caps text — the quick brown fox{{</* /smallcaps */>}}

**Bold text** and *italic text* and ***bold italic text***.

~~Strikethrough text~~ and `inline code`.
```

Normal body text. The quick brown fox jumps over the lazy dog. Pack my box with five dozen liquor jugs.

{{< smallcaps >}}small caps text — the quick brown fox{{< /smallcaps >}}

**Bold text** and *italic text* and ***bold italic text***.

~~Strikethrough text~~ and `inline code`.

## 02. Display typography

```markdown
# Heading One

## Heading Two

### Heading Three

#### Heading Four

{{</* layout/overline label="SECTION HEADING · 001" */>}}
## An Overlined Heading
{{</* /layout/overline */>}}
```

# Heading One

## Heading Two

### Heading Three

#### Heading Four

{{< layout/overline label="SECTION HEADING · 001" >}}
## An Overlined Heading
{{< /layout/overline >}}

## 03. Drop caps and initials

`dropcapped-intro`: you feed in the exact intro sentence — first letter becomes the drop cap, the rest of that sentence is small caps. The text between the tags is the rest of the paragraph (may be empty):

```
{{</* dropcapped-intro intro="There once was a little corner of the internet" */>}}
where people built strange websites, exchanged ideas and talked to strangers.
{{</* /dropcapped-intro */>}}
```

{{< dropcapped-intro intro="There once was a little corner of the internet" >}}
where people built strange websites, exchanged ideas and talked to strangers.
{{< /dropcapped-intro >}}

```
{{</* dropcapped-intro intro="\"Quoted openings work too,\" she said," */>}}
and the quote rides along with the drop cap.
{{</* /dropcapped-intro */>}}
```

{{< dropcapped-intro intro="\"Quoted openings work too,\" she said," >}}
and the quote rides along with the drop cap.
{{< /dropcapped-intro >}}

```
{{</* dropcapped-intro intro="Four words only here." */>}}{{</* /dropcapped-intro */>}}
```

{{< dropcapped-intro intro="Four words only here." >}}{{< /dropcapped-intro >}}

```
{{</* initial "D" */>}}ecorative initials can be used at the beginning of a section or as standalone ornaments.

{{</* dropcap "W" */>}}ell, here we are — one manually chosen floated letter, no small-caps intro.
```

{{< initial "D" >}}ecorative initials can be used at the beginning of a section or as standalone ornaments.

{{< dropcap "W" >}}ell, here we are — one manually chosen floated letter, no small-caps intro.

## 04. Editorial elements

```
{{</* editorial/pullquote */>}}
The internet used to feel like a place you visited, not a product that followed you around.
{{</* /editorial/pullquote */>}}

A normal paragraph continues here after the pull quote.

{{</* ornament "❧" */>}}

{{</* ornament "⁂" */>}}

{{</* ornament "✦" */>}}
```

{{< editorial/pullquote >}}
The internet used to feel like a place you visited, not a product that followed you around.
{{< /editorial/pullquote >}}

A normal paragraph continues here after the pull quote.

{{< ornament "❧" >}}

{{< ornament "⁂" >}}

{{< ornament "✦" >}}

## 05. Centered compositions

```
{{</* layout/center */>}}
# The Midnight Edition

*An independent publication.*

{{</* smallcaps */>}}Volume I · Number 001{{</* /smallcaps */>}}
{{</* /layout/center */>}}
```

{{< layout/center >}}
# The Midnight Edition

*An independent publication.*

{{< smallcaps >}}Volume I · Number 001{{< /smallcaps >}}
{{< /layout/center >}}

## 06. Lists

```markdown
- First item
- Second item
  - Nested item
  - Another nested item
- Third item

1. First item
2. Second item
   1. Nested numbered item
   2. Another nested numbered item
3. Third item
```

Unordered list:

- First item
- Second item
  - Nested item
  - Another nested item
- Third item

Ordered list:

1. First item
2. Second item
   1. Nested numbered item
   2. Another nested numbered item
3. Third item

## 07. Blockquotes

```markdown
> The proper function of a publishing system is to make publishing possible.
>
> — A completely made-up quotation
```

> The proper function of a publishing system is to make publishing possible.
>
> — A completely made-up quotation

## 08. Tables

```markdown
| Publication | Year | Format |
|---|---:|---|
| Journal No. 1 | 2026 | Print |
| Journal No. 2 | 2026 | Digital |
| Journal No. 3 | 2027 | Print |
```

| Publication | Year | Format |
|---|---:|---|
| Journal No. 1 | 2026 | Print |
| Journal No. 2 | 2026 | Digital |
| Journal No. 3 | 2027 | Print |

A wider table keeps its columns and scrolls sideways inside its box on a phone, instead of squeezing. Numbers right-align with `---:` in the Markdown:

```markdown
| Publication | Year | Pages | Format | Notes |
|---|---:|---:|---|---|
| **Journal No. 1** | 2026 | 128 | Print | The one with the [long editorial](https://example.com) about paper stock |
| Journal No. 2 | 2026 | 96 | Digital | Screens only, sadly |
| Journal No. 3 | 2027 | 144 | Print | Back to paper |
```

| Publication | Year | Pages | Format | Notes |
|---|---:|---:|---|---|
| **Journal No. 1** | 2026 | 128 | Print | The one with the [long editorial](https://example.com) about paper stock |
| Journal No. 2 | 2026 | 96 | Digital | Screens only, sadly |
| Journal No. 3 | 2027 | 144 | Print | Back to paper |

## 09. Code specimens

Write inline code with single backticks and blocks with triple backticks plus a language name:

````markdown
Inline code like `hugo serve` sits in a sentence.

```ruby
class BulletinBoard
  def publish(message)
    @messages << message
  end
end
```

```
A plain block with no language.
```
````

Inline code like `hugo serve` sits in a sentence, and a block like this keeps its shape (long lines scroll inside the box on a phone):

```ruby
class BulletinBoard
  def initialize
    @messages = []
  end

  def publish(message)
    @messages << message
  end
end
```

```
A plain block with no language, and one deliberately long line that should scroll sideways inside its box rather than widening the whole page on a phone screen.
```

## 10. Footnotes

```markdown
This is a sentence with a footnote.[^1]

[^1]: This is an example footnote.
```

This is a sentence with a footnote.[^1]

[^1]: This is an example footnote.

## 11. Editorial columns

### Two-column layout

Each column must be wrapped in `layout/column` — title and body together, or the grid interleaves them:

```
{{</* layout/columns count="2" */>}}
{{</* layout/column */>}}

**First column**

The printed page has always been a playground for typography and layout. Columns allow longer passages to breathe.

{{</* /layout/column */>}}
{{</* layout/column */>}}

**Second column**

A second column creates a more traditional editorial composition, reminiscent of newspapers and literary journals.

{{</* /layout/column */>}}
{{</* /layout/columns */>}}
```

{{< layout/columns count="2" >}}
{{< layout/column >}}

**First column**

The printed page has always been a playground for typography and layout. Columns allow longer passages to breathe.

{{< /layout/column >}}
{{< layout/column >}}

**Second column**

A second column creates a more traditional editorial composition, reminiscent of newspapers and literary journals.

{{< /layout/column >}}
{{< /layout/columns >}}

### Three-column layout

Same thing, `count="3"` and three wrapped columns:

```
{{</* layout/columns count="3" */>}}
{{</* layout/column */>}}

**ONE**

Short editorial snippets and notes.

{{</* /layout/column */>}}
{{</* layout/column */>}}

**TWO**

Small announcements and publication details.

{{</* /layout/column */>}}
{{</* layout/column */>}}

**THREE**

References, credits and other information.

{{</* /layout/column */>}}
{{</* /layout/columns */>}}
```

{{< layout/columns count="3" >}}
{{< layout/column >}}

**ONE**

Short editorial snippets and notes.

{{< /layout/column >}}
{{< layout/column >}}

**TWO**

Small announcements and publication details.

{{< /layout/column >}}
{{< layout/column >}}

**THREE**

References, credits and other information.

{{< /layout/column >}}
{{< /layout/columns >}}

## 12. Media shortcodes

Two media shortcodes, both earning their keep. House sizes, all under 100 KB: profile picture 640x640 shown at 320x320 (`[params.avatar]` in `hugo.toml`), post title image 800x450, social card (`images` front matter) 1200x630, favicon square 512x512.

### `img` — a captioned figure, centred

Purpose: an image with required alt text, an optional caption, an optional link, and optional mouse-over text. The figure is only as wide as the image and centres itself in the column. Captions are Markdown, so emphasis and links work; `caption-style="smallcaps"` makes the whole caption small caps, and a nested `smallcaps` shortcode can pick out just part of it.

```
{{</* img src="/images/avatar.png" alt="The example profile picture" caption="**Figure one.** A *caption* with a [link home](/)." mouse="Mouse-over text lives here" link="/" */>}}
```

{{< img src="/images/avatar.png" alt="The example profile picture" caption="**Figure one.** A *caption* with a [link home](/)." mouse="Mouse-over text lives here" link="/" >}}

The same figure with a funky small-caps caption:

```
{{</* img src="/images/avatar.png" alt="The example profile picture" caption="the profile picture, in small caps" caption-style="smallcaps" */>}}
```

{{< img src="/images/avatar.png" alt="The example profile picture" caption="the profile picture, in small caps" caption-style="smallcaps" >}}

And a caption where only part is small caps, via a nested shortcode inside the caption (note the backtick-quoted caption):

```
{{</* img src="/images/avatar.png" alt="The example profile picture" caption=`{{< smallcaps >}}figure three.{{< /smallcaps >}} Only the label is small caps; the rest talks normally.` */>}}
```

{{< img src="/images/avatar.png" alt="The example profile picture" caption=`{{< smallcaps >}}figure three.{{< /smallcaps >}} Only the label is small caps; the rest talks normally.` >}}

`class="img-wide"` stretches a figure to the full column:

```
{{</* img src="/images/avatar.png" alt="The example profile picture" caption="Wide mode: the figure takes the whole column." class="img-wide" */>}}
```

{{< img src="/images/avatar.png" alt="The example profile picture" caption="Wide mode: the figure takes the whole column." class="img-wide" >}}

Inside `layout/columns`, each figure stays in its column and centres there. On a phone the columns stack, pictures included:

```
{{</* layout/columns count="2" */>}}
{{</* layout/column */>}}
{{</* img src="/arches.png" alt="A small arches graphic" caption="Left column." */>}}
{{</* /layout/column */>}}
{{</* layout/column */>}}
{{</* img src="/images/avatar.png" alt="The example profile picture" caption="Right column." */>}}
{{</* /layout/column */>}}
{{</* /layout/columns */>}}
```

{{< layout/columns count="2" >}}
{{< layout/column >}}
{{< img src="/arches.png" alt="A small arches graphic" caption="Left column." >}}
{{< /layout/column >}}
{{< layout/column >}}
{{< img src="/images/avatar.png" alt="The example profile picture" caption="Right column." >}}
{{< /layout/column >}}
{{< /layout/columns >}}

Inside `layout/center` it also behaves, though it hardly needs the help since it centres itself:

```
{{</* layout/center */>}}
{{</* img src="/images/avatar.png" alt="The example profile picture" caption="Centred in a centred block." */>}}
{{</* /layout/center */>}}
```

{{< layout/center >}}
{{< img src="/images/avatar.png" alt="The example profile picture" caption="Centred in a centred block." >}}
{{< /layout/center >}}

### `vid` — a responsive embedded video

Purpose: embed a video player at the full width of the column in a 16:9 box, on a phone as well as a desktop. YouTube embeds are rewritten to the no-cookie domain and load lazily, but a third-party player still loads. Give it a `title` so screen readers know what it is.

```
{{</* vid src="https://www.youtube-nocookie.com/embed/vWz9VN40nCA" title="Embedded video from a post" */>}}
```

{{< vid src="https://www.youtube-nocookie.com/embed/vWz9VN40nCA" title="Embedded video from a post" >}}

## 13. Categories and tags

Categories are the lanes: every post is exactly one of `essays`, `projects` or `notes`, and that choice sets its kicker and title size. Tags are freeform topics, as many or as few as a post wants:

Front matter of a post, the whole thing:

```toml
+++
title = "My Post Title"
date = 2026-12-20T12:00:00+09:00
draft = false
description = "One sentence, ~155 characters, for search results and link previews."
images = ["/images/my-post.png"]   # optional link-preview image
categories = ["essays"]            # exactly one lane: essays, projects or notes
tags = ["typography", "publishing"]  # freeform topics, or []
+++
```

Tags show up in three places: a smaller second row under the category buttons in the homepage fold (with counts, and only once any tag exists), the footer of each tagged post, and the [all tags index](/tags/), also with counts. On a phone the fold stays shut, so the first post still gets the screen.

## 14. Project posts

A project post declares what it made in front matter and gets a big PLAY button on the homepage summary and the post page. `slug` plays `/projects/<slug>/` and the build fails loudly if `static/projects/<slug>/index.html` does not exist, so a dead button cannot ship. `github` and `download` are optional; repeat the block for two games in one post; use `play = "/somewhere.html"` when there is no slug:

```toml
[[projects]]
name = "Santa's Holiday Bowling"
slug = "santas-holiday-bowling"   # plays /projects/santas-holiday-bowling/
github = "https://github.com/you/santa"  # optional
download = "/files/santa.zip"      # optional

[[projects]]
name = "Second Game In The Same Post"
play = "/somewhere.html"          # no slug? give the play URL directly
```

---

## 15. Creating posts

Two archetypes, timestamp first so posts sort in the file manager (the timestamp is stripped back off for the title). A plain post is one file:

```sh
hugo new content -k post posts/$(date +%Y%m%d_%H%M%S)-my-title.md
# creates content/posts/20261220_123000-my-title.md, title "My Title"
```

A post with its own images is a page bundle, a folder with `index.md` inside; drop the images next to it and list them in `title-images`:

```sh
hugo new content -k imaged-post posts/$(date +%Y%m%d_%H%M%S)-my-title
# creates content/posts/20261220_123000-my-title/index.md
# put cover.jpg in that folder, title-images = ['cover.jpg']
```

Both start as drafts with one lane category, freeform tags, and the scraper fields (`description`, `images`) ready to fill.

---

{{< layout/center >}}
{{< ornament "❧" >}}

{{< smallcaps >}}END OF SPECIMEN{{< /smallcaps >}}

*Printed with care, in the digital age.*
{{< /layout/center >}}

## Sidebar files

The sidebar boxes are plain named files in
`content/sidebar/`. Delete a file to hide its box.
(`_index.md` in that folder is Hugo plumbing only —
`headless: true` stops a public `/sidebar/` page.
Nothing to edit in it.)

- `bio.md` — the short bio under the portrait.
- `basic-info.md` — the little fact box (optional).
- `code-and-contact.md` — header plus links:

```yaml
---
headless: true
title: "Code & contact"
links:
    - link: "https://github.com/your-name"
      name: "GitHub"
      note: "games, projects and code in progress"
    - link: "mailto:you@example.com"
      name: "you@example.com"
      note: "For business inquiries — yes, hire me."
---
```

The `title` is the header shown on desktop and in the
mobile fold; each link needs `name` and `link`, `note`
is the small line under it.
