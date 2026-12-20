+++
# Create a post with its own images (a page bundle: a folder
# with index.md inside, images dropped next to it):
#   hugo new content -k imaged-post posts/$(date +%Y%m%d_%H%M%S)-my-title
# Then put e.g. cover.jpg in that folder and list it in
# title-images below. The timestamp is stripped for the title.
# Front matter is what search engines and social scrapers read.
# Fill description in; everything else has a sane default.
title = '{{ replace (replaceRE `^[0-9]{8}_[0-9]{6}-` "" .File.ContentBaseName) "-" " " | title }}'
date = '{{ .Date }}'
author = '{{ .Site.Params.author }}'
# Drafts do not build or publish. Flip to false when ready.
draft = true
# Category is the lane: exactly one of essays, projects
# or notes. It sets the kicker and title size.
categories = ['notes']
# Tags are freeform topics. Add whatever, or leave empty.
tags = []
# One sentence, about 155 characters, for search results and
# social cards (meta description + og:description). If left
# empty, scrapers get the summary above the more divider instead.
description = ''
# Social card image (og:image). First entry wins; a path in
# static/ or a file next to this post. 1200x630, under
# 100 KB. Empty = first
# title-image below, else the site favicon.
images = []
# Images live in this folder, next to index.md. List file
# names here; shown under the summary on homepage and post page.
# 800x450 (16:9), under 100 KB, is the house size.
# Alt text comes from the post title; use the img shortcode
# in the body when an image needs a real caption/alt.
title-images = []
ending-images = []
# Project posts: declare the thing you made, get a big PLAY
# button on the homepage and post page. slug plays
# /projects/<slug>/ (the file must exist in static/projects/,
# or the build fails loudly). github/download are optional.
# No slug? Use play = "/somewhere.html" instead.
# Repeat the [[projects]] block for a post with two games.
# [[projects]]
# name = 'My Game'
# slug = 'my-game'
# github = 'https://github.com/you/my-game'
table-of-contents = false
toc-auto-numbering = true
+++

<!--
Opening goes here, above the more divider: it becomes the
homepage summary and the scraper fallback text. Delete this
comment and write. Fancy version, optional:
{{< dropcapped-intro intro="The exact sentence you want in small caps." >}}
Rest of the opening paragraph.
{{< /dropcapped-intro >}}
-->

<!--more-->

<!-- Rest of the post below the divider. -->
