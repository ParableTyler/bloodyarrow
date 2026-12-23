![BloodyArrow — Porting Apache Arrow Rust to Blood. Written in Blood.](assets/bloodyarrow.png)

# BloodyArrow

**A native [Blood](https://blood-lang.org/) port of the [Apache Arrow Rust](https://github.com/apache/arrow-rs) components used by DataFusion.**

BloodyArrow is a standalone library for columnar data. [DataTransfusion](https://github.com/ParableTyler/datatransfusion) uses it to decode Parquet pages, select rows and split batches for workers. You can use the same kernels without a SQL engine. All implementation and benchmark code here is Blood.

**The port is in progress.** The [function map](docs/ports.tsv) traces each mapped Rust declaration to its Blood implementation. The [source inventory](docs/README.md) covers 16 Rust crates and explains the scope of the work.

## What works today

| Operation | Blood API | Current scope |
| --- | --- | --- |
| [Gather rows](src/take.blood) | `take`, `take_record_batch` | Primitive and Null arrays. Nullable integer indices can repeat and reorder rows. |
| [Filter](src/filter.blood) | `FilterPredicate.from_mask`, `filter_record_batch`, `filter_column` | Reuse a Boolean mask across primitive columns. Null predicates drop rows. Scans can supply positions directly. |
| [Select Parquet rows](src/selection.blood) | `RowSelection` | Intersect, union, compose and split runs. Apply offsets and limits to selected rows. |
| [Split batches](src/flight.blood) | `split_batch_for_grpc_response` | Iterate contiguous row ranges under a soft byte target. The caller handles encoding and transport. |
| [Read Parquet](src/column.blood) | `read_column`, [`read_batch`](src/batch.blood) | Flat nullable or required signed INT32 and INT64 columns. |

Blood's existing [Arrow package](https://github.com/anomalyco/blood/tree/v0.0.19/pkg/arrow) provides arrays, buffers, schemas, record batches and IPC. BloodyArrow uses those types directly. The remaining work includes variable-width and nested compute kernels, sorting, broader Parquet support and interoperable Flight transport.

## Read a Parquet row group

* `read_column(file, metadata, row_group, column)` returns a `Column` with
  signed 64-bit values and an optional validity vector. An empty validity
  vector means all rows are present. A null occupies one zero-valued slot.
* `read_batch(file, metadata, row_group, projection)` builds an
  `arrow.RecordBatch` preserving column order, INT32/INT64 widths and nulls.
  An empty projection retains the row count.

Pass the bytes and `parquet.read_metadata_slice(file)?` from the same immutable
file. Indices are zero based. Metadata, Snappy and Arrow arrays come from
Blood 0.0.19. The reader supports flat signed integer columns, required and
optional fields, V1/V2 data pages, PLAIN and dictionary encodings, RLE definition
levels, and uncompressed or Snappy pages. Use trusted files. Nested types,
general logical types, encryption and CRC verification are outside this subset.

## Build and verify

With [Blood 0.0.19](https://github.com/anomalyco/blood/releases/tag/v0.0.19)
and Clang 16 or newer, run these commands at the repository root.

```sh
blood pkg fetch
blood check && blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test --release
BLOOD_NO_VERDICT_CACHE=1 blood test --release --seeds 128
mkdir -p target
blood build readerbench.main --release -o target/readerbench
curl -fL https://datasets.clickhouse.com/hits_compatible/athena_partitioned/hits_0.parquet -o target/hits.parquet
target/readerbench target/hits.parquet UserID 9
target/readerbench target/hits.parquet RegionID 9
```

The single-threaded benchmark compares decoding each row group and summing
the materialized vector with Blood's specialized `parquet.sum_column_slice`.
It checks the exact 128-bit sum and null and non-null counts on every run.
It excludes file mapping and footer parsing, warms each path once, alternates
their order, and reports the median and raw nanoseconds.

One run on an Apple M4 Pro with macOS 27.0 and 1,000,000 ClickBench rows gave
the following medians. The specialized sum can avoid building an output vector.

| Column | Decode and sum | Direct sum |
| --- | ---: | ---: |
| [UserID](benchmark/userid.tsv) | 1.82 ms | 0.91 ms |
| [RegionID](benchmark/regionid.tsv) | 1.69 ms | 0.64 ms |

## Provenance

[The decoder](src/column.blood) adapts parts of Apache Arrow Rust
[parquet 59.3.2](https://docs.rs/crate/parquet/59.3.2/source/src/), including
`file/serialized_reader.rs`, `column/reader.rs`, `column/reader/decoder.rs`
and `arrow/record_reader/{mod,buffer}.rs`. It uses a bounded slice cursor,
a compact Thrift page-header reader and backwards null padding.
See [LICENSE](LICENSE) and [NOTICE](NOTICE). All implementation and benchmark
source here is Blood. No Rust library is linked.
