# Notice and Attribution

This package (`tantivy` for Blood `v0.0.26`) is an **independent clean-room port and re-implementation in pure Blood** inspired by the architecture, data models, scoring formulas, and test cases of **`quickwit-oss/tantivy`**.

## Upstream Reference Studied

- **Repository:** `https://github.com/quickwit-oss/tantivy`
- **Commit studied:** `472077abd060cb38b266de61a5aa7cafc793617e` (`2026-12-23`, Cargo version `0.28.0-dev`)
- **Upstream license:** MIT License
- **Original copyright holders (per upstream `AUTHORS`):**
  - Paul Masurel (`paul.masurel@gmail.com`)
  - Laurentiu Nicola
  - Dru Sellers
  - Ashley Mannix
  - Michael J. Curry
  - Jason Wolfe
  - Google LLC (per upstream `AUTHORS` notice; not affiliated with Google)

## Notable Shared Specifications & Derived Constants

- **Quantized 256-entry `FIELD_NORMS_TABLE`:** matches Tantivy (`src/fieldnorm/code.rs`) and Apache Lucene's 1-byte logarithmic fieldnorm scale.
- **BM25 scoring formula:** `k1 = 1.2`, `b = 0.75`, `idf = ln(1 + (N - n + 0.5) / (n + 0.5))`, `(k1 + 1) * idf * tf / (tf + norm)`, and constant-1 fieldnorm fallback when fieldnorms are disabled (`src/query/bm25.rs`).
- **Phrase position intersection with slop & carrying slop:** modeled after `src/query/phrase_query/phrase_scorer.rs`.
- **Hierarchical `Facet` encoding (`0u8` separator) and `FacetCollector` per-document deduplication:** modeled after `src/schema/facet.rs` and `src/collector/facet_collector.rs`.
- **English stop-word list:** standard Lucene/Tantivy 33-word list (`src/tokenizer/stop_word_filter/mod.rs`).

All source code in this repository is written natively in Blood (`v0.0.26`) with `caps: []` and zero `unsafe`, released under the MIT License (see `LICENSE`).
