# Apache Arrow Rust port map

[Mapped functions](ports.tsv) pair Rust declarations with Blood implementations. **Adapted** means the algorithm has been translated with a different representation or interface. **Partial** means the Blood version covers a narrower set of inputs or behaviors. Several upstream operations may share a fused implementation. An unlisted declaration has no mapping yet. Blood's existing library functions receive no port credit here.

The inventory records explicit function and trait method declarations under `src/` in 16 [crate archives](sources.tsv). Each archive is identified by its SHA-256 from the local Cargo cache. To inspect a declaration, open `https://docs.rs/crate/NAME/VERSION/source/PATH` using the crate, version and relative path in its row. Lines are one-based.

The index uses Rust syntax trees before macro expansion or feature selection. `body` includes helpers and default methods. `trait` marks signatures without bodies. `test` and `generated` are heuristic labels based on attributes, enclosing modules and paths. Some test helpers may be labeled as bodies. This is a search inventory, not a denominator for DataFusion coverage. It includes code outside the target, such as standalone file formats.

## Source inventory

| Crate | Declarations |
| --- | ---: |
| [arrow-arith-60.2.0](index/arrow-arith-60.2.0.tsv) | 461 |
| [arrow-array-60.2.0](index/arrow-array-60.2.0.tsv) | 2611 |
| [arrow-buffer-60.2.0](index/arrow-buffer-60.2.0.tsv) | 1085 |
| [arrow-cast-60.2.0](index/arrow-cast-60.2.0.tsv) | 484 |
| [arrow-cmp-60.2.0](index/arrow-cmp-60.2.0.tsv) | 82 |
| [arrow-csv-60.2.0](index/arrow-csv-60.2.0.tsv) | 219 |
| [arrow-data-60.2.0](index/arrow-data-60.2.0.tsv) | 318 |
| [arrow-flight-60.1.0](index/arrow-flight-60.1.0.tsv) | 520 |
| [arrow-ipc-60.2.0](index/arrow-ipc-60.2.0.tsv) | 1216 |
| [arrow-json-60.2.0](index/arrow-json-60.2.0.tsv) | 451 |
| [arrow-ord-60.2.0](index/arrow-ord-60.2.0.tsv) | 381 |
| [arrow-row-60.2.0](index/arrow-row-60.2.0.tsv) | 295 |
| [arrow-schema-60.2.0](index/arrow-schema-60.2.0.tsv) | 632 |
| [arrow-select-60.2.0](index/arrow-select-60.2.0.tsv) | 939 |
| [arrow-string-60.2.0](index/arrow-string-60.2.0.tsv) | 231 |
| [parquet-59.3.2](index/parquet-59.3.2.tsv) | 4442 |

## What to port next

1. Trace the arrays and validity bitmaps used by DataFusion's expressions, group keys and joins. Compare sliced and nullable values against Arrow Rust before replacing existing Blood primitives.
2. Extend selection to strings, dictionaries and nested arrays. Add sorting, comparison and aggregation kernels as the corresponding physical operators need them.
3. Exercise dictionary IPC, compressed streams and interoperable Flight messages against independent readers. A response size estimator alone cannot provide a Flight transport.

When adding a mapping, identify the exact declaration and Blood symbol in `ports.tsv`, document restrictions and include tests that vary inputs independently of benchmark data.
