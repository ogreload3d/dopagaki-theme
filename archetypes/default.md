+++
title = '{{ replace (replaceRE `^[0-9]{8}_[0-9]{6}-` "" .File.ContentBaseName) "-" " " | title }}'
date = '{{ .Date }}'
author = '{{ .Site.Params.author }}'
# Drafts do not build or publish. Flip to false when ready.
draft = true
# One sentence for search results and social cards
# (meta description + og:description). Empty is fine:
# scrapers then fall back to the page summary.
description = ''
# Social card image (og:image), first entry wins.
# 1200x630, under 100 KB. Empty = the site favicon.
images = []
+++
