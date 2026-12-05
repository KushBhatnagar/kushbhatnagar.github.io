---
# hugo new --kind research-note content/posts/<slug>.md   (skill: .claude/skills/research-note/SKILL.md)
title: "<the research file's plain-language headline>"
date: {{ .Date | time.Format "2006-01-02" }}
draft: true
ShowToc: true
categories: ["research-notes"]
tags: []
url: /research-notes/{{ .File.ContentBaseName }}/
summary: ""        # one line for list pages (≤140 characters)
description: ""    # ~150 characters for search results
source: "<original story title>"
source_url: <link to the original story>
researched: YYYY-MM-DD   # the research file's date folder
digest: ""               # /tech-digest/<issue date>/ the story came from, if any
anthropic_disclosure: false   # true when the story involves Anthropic or Claude
---

{{< research-label >}}

**Original story:** [<title>](<url>) · <outlet> · <date>

**How to read the marks:** ✅ the source was read in full · ⚠️ seen only through search summaries, so check
before quoting · 🗣️ claimed · ❓ unclear.

## In one line

## What happened

## Why it matters to ordinary people

## The background you need

## Key terms, simply explained

## What's confirmed vs. what's claimed

## Different views

## What to watch next

## Sources
