# Chinese–Japanese Pivot Data

**This repository publishes the CC BY-SA 4.0 derived data files actually shipped with the app, together with their file-format specifications.**
Internal intermediate tables, scoring/feature tables, review patch tables, and proprietary wordlists used to generate these artifacts are not in the public scope.
It contains no product code, no build tools, and no end-user features.

本仓库公开的是 **App 随包分发的 CC BY-SA 4.0 派生数据及其格式说明**（中日英对照词典 `pivot_lite.bin` / `pivot_full.sqlite.gz`、中文输入词库源 `zh-dict/`、中文联想预置表 `assoc/`、字级书面语 n-gram 表 `zh_ngram.bin` / `ja_ngram.bin`，以及与 `pivot_full.sqlite` 例句表逐行对应的 `examples/`）；生成它们用的内部中间表不在公开范围。

The data is derived from **CC-CEDICT** (Chinese→English), **JMdict** (Japanese→English), **Wikipedia** (Chinese & Japanese), and **RealPersonaChat** (Japanese dialogue), plus Apache-2.0 / MIT / CC BY 2.0 FR sources. As a result, everything in this repository
**must** be licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.en):
commercial use and modification are allowed, but **modified versions must be distributed under the same license**, and the attributions below must be kept.

## Files

**Large files are release assets of [Release `data-2026-12-19`](https://github.com/pilafbigking/ime-pivot-data/releases/tag/data-2026-12-19)**
(to avoid bloating git history); small files live in the repository. This batch is the one shipped with the app: the sha256 of `pivot_lite.bin`, `pivot_full.sqlite`, `zh_ngram.bin`, `ja_ngram.bin`, `zh-dict/`, and `assoc/` matches the files installed with the app.

| Location | File | Size | Contents |
|---|---|---|---|
| Release | `pivot_lite.bin` | 29.2 MB | 50k-tier binary (shipped with the keyboard): 151,878 entries (56,858 Chinese headwords / 33,404 Japanese headwords) |
| Release | `pivot_full.sqlite.gz` | 38.9 MB | Full dictionary (SQLite, gzip, shipped with the host app): 200,000 entries / 200,000 senses / 269,870 inflections / 183,381 example sentences |
| Release | `zh_ngram.bin` | 70.8 MB | Chinese 6-gram character-level written-language memory (stupid backoff hash table, read-only mmap; derived from Chinese Wikipedia first paragraphs, Tatoeba `cmn`, LCCC, Qwen2.5-0.5B generated text, and project-authored sentences; contains hashed 1–6 char frequency statistics only, no source text); see [`formats/zh_ngram.md`](formats/zh_ngram.md) |
| Release | `ja_ngram.bin` | 26.8 MB | Japanese 6-gram character-level written-language memory (`mozc/ja_ngram.bin` in app; derived from Japanese Wikipedia first paragraphs, RealPersonaChat train split, and Tatoeba `jpn`; contains hashed 1–6 char frequency statistics only, no source text); see [`formats/zh_ngram.md`](formats/zh_ngram.md) |
| Repo | `examples/pivot_examples.tsv.gz` | 5.3 MB | Example-sentence extract matching the `example` table of `pivot_full.sqlite` row-for-row: 183,381 sentences, each with its Tatoeba sentence id |
| Repo | `zh-dict/` | ~10 MB | **Chinese input dictionary source** (50k-tier rime dictionary source `tri_zh_pinyin.5w.dict.yaml` + supplementary word list `cedict_supplement.tsv` + Chinese Wikipedia title words `zh_wiki_titles.tsv` + upstream license texts); see [`zh-dict/README.md`](zh-dict/README.md) |
| Repo | `assoc/` | 986 KB | **Chinese next-word association preset** shipped inside the keyboard (31,494 headwords / 88,737 next-word pairs; rebuilt 2026-12-19), derived from the 50k-tier dictionary above + Tatoeba; see [`assoc/README.md`](assoc/README.md) |
| Repo | `manifest.json` | — | Per-file byte size, sha256, location, download URL, and provenance |
| Repo | `formats/` | — | `pivot_lite.md` (binary format), `pivot_full.md` (SQLite schema), `assoc_preset.md` (association table format), `zh_ngram.md` (`zh_ngram.bin` & `ja_ngram.bin` binary format) |

`.bin` and `.sqlite` are meant to be mmap'd / queried directly at runtime; their formats are fully documented in `formats/`.

```bash
# Download the release assets (or click them on the release page)
for f in pivot_lite.bin pivot_full.sqlite.gz zh_ngram.bin ja_ngram.bin; do
  curl -LO "https://github.com/pilafbigking/ime-pivot-data/releases/download/data-2026-12-19/$f"
done
```

## Verification

```bash
# Verify the files present in the current directory (small repo files by relative path; release assets in the current directory)
python3 - <<'PY'
import json, hashlib, os
for name, v in json.load(open('manifest.json'))['files'].items():
    path = name if os.path.exists(name) else os.path.basename(name)
    if not os.path.exists(path): continue
    ok = hashlib.sha256(open(path, 'rb').read()).hexdigest() == v['sha256']
    print('OK ' if ok else 'BAD', name)
PY
```

## Previous versions

The first release of 2026-10-27 no longer matches the app's source data and was removed from the current file tree on 2026-11-05; the rights of anyone who already obtained previous versions under CC BY-SA 4.0 are unaffected.

Starting with `data-2026-12-19`, internal intermediate pipeline tables (`tables/`, `pivot_candidates.tsv.gz`, `pivot_refined.tsv.gz`) are no longer published here; this repository publishes the final CC BY-SA 4.0 derived artifacts actually distributed with the app and their format specifications.

## Attribution (must be kept)

| Source | Used for | License |
|---|---|---|
| [CC-CEDICT](https://cc-cedict.org/) (**MDBG** and contributors) | Chinese headwords, pinyin, English glosses | CC BY-SA 4.0 |
| [JMdict](https://www.edrdg.org/jmdict/j_jmdict.html) (**EDRDG**) | Japanese headwords, kana, parts of speech, glosses | CC BY-SA 4.0 |
| [Chinese Wikipedia](https://zh.wikipedia.org/) (Wikipedia contributors) | `zh-dict/zh_wiki_titles.tsv` (2026-12-02 title dump `zhwiki-latest-all-titles-in-ns0.gz`) and `zh_ngram.bin` (first paragraphs `zhwiki-p1`, frequency statistics & hashing only) | CC BY-SA 4.0 |
| [Japanese Wikipedia](https://ja.wikipedia.org/) (Wikipedia contributors) | `ja_ngram.bin` (first paragraphs `jawiki-p1`, frequency statistics & hashing only) | CC BY-SA 4.0 |
| [RealPersonaChat](https://github.com/nu-dialogue/real-persona-chat) (**nu-dialogue**) | `ja_ngram.bin` (first 80% dialogue train split, frequency statistics & hashing only) | CC BY-SA 4.0 |
| [LCCC](https://github.com/thu-coai/CDial-GPT) (**thu-coai**, Copyright (c) 2020 lemon234071) | `zh_ngram.bin` (base train split, frequency statistics & hashing only) | MIT |
| [Qwen2.5-0.5B](https://huggingface.co/Qwen/Qwen2.5-0.5B) (Alibaba Cloud) | Synthetic training text for `zh_ngram.bin` (frequency statistics & hashing only; no model weights or source text included) | Apache-2.0 |
| [rime-pinyin-simp](https://github.com/rime/rime-pinyin-simp) | `zh-dict/` main-dictionary entries, pinyin, word frequencies | Apache-2.0 |
| [jieba](https://github.com/fxsjy/jieba) | `zh-dict/` long-tail words and frequencies | MIT |
| [pinyin-data](https://github.com/mozillazg/pinyin-data) | `zh-dict/` per-character readings | MIT |
| [chinese-poetry](https://github.com/chinese-poetry/chinese-poetry) (Copyright (c) 2016 JackeyGao) | `zh-dict/` classical poetry half-lines | MIT |
| [OpenMultilingualWordNet](https://github.com/omwn/omw-data) (NICT Japanese WordNet, COW Chinese Open WordNet) | Chinese–Japanese sense-alignment evidence (build time only) | WordNet-style permissive license (commercial use allowed; no share-alike required) |
| [Tatoeba](https://tatoeba.org/) | Example sentences (`examples/`, **sentence ids kept per sentence, traceable to original authors**), `assoc/`, `zh_ngram.bin`, and `ja_ngram.bin` | CC BY 2.0 FR (partly CC0) |
| [OpenCC](https://github.com/BYVoid/OpenCC) | Simplified/Traditional character tables (build time only) | Apache-2.0 |
| [Unihan](https://www.unicode.org/charts/unihan.html) | Glyph variants (build time only) | Unicode License v3 |

**EDRDG attribution requirement**: data derived from JMdict must credit EDRDG as the source and retain its license notice.

## Data versions

```
CC-CEDICT      2026-09-27
JMdict         2026-09-26
Tatoeba        2026-10-24
OpenCC         1.1.9
Unihan         16.0.0
zhwiki titles  2026-12-02
```

- `data-2026-12-19`: rebuilt `pivot_lite.bin` (151,878 entries) and `pivot_full.sqlite` (200,000 entries / 183,381 examples; all 81,156 shipped-tier entries included) together with `examples/pivot_examples.tsv.gz`, `zh-dict/` (`tri_zh_pinyin.5w.dict.yaml` 231,207 entries, `cedict_supplement.tsv` 125,415 entries), and `assoc/assoc_preset_zh.bin` (31,494 headwords / 88,737 pairs). Added three CC BY-SA 4.0 derived files to the public release: `zh_ngram.bin` (70.8 MB), `ja_ngram.bin` (26.8 MB, shipped as `mozc/ja_ngram.bin`), and `zh-dict/zh_wiki_titles.tsv` (18,233 Chinese Wikipedia title words), along with `formats/zh_ngram.md` and updated `formats/pivot_lite.md`. Tightened repository scope to shipped CC BY-SA 4.0 derived artifacts and format specs only (internal intermediate tables are no longer published).
- Earlier releases (`data-2026-12-03`, `data-2026-12-01`, `data-2026-11-25b`, `data-2026-11-25`, `data-2026-11-24`, `data-2026-11-23b`, `data-2026-11-23`, `data-2026-11-13`, `data-2026-11-05`): previous builds of the pivot and dictionary artifacts. See `manifest.json` for the current release's sha256 values.

## What is not included

- **Code**: the product and build tools are not in this repository, nor anywhere in its history.
- **Internal intermediate pipeline tables**: intermediate candidate/feature/scoring tables, review patch tables, and proprietary seed/override tables used internally to generate the shipped artifacts are not published here.
- **Honorific (keigo) data**: `keigo.bin` is a separate proprietary dataset, not covered by CC BY-SA, and licensed separately.
- **Items not shipped**: `pivot_ids.tsv`, the 100k / 200k comparison-experiment tiers, archived LLM trial runs, and WikiMatrix pairs (not incorporated into the artifacts).
- **Evaluation sets and annotations**: also proprietary assets, not distributed with this repository.
- **Raw source data**: get CC-CEDICT / JMdict / Wikipedia / RealPersonaChat / Tatoeba from their upstream projects; this repository provides derived results only.

## Feedback

Data issues (wrong pairings, missing words, incorrect readings) are welcome as GitHub issues — just include the `entry_id` or the word pair.
