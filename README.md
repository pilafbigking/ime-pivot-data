# Chinese–Japanese Pivot Data

**This repository has a single purpose: to provide, under CC BY-SA 4.0, the CC BY-SA derived data used by an input method (IME)** —
the Chinese–Japanese word pairs (repository root), the Chinese input dictionary source (`zh-dict/`), the Chinese next-word association preset (`assoc/`), and the character-level written-language n-gram tables (`zh_ngram.bin`, `ja_ngram.bin`).
It contains no product code, no build tools, and no end-user features.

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
| Release | `zh_ngram.bin` | 70.8 MB | Chinese 6-gram character-level written-language memory (stupid backoff hash table, read-only mmap; derived from Chinese Wikipedia first paragraphs, Tatoeba `cmn`, LCCC, Qwen2.5-0.5B generated text, and project-authored sentences; contains hashed 1–6 char frequency statistics only, no source text); see `formats/zh_ngram.md` |
| Release | `ja_ngram.bin` | 26.8 MB | Japanese 6-gram character-level written-language memory (`mozc/ja_ngram.bin` in app; derived from Japanese Wikipedia first paragraphs, RealPersonaChat train split, and Tatoeba `jpn`; contains hashed 1–6 char frequency statistics only, no source text); see `formats/zh_ngram.md` |
| Release | `pivot_candidates.tsv.gz` | 77.5 MB | **Source form**: 1,539,158 candidate pairs (TSV, gzip) |
| Release | `pivot_refined.tsv.gz` | 30.4 MB | Refined results: both `pivot_lite` and `pivot_full` are built from this |
| Repo | `examples/pivot_examples.tsv.gz` | 5.3 MB | Example-sentence cache: 183,381 sentences, each with its Tatoeba sentence id |
| Repo | `tables/` | 224 KB | Small hand-made / derived build-input tables: `pairs/` (pairings), `bridges/` (English bridge keys), `overrides/` (manual review verdicts), `seed/` (business vocabulary) |
| Repo | `zh-dict/` | ~10 MB | **Chinese input dictionary source** (50k-tier rime dictionary source `tri_zh_pinyin.5w.dict.yaml` + supplementary word list `cedict_supplement.tsv` + Chinese Wikipedia title words `zh_wiki_titles.tsv` + upstream license texts); see [`zh-dict/README.md`](zh-dict/README.md) |
| Repo | `assoc/` | 986 KB | **Chinese next-word association preset** shipped inside the keyboard (31,494 headwords / 88,737 next-word pairs; rebuilt 2026-12-19 with evaluation sentences held out), derived from the 50k-tier dictionary above + Tatoeba; see [`assoc/README.md`](assoc/README.md) |
| Repo | `manifest.json` | — | Per-file byte size, sha256, location, download URL, provenance, and reproduction notes |
| Repo | `formats/` | — | `pivot_lite.md` (binary format), `pivot_full.md` (SQLite schema), `assoc_preset.md` (association table format), `zh_ngram.md` (`zh_ngram.bin` & `ja_ngram.bin` binary format) |

**Start with `pivot_candidates.tsv.gz`**: it is the readable, editable source form.
`.bin` and `.sqlite` are meant to be mmap'd / queried directly at runtime; their formats are fully documented in `formats/`.

```bash
# Download the large files (or click them on the release page)
for f in pivot_lite.bin pivot_full.sqlite.gz zh_ngram.bin ja_ngram.bin pivot_candidates.tsv.gz pivot_refined.tsv.gz; do
  curl -LO "https://github.com/pilafbigking/ime-pivot-data/releases/download/data-2026-12-19/$f"
done
gunzip -c pivot_candidates.tsv.gz | head -2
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

The first release of 2026-10-27 (`pivot_lite*.bin`, `pivot_candidates.tsv.gz`, `pivot_full.sqlite.gz`) no longer matches the app's source data.
It was removed from the current file tree on 2026-11-05 but can still be found in git history (commit `e67510f`); the rights
of anyone who already obtained that version under CC BY-SA 4.0 are unaffected.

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
| [Tatoeba](https://tatoeba.org/) | Example sentences (`examples/`, **sentence ids kept per sentence, traceable to original authors**), sentence-pair evidence, `assoc/`, `zh_ngram.bin`, and `ja_ngram.bin` | CC BY 2.0 FR (partly CC0) |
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

`data-2026-12-19`: rebuilt `pivot_lite.bin` (151,878 entries) and `pivot_full.sqlite` (200,000 entries / 183,381 examples; all 81,156 shipped-tier entries included) together with `examples/pivot_examples.tsv.gz`, `zh-dict/` (`tri_zh_pinyin.5w.dict.yaml` 231,207 entries, `cedict_supplement.tsv` 125,415 entries), and `assoc/assoc_preset_zh.bin` (31,494 headwords / 88,737 pairs). Added three previously unpublished CC BY-SA 4.0 derived files to the public release: `zh_ngram.bin` (Chinese 6-gram written-language memory, 70.8 MB), `ja_ngram.bin` (Japanese 6-gram written-language memory, 26.8 MB, shipped as `mozc/ja_ngram.bin`), and `zh-dict/zh_wiki_titles.tsv` (18,233 Chinese Wikipedia title words), along with `formats/zh_ngram.md` and updated `formats/pivot_lite.md`.

Previous release `data-2026-12-03`: `pivot_lite.bin` and `pivot_full.sqlite` were regenerated together on 2026-12-02 (`data-2026-12-03`). Japanese-source words that the foreign row used to split into single characters (被災地 → 被災 + 地) now get whole-word entries chosen by fixed JMdict / CC-CEDICT rules (an AI model only nominated candidates; the dictionaries decide; `tables/pairs/t8_3_wholeword.tsv`), and more high-exposure mistranslations were fixed with dictionary evidence (`tables/overrides/zzz_t8_3_mistranslations.tsv`, e.g. the auxiliary ます no longer maps to 海; English-source defaults in `tables/bridges/t8_3_en_audit.tsv`). On real Japanese news / mixed text, the share of single-character fallback went from 10.73% to 6.66% (news 13.75% → 9.51%). The full dictionary again contains every 50k-tier entry, and `examples/` was rebuilt with it. Previous release `data-2026-12-01`: `pivot_lite.bin` was regenerated on 2026-11-30; `pivot_full.sqlite` and `examples/` were the build of 2026-11-25 after the English default-sense audit. Chinese multi-character words that the foreign row used to split into single characters now get whole-word entries, chosen by fixed CC-CEDICT / JMdict rules (an AI model only nominated candidates; the dictionaries decide; `tables/pairs/zh_wholeword_t7_2.tsv`), and a few high-exposure mistranslations were fixed with dictionary evidence (`tables/overrides/zz_t7_2_mistranslations.tsv`, e.g. 金融业 no longer maps to 堤防). On real Chinese news / mixed text, the share of single-character fallback went from 15.7% to 10.9% (Chinese→Japanese) and from 16.4% to 11.4% (Chinese→English). Build-input tables used since 2026-11-25 are now published too (`tables/bridges/usage_new.tsv`, `default_audit.tsv`, `en_audit.tsv`). `zh-dict/` was regenerated on 2026-11-29 (adds classical poetry half-lines from chinese-poetry, MIT). Previous release `data-2026-11-25b`: common English words that had no foreign-row entry (`currently`, `respectively`, `recipe`) got an English key on an existing 50k-tier entry; an AI model picked the Chinese / Japanese headword **only among tier headwords whose own dictionary gloss contains the English word** (`tables/bridges/en_usage.tsv`, 1,396 words). Among the 20,000 most frequent English content words, whole-word coverage went from 71.3% to 80.3%. Earlier the same day (`data-2026-11-25`): common words that had no whole-word entry in the 50k tier were added by real-usage frequency (wordfreq 3.1.1, CC BY-SA 4.0): for each such word, an AI model picked the right counterpart **only among the existing candidate pairs** (`tables/bridges/usage_pairs.tsv`, 6,337 pairs; pairs whose other side is a single character are skipped), e.g. `互联网` → インターネット, `シリーズ` → 系列. Among the 20,000 most frequent content words, whole-word coverage went from 65.6% to 84.0% (Chinese) and from 58.2% to 74.9% (Japanese). Previous release `data-2026-11-24`: the English index can now pick a different entry per target language (posting flags bit1 / bit2 = "not for Chinese / not for Japanese", see `formats/pivot_lite.md` §7; `version` stays 1 and older readers behave as before); defaults for the 5,000 most frequent English words are chosen per target by Tatoeba sentence-pair association (`tables/bridges/en_rank.tsv`) among entries the target-side dictionary attests (`me` → 我 / 私, `do` → 做 / する, `is` → 是); common Chinese words that were split into single characters for Chinese→Japanese are now added when both dictionaries attest a rare shared gloss (`论坛` → フォーラム). Earlier releases: 2026-11-23b (clone entries, filled entries and acronyms in the English index) and 2026-11-23 (T5-7). `pivot_candidates` / `pivot_refined` are content-identical to `data-2026-11-13` (re-compressed; uncompressed sha256 unchanged).
See `manifest.json` for each file's sha256.

**Reproducibility**: rebuilding from the released `pivot_candidates` + `pivot_refined` + `pivot_examples` and `tables/`,
`pivot_lite.bin` differs from the released version only in 3 bytes at header offsets 40–42 (the build timestamp); `pivot_full.sqlite`
matches row for row in every table, differing only in `meta.generated_at`. However, **re-running the full alignment from the raw dictionaries is not guaranteed to be byte-identical** —
the sort key used for entry numbering contains ties, and tie ordering can flip across machines or degrees of parallelism, shifting all subsequent entries; also, Tatoeba's
weekly exports cannot be pinned. So please start from the candidates / refined files published here rather than re-running the alignment.

## What is not included

- **Code**: the product and build tools are not in this repository, nor anywhere in its history.
- **Honorific (keigo) data**: `keigo.bin` is a separate proprietary dataset, not covered by CC BY-SA, and licensed separately.
- **Items not shipped**: `pivot_ids.tsv` (used only for honorific alignment, outside the v1 scope), the 100k / 200k tiers (comparison-experiment tiers), archived LLM trial runs, and WikiMatrix pairs (not incorporated into the artifacts).
- **Evaluation sets and annotations**: also proprietary assets, not distributed with this repository.
- **Raw source data**: get CC-CEDICT / JMdict from their upstream projects; this repository provides derived results only.

## Feedback

Data issues (wrong pairings, missing words, incorrect readings) are welcome as GitHub issues — just include the `entry_id` or the word pair.
