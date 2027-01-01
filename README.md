# `tantivy` for Blood (`v0.0.26`)

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/tantivy/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/tantivy/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/tantivy@v0.2.0`
> **Docs & Benchmarks:** [blood-libs.github.io/tantivy/](https://blood-libs.github.io/tantivy/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Core, Math & Systems

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.263 ms | 3.547 ms | **Blood 2.81× faster** |
| WASM32 `Oz` gz | 130.2 KiB | N/A (bindgen) | Blood only |
| Native ELF / RSS | 801.3 KiB / 4248 KiB | 4445.4 KiB / 16112 KiB | -82% ELF |
| LLVM Tests | 30/30 passed (1.93s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Embedded full-text search engine core written in **100% pure Blood** (`caps: []`, `0 unsafe`, zero FFI, `wasm32-unknown-unknown` compatible), inspired by [`quickwit-oss/tantivy`](https://github.com/quickwit-oss/tantivy) (MIT).

## Highlights

- **Pure & storage-agnostic (`caps: []`, `0 unsafe`):** storage is abstracted behind `service Directory` with an in-memory `layer RamDirectory` and snapshot loader `layer RamDirectoryFrom(snapshot)` — zero filesystem syscalls in the core.
- **Deterministic binary segments:** immutable per-segment files (`meta.bin`, `seg_<id>.idx`, `seg_<id>.fnm`, `seg_<id>.store`, `seg_<id>.fast`, `seg_<id>.del.<gen>`) with magic/version headers, ULEB128 varints, ZigZag signed integers, delta-encoded posting lists (`doc_id`, `term_freq`, `positions`), and bitset delete tombstones.
- **Tantivy-faithful BM25:** exact `k1 = 1.2`, `b = 0.75`, Lucene/Tantivy 256-entry quantized `FIELD_NORMS_TABLE`, multi-segment global IDF/avgdl statistics, and structured `Explanation` trees.
- **PT-BR & Unicode ready:** Unicode-aware `SimpleTokenizer`, `LowerCaser`, comprehensive `AsciiFoldingFilter` covering all Brazilian Portuguese diacritics (`á à â ã ç é ê í ó ô õ ú`, ligatures, fullwidth ASCII), Portuguese & English `StopWordFilter`, `RemoveLongFilter`, and `NgramTokenizer`.
- **Rich Query Engine & Parser:** `TermQuery`, `PhraseQuery` (exact + 2-term `slop` + 3+-term carrying `slop`), arbitrarily nested `BooleanQuery`, fast-field `RangeQuery` (`I64`/`U64`/`F64` with min/max segment pruning + text range), `PrefixQuery`, `FuzzyTermQuery` (Levenshtein + Damerau-Levenshtein transpositions, distance 0–2, prefix mode), `AllQuery`, `BoostQuery`, `FacetQuery`, and a full recursive-descent `QueryParser`.
- **Collectors:** bounded 4-ary heap `TopDocs` (with `and_offset` and deterministic ascending `DocAddress` tie-breaking), `Count`, and hierarchical `FacetCollector` / `FacetCounts` (`get`, `top_k`, per-doc descendant deduplication).

## Installation

Add this repository as a Git dependency in your `package.blood` (Blood `v0.0.26`):

```blood
Package {
    name: "my_app"
    caps: []
    deps: [
        Dep { name: "tantivy", source: .Git { url: "https://github.com/Blood-Libs/tantivy.git", tag: "v0.2.0" }, caps: [] }
    ]
}
```

## Quick Example

```blood
namespace my_app

pub fn demo() -> Vec<tantivy.ScoredDoc> fails { tantivy.Error } {
    provide { tantivy.RamDirectory } {
        let sb = tantivy.Schema.builder()
        let title = sb.add_text_field("title", tantivy.TextOptions.text_stored().set_tokenizer("pt_ascii"))
        let year = sb.add_i64_field("year", tantivy.NumericOptions.indexed_fast_stored())
        let cat = sb.add_facet_field("cat", tantivy.FacetOptions.default())
        let index = tantivy.Index.create(sb.build())?

        let writer = index.writer()
        let d1 = tantivy.Document.new()
        d1.add_text(title, "Programação em São Paulo")
        d1.add_i64(year, 2025i64)
        d1.add_facet_text(cat, "/tech/linguagens/blood")?
        let _ = writer.add_document(move d1)?
        let _ = writer.commit()?

        let searcher = index.searcher()?
        let qp = tantivy.QueryParser.for_index(index, [title])
        let q = qp.parse_query("programacao AND year:[2024 TO 2026] AND cat:/tech")?
        searcher.search_top_docs(q, tantivy.TopDocs.with_limit(10u64))?
    }
}
```

### Snapshot & Reload in Bytes

```blood
// Export entire index directory deterministically to bytes:
let snapshot: Vec<u8> = tantivy.export_directory_snapshot()?

// Reload in a brand-new isolated Directory scope:
provide { tantivy.RamDirectoryFrom(snapshot) } {
    let reloaded = tantivy.Index.open()?
    let searcher = reloaded.searcher()?
    let total = searcher.search_count(tantivy.Query.all())?
    let _ = total
}
```

## Module Layout

| File | Responsibility |
|---|---|
| `error.blood` | `Error`, `ErrorKind` structured diagnostics |
| `codec.blood` | ULEB128 varints, ZigZag `i64`, delta `u32` lists, `BitSet`, binary headers, deterministic SipKey |
| `directory.blood` | `service Directory`, `layer RamDirectory`, `layer RamDirectoryFrom`, binary snapshot export/import |
| `schema.blood` | `Schema`, `SchemaBuilder`, `Field`, `FieldType`, `TextOptions`, `NumericOptions`, `FacetOptions`, `Facet`, `Term`, `Document`, order-preserving numeric keys |
| `tokenizer.blood` | `SimpleTokenizer`, `RawTokenizer`, `WhitespaceTokenizer`, `NgramTokenizer`, `LowerCaser`, `AsciiFoldingFilter` (PT-BR + Latin), `StopWordFilter`, `RemoveLongFilter`, `TextAnalyzer`, `TokenizerManager` |
| `fieldnorm.blood` | Exact 256-entry Lucene/Tantivy `FIELD_NORMS_TABLE`, `fieldnorm_to_id`, `id_to_fieldnorm`, `FieldNormReader` |
| `bm25.blood` | `Bm25Weight`, `bm25_idf`, 256-entry TF cache (`k1 = 1.2`, `b = 0.75`), `Explanation` |
| `segment.blood` | `SegmentMeta`, `IndexMeta`, sorted term dictionary (binary/prefix/range search), delta postings blob, `.fnm`, `.store`, columnar `.fast`, `.del` bitsets, `SegmentReader` |
| `index.blood` | `Index`, `IndexWriter`, `add_document`, `delete_term` (opstamp-ordered), `rollback`, `commit`, `merge_segments` (compacting tombstones & preserving non-stored fields) |
| `query.blood` | `Query` AST, `Occur`, typed bounds, Unicode Levenshtein & Damerau-Levenshtein distance, Tantivy exact/slop/carrying-slop phrase intersection |
| `query_parser.blood` | Lexer + recursive-descent `QueryParser` (`+`, `-`, `AND`/`OR`/`NOT`, `(...)`, `"phrase"~slop`, `field:term`, `[a TO b]`/`{a TO b}`, `prefix*`, `term~1`, `term^2.5`) |
| `collector.blood` | `DocAddress`, `ScoredDoc`, `TopDocs` (bounded 4-ary heap), `Count`, `FacetCollector`, `FacetCounts` |
| `searcher.blood` | `Searcher`, per-segment evaluation, global BM25 statistics, `search_top_docs`, `search_count`, `search_facets`, `explain` |

## Parity Matrix vs `quickwit-oss/tantivy`

| Area / Feature | `tantivy` (Rust) | `tantivy` (Blood) | Notes |
|---|---|---|---|
| **Schema & Field Types** | `Text`, `String`, `I64`, `U64`, `F64`, `Bool`, `Facet`, `Date`, `Bytes`, `IpAddr`, `Json` | `Text`, `String`, `I64`, `U64`, `F64`, `Bool`, `Facet` | `STORED`, `INDEXED`, `POSITIONS`, `FAST` supported; `Date`/`Bytes`/`IpAddr`/`Json` deferred |
| **Tokenizers & Filters** | `Simple`, `Raw`, `Whitespace`, `Ngram`, `LowerCaser`, `AsciiFolding`, `StopWord`, `RemoveLong`, `Stemmer`, `Regex` | `Simple`, `Raw`, `Whitespace`, `Ngram`, `LowerCaser`, `AsciiFolding` (PT-BR+), `StopWord` (EN/PT/custom), `RemoveLong` | Preserves byte offsets & token positions; Snowball stemmer & regex tokenizer deferred |
| **Directory Abstraction** | `trait Directory` (`RamDirectory`, `MmapDirectory`) | `service Directory` (`layer RamDirectory`, `layer RamDirectoryFrom`) | Pure `caps: []` core; host filesystem/mmap layer can be supplied externally |
| **Inverted Index & Postings** | FST term dict + SIMD bitpacking blocks | Lexicographically sorted term dict (binary/prefix/range search) + ULEB128 delta-encoded postings (`doc_id`, `tf`, delta `positions`) | Deterministic binary format; no SIMD bitpacking / skip blocks yet |
| **FieldNorms & BM25** | Exact 256-entry table, `k1=1.2`, `b=0.75`, `Explanation` | Exact 256-entry table, `k1=1.2`, `b=0.75`, `Explanation` | Bit-accurate agreement with Tantivy reference test scores |
| **Segments, Commit, Delete, Merge** | Immutable segments, opstamp-ordered `delete_term`, tombstones, background merge threads | Immutable segments, opstamp-ordered `delete_term`, bitset tombstones, synchronous `commit()` and `merge_segments()` | Preserves non-stored indexed & fast fields across merges; single-threaded synchronous merges |
| **Queries** | `Term`, `Phrase` (+slop), `Boolean`, `Range`, `Prefix`, `FuzzyTerm` (dist 0–2), `All`, `Boost`, `Facet`, `Regex`, `MoreLikeThis`, `PhrasePrefix` | `Term`, `Phrase` (+slop & carrying slop), `Boolean` (nested + `min_should`), `Range` (`I64`/`U64`/`F64`/`Text`), `Prefix`, `FuzzyTerm` (dist 0–2, Damerau, prefix), `All`, `Boost`, `Facet` | `RegexQuery`, `MoreLikeThis`, `PhrasePrefixQuery` deferred |
| **QueryParser** | `+`, `-`, `AND`/`OR`/`NOT`, parens, phrases+slop, `field:`, ranges `[]`/`{}`, `prefix*`, `term~d`, `^boost`, `IN [...]`, lenient mode | `+`, `-`, `AND`/`OR`/`NOT`, parens, `field:(...)`, phrases+slop, `field:`, ranges `[]`/`{}`/`*`, `prefix*`, `term~d`, `^boost`, per-field boost & fuzzy | `IN [...]` set syntax and lenient error-recovering mode deferred |
| **Collectors** | `TopDocs`, `Count`, `FacetCollector`, aggregations, custom `Collector` trait | `TopDocs` (bounded heap + offset + deterministic tie-break), `Count`, `FacetCollector` / `FacetCounts` (`get`, `top_k`) | Metric/histogram aggregations deferred |
| **Snapshot / Reload** | On-disk directory reopen | `export_directory_snapshot()` + `RamDirectoryFrom` / `import_directory_snapshot()` | Byte-for-byte deterministic serialization with corruption checks |

## Known Limitations

- **No SIMD bitpacking or block-WAND pruning:** posting lists use ULEB128 delta coding and full segment evaluation rather than 128-doc SIMD bitpacked blocks with Block-Max WAND early termination.
- **Synchronous single-threaded writer/merger:** `IndexWriter` has no background indexing or merge thread pool (by design for `caps: []` and WASM compatibility).
- **Term dictionary representation:** sorted `Vec<TermDictEntry>` with `O(log V)` binary search and contiguous prefix scanning rather than an FST (`tantivy-fst`), and fuzzy search scans the field's term dictionary with codepoint length-bound pruning rather than a compiled Levenshtein DFA.
- **VM execution note for stateful layers:** `RamDirectory` uses `std.sync.Mutex<RamDirState>` (same pattern as `std.sys.MemFs`). Under `blood test --engine vm`, Blood executes `std.sync.Mutex` inside taped tests (`(seed: u64, mut t: std.Tape)`), so integration tests run deterministically across 8 seeds on the BIR VM with zero native toolchain dependency.
- **Deferred Tantivy subsystems:** `Date`/`IpAddr`/`Json`/`Bytes` field types, Snowball stemmer, `RegexQuery`, `SnippetGenerator`, `AggregationCollector`, and LZ4/Zstd block compression for the doc store.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.2.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `quickwit-oss/tantivy` 0.28.0-dev using identical fixtures, identical FNV-1a 64-bit output checksums (`14535089998324763215`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** Create an in-memory `RamDirectory` index, index 400 documents (title, body, facet, u64 price), commit, and run 30 BM25 queries (single terms, boolean `AND`/`OR`/`-`, exact phrases, ranges, facets).

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.263 ms/call | 3.547 ms/call | **Blood 2.81× faster** |
| **`v0.1.0` → `v0.2.0` speedup** | `2.375 ms` → **`1.263 ms`** | — | **1.88× faster** (1.97× in WASM) |
| **Native Peak RSS** (`/usr/bin/time -v`) | 4248 KiB | 16112 KiB | -74% |
| **Native ELF binary** (stripped release) | 801.3 KiB | 4445.4 KiB | -82% |
| **Release build time** (cold) | 4.7s | 77.9s | 16.6× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 2.122 ms/call | N/A (not freestanding) | Only Blood runs freestanding |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 539.6 KiB / **179.0 KiB** | N/A | Freestanding Blood only |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 314.6 KiB / **130.2 KiB** | N/A | Freestanding Blood only |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=30 executed=30 passed=30 failed=0 skipped=0 refused=0` (1.93s) | — | 0 failed, 0 refused |

> **Honest note:** In `v0.2.0`, `term_to_slot` postings, a fused ASCII tokenizer, and streaming BM25 achieved a **1.88× speedup** (`2.375 ms` → `1.263 ms`, **2.81× faster than Rust**). Caveat: this is an ephemeral 400-doc in-RAM workload where Rust `tantivy` pays a 15 MB writer arena designed for multi-GB persistent `mmap` indexes (where Rust Tantivy excels). Blood also runs 100% freestanding in WASM32 (`130.2 KiB` Oz gz), whereas Rust `tantivy` does not compile freestanding (`uuid`/`getrandom`/threads).
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
Inspired by [`quickwit-oss/tantivy`](https://github.com/quickwit-oss/tantivy) by Paul Masurel and the Tantivy authors.
