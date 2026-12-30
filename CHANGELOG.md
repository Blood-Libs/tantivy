# Changelog

All notable changes to `tantivy` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-30

### Performance
- **In-place postings accumulation & cached field tokenizers (`index.blood`)**: replaced
  `SecureMap<str, Vec<Posting>>` remove/re-insert churn with a slot-indexed `Vec<Vec<Posting>>`
  arena + `SecureMap<str, u64>` lookup (1 hash lookup per occurrence, zero map removals or
  repeated key clones) across both `build_and_write_segment` and `merge_segments`. Pre-resolved
  per-field `TextAnalyzer` instances once per segment, reused per-document scratch vectors, and
  pre-sized doc-store, fast-field, and postings output buffers.
- **Fast ASCII tokenization & fused default pipeline (`tokenizer.blood`)**: added byte-level
  ASCII fast paths to `Simple` and `Whitespace` tokenizers, a zero-allocation fast path for
  already-lowercase ASCII tokens in `LowerCaser`, zero-realloc `RemoveLong` when all tokens fit,
  and a fused single-pass fast path for `"default"` (`Simple` + `RemoveLong` + `LowerCaser`)
  preserving exact byte offsets and position gaps.
- **Streaming posting decode & zero-allocation BM25 weights (`segment.blood`, `bm25.blood`,
  `searcher.blood`, `codec.blood`)**: eliminated `Vec<Posting>` and per-posting position `Vec<u32>`
  allocations during `TermQuery` BM25 scoring (`score_postings_bm25`) and `Prefix`/`Range`/
  `Fuzzy`/`Facet` bitset collection (`collect_doc_ids_into_bitset`), added 1-byte varint fast
  paths and `skip_var_u64`, removed the 256-entry heap `Vec<f64>` allocation from `Bm25Weight`,
  hoisted fieldnorm column lookups out of doc loops, avoided cloning the first `Must` list and
  unused exclusion bitsets in `BooleanQuery`, and added O(1)/O(log V) fast paths in
  `Searcher.search_count` for `All`, `Empty`, and deletion-free `Term` queries.
- **Zero-allocation ASCII fuzzy edit distance (`query.blood`)**: added byte-length pruning and
  stack-allocated DP buffers in `fuzzy_term_matches` for ASCII terms under 64 bytes.

### Added
- GitHub Actions CI workflow (`.github/workflows/ci.yml`) running `blood check`, VM + native
  test suites, `blood lint`, and purity audit (`caps: []`, `0 unsafe`).
- Regression tests covering fused default tokenization (dropped long-token position gaps +
  Unicode), streaming BM25 scoring, deletion-aware `search_count` fast paths, and ASCII fuzzy
  transposition matching.

## [0.1.0] - 2026-12-30

### Added
- Initial pure-Blood embedded full-text search engine (`caps: []`, `0 unsafe`, wasm32-compatible):
  inverted index, BM25, phrases with slop, boolean/range/prefix/fuzzy/facet queries,
  `QueryParser`, segments, transactional commit/delete/merge, and deterministic binary
  `Directory` snapshots.
