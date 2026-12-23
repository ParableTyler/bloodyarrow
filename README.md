![BloodyArrow — From Parquet pages to Arrow record batches. Written in Blood.](assets/bloodyarrow.png)

# BloodyArrow

A native Blood package for reading projected Parquet integer columns into the
[Blood Arrow package](https://github.com/anomalyco/blood/tree/v0.0.19/pkg/arrow).
[DataTransfusion](https://github.com/ParableTyler/datatransfusion) can also use the decoded vectors directly for grouping and filtering.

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
blood check && blood test --release && blood lint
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
