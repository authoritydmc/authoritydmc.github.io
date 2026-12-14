---
layout: post
title: "spell-lab: spellchecking with Bloom filters, tries and BK-trees"
date: 2026-12-14T17:00:00+05:30
canonical_url: https://dev.to/authoritydmc/spell-lab-spellchecking-with-bloom-filters-tries-and-bk-trees-15c5
tags:
  - rust
  - opensource
  - programming
  - showdev
---

A spellchecker needs to answer three questions fast: is this word real, what did you probably mean, and how confident am I? **spell-lab** is a Rust REST API that answers all three with a layered pipeline instead of one big dictionary scan. (AI-assisted; directed, reviewed and tested with load and correctness tests.)

![Spell-lab web interface](https://raw.githubusercontent.com/authoritydmc/spell-lab/main/docs/screenshot.png)

## The pipeline

1. **Bloom filter first** — O(1) rejection of obvious non-words without touching any tree. If it's definitely not a word, we never paid for a search.
2. **Compact prefix trie** — prefix search and autocompletion, plus Levenshtein automaton matching when walking the trie.
3. **BK-tree for fuzzy search** — the word list is indexed as a Burkhard–Keller metric tree partitioned by Levenshtein distance, so "words like this" is a bounded neighbourhood search, not a full scan.
4. **Human-error modelling on top** — Damerau transposition awareness (`ehad` → `head`), QWERTY-neighbour distance weighting (typing `w` for `e` costs less than typing `p`), and frequency-weighted confidence scoring from 0–100 using edit distance, keyboard geometry, source priority and corpus unigram frequencies.

## API shape

- `POST /api/v1/spell/check` — multi-token spellcheck
- `GET /api/v1/spell/suggest` — single-word ranked suggestions
- `GET /api/v1/spell/complete` — prefix autocompletion
- `POST /api/v1/spell/correct` — one-click auto-correction
- `/api/v1/dictionary/*` — per-user custom dictionaries (names, jargon, acronyms) in embedded `redb` storage, with bulk import/export (txt/csv/json) and in-memory caching
- `/api/v1/metrics` + `/api/v1/stats` — RSS/HWM, thread count, load, cache hit rates

Ships with an interactive React 19 + TypeScript test UI, runs on bare metal under systemd or in Docker on x86_64 and ARM64, and answers in sub-millisecond time on typical queries.

**Repo:** https://github.com/authoritydmc/spell-lab — MIT. The architecture doc (`docs/ARCHITECTURE.md`) goes deeper on the data structures if that's your thing.
