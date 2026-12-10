---
title: "Comet vs Photon is a platform choice, not an engine swap"
description: "Apache DataFusion Comet 1.2 against Databricks execution: where each can run, what happens to your UDFs and Iceberg tables, and why the 4x number isn't a finding yet. Part 1 of 2; status as of 2026-12-07."
pubDate: 2026-12-10
tags: [databricks, rust, unity-catalog]
draft: false
blygId: 6038b7rrghg06pe5cbsgtp8hqv
---

I started this as "Comet vs Photon, which is faster?" and gave up on the
question about an hour in. You can't put the two on the same cluster and
race them. Comet is a plugin for open-source Apache Spark. Photon is
compiled into Databricks Runtime. So the real choice is a bundle: Spark
you run yourself plus Comet, or Databricks with Photon. The interesting
part is what each bundle does to the code you already have, especially
UDFs and Iceberg tables.

This is part 1, with nothing run yet. Part 2
will have my own measurements from a public repo,
[comet-explore](https://github.com/cchalc/comet-explore). I work at
Databricks, so weigh my takes accordingly. Every product claim here
comes from a public page listed at the end.

## Where Comet can run

[Comet
1.2.0](https://datafusion.apache.org/blog/output/2026/11/02/datafusion-comet-1.2.0/)
shipped on 2026-11-02. It converts Spark's physical plan into DataFusion
operators and runs them in Rust on Arrow batches. Anything it can't
convert falls back to regular Spark. It supports exact Apache Spark
releases, 3.4.3 (deprecated) through 4.2.0, wants JDK 17 or later, and publishes
native libraries for Linux only. On my Mac it's a container or a source
build.

Wiring it in is a handful of Spark configs. Trimmed from the
[installation
page](https://datafusion.apache.org/comet/user-guide/1.2/installation.html):

```bash
$SPARK_HOME/bin/spark-shell \
  --jars $COMET_JAR \
  --conf spark.plugins=org.apache.spark.CometPlugin \
  --conf spark.shuffle.manager=\
org.apache.spark.sql.comet.execution.shuffle.CometShuffleManager \
  --conf spark.comet.explain.fallback.enabled=true \
  --conf spark.memory.offHeap.enabled=true \
  --conf spark.memory.offHeap.size=4g
# ... plus driver/executor extraClassPath
```

The fallback flag is the one I'd keep on. It logs why an operator stayed
on Spark, in lines like `[COMET: Native support for operator
WriteFilesExec is disabled. ...]`. The verbose extended explain adds
`[COMET-INFO: ...]` where a native path exists behind an opt-in
([compatibility
guide](https://datafusion.apache.org/comet/user-guide/1.2/compatibility/index.html)).
That's the quickest way to find out how much of a job Comet actually
runs.

Now line that up with Databricks. [DBR 18
LTS](https://docs.databricks.com/aws/en/release-notes/runtime/) is built
on Spark 4.1.0 and DBR 19 on Spark 4.3.0. Neither is on Comet's list,
which has 4.1.3 rather than 4.1.0 and stops at 4.2.0. Serverless
doesn't allow compute-scoped libraries, Spark extensions or init
scripts, so I don't see a way to load Comet there. Classic compute is the gray
zone. The one public attempt I found, a 2024 [GitHub
issue](https://github.com/apache/datafusion-comet/issues/190) on DBR
13.3, hit a `NoSuchMethodError` on a scan node's `copy` method. A
maintainer merged a change to that call, the error moved to a different call, and the issue was closed as
not planned. Comet doesn't promise to work on vendor Spark builds like
DBR, and I haven't seen anyone report a working setup on a current runtime.

## What happens to your UDFs

UDFs are where the two bundles differ most.

[Photon doesn't support
UDFs](https://docs.databricks.com/aws/en/compute/photon), and
unsupported operations fall back to Spark. On Databricks, built-in
functions come first, and UDFs are for logic you can't express with
them.

Comet has more paths, and most of them have a warning label:

| UDF kind | Comet 1.2 | Databricks |
|---|---|---|
| Scala/Java scalar | runs inside Comet's pipeline | supported (runs on Spark) |
| Hive UDF | falls back to Spark | supported (runs on Spark) |
| Python row UDF | falls back to Spark | supported (runs on Spark) |
| `mapInArrow` / `mapInPandas` | experimental, off by default, Spark 4.0+ | supported (runs on Spark) |
| scalar Arrow UDF | experimental, source build, Spark 4.1+ | supported (runs on Spark) |
| Rust native UDF | experimental, unsupported API | none I found |
| governed Python UDF in Unity Catalog | none I found | isolated, governed |

The Scala row is the pleasant surprise. Comet [runs Scala and Java
UDFs](https://datafusion.apache.org/comet/user-guide/1.2/scala_java_udfs.html)
inside its own pipeline, compiled once per query with Spark's code
generator, so a JVM UDF doesn't drag the surrounding operators back to
Spark. Python, pandas and Hive UDFs still do.

The Python story is a flag with strings attached. Adapted from the
[PyArrow UDF
page](https://datafusion.apache.org/comet/user-guide/1.2/pyarrow-udfs.html),
with one fix: the page's `transform` takes a single batch, but
`mapInArrow` hands your function an iterator of them, so this version
loops and yields.

```python
spark = (SparkSession.builder
    .config("spark.plugins", "org.apache.spark.CometPlugin")
    .config("spark.comet.exec.pyarrowUDF.enabled", "true")
    # ... plus the enable and memory settings from the page
    .getOrCreate())

def transform(batches):
    for batch in batches:
        t = batch.to_pandas()
        t["new_col"] = t["value"] * 2
        yield pa.RecordBatch.from_pandas(t)

# imports, df and output_schema as on the docs page
result = df.mapInArrow(transform, output_schema)
```

Scalar `@pandas_udf` and `udf(useArrow=True)` aren't accelerated.
The native scalar Arrow path has its own caveats: the embedded
interpreter is shared by tasks, so the GIL applies, and UDF memory
sits outside Comet's pool.

Then there's the part I find most fun, and the one I wouldn't ship. You
can write a scalar UDF in Rust against `comet-udf-sdk`, build it as a
`cdylib`, and register it from the driver. The core of the [Rust UDF
example](https://datafusion.apache.org/comet/user-guide/1.2/rust_udfs.html):

```rust
impl CometCScalarUdf for AddOne {
    fn name(&self) -> &str {
        "add_one"
    }
    // ... return_field validates (Int64) -> Int64
    fn invoke(
        &self,
        args: &[ArrayRef],
        _n_rows: usize,
    ) -> Result<ArrayRef, String> {
        let a = args[0]
            .as_any()
            .downcast_ref::<Int64Array>()
            .ok_or("expected an Int64Array")?;
        Ok(Arc::new(
            a.iter().map(|v| v.map(|x| x + 1))
                .collect::<Int64Array>(),
        ))
    }
}

comet_c_udf_export!(AddOne);
```

The fine print: it's not recommended for production, the SDK sits
outside the supported API, the library has to be at the same path on
every executor, it runs with full executor privileges and no sandbox,
and the ABI is checked per release, so you rebuild on every upgrade.
Fast native code with no guard rails. I like it as a toy and wouldn't
hand it to a platform team yet.

Databricks goes the other way. A Unity Catalog Python UDF is still
Python, but it runs walled off from the file system and internal
services, and nobody calls it without `EXECUTE` on it. Adapted
from the [docs](https://docs.databricks.com/aws/en/udf/unity-catalog):

```sql
CREATE OR REPLACE FUNCTION main.demo.calculate_bmi(
  weight_kg DOUBLE, height_m DOUBLE)
RETURNS DOUBLE
LANGUAGE PYTHON
AS $$
  return weight_kg / (height_m ** 2)
$$;
```

Those two snippets are the whole tradeoff in miniature. One is a
`.so` you copy to every machine. The other is a function with a
permission model.

## Iceberg, from both ends

Comet 1.2 reads Iceberg natively by default and writes it only if you
opt in (`spark.comet.write.iceberg.enabled=true`). It reads table specs
v1 through v3, including deletion vectors, and falls back to the JVM
Iceberg reader for v4, Avro or ORC data files, `input_file_name()` and
a few other cases. Merge-on-read writes stay on Spark's stock write
plan even with the flag on. It's tested against Hadoop, Hive and REST
catalogs.

Databricks exposes Unity Catalog tables to outside engines through an
Iceberg REST endpoint, with credential vending for some clients.
External engines can
write to managed Iceberg tables, but not equality deletes (row-level
changes have to rewrite files or use deletion vectors), and new [Iceberg
v3 tables](https://docs.databricks.com/aws/en/iceberg/iceberg-v3) turn
deletion vectors on by default. The client side is a
standard Spark catalog config (from the [external access
page](https://docs.databricks.com/aws/en/external-access/iceberg/),
values abbreviated):

```properties
spark.sql.catalog.uc=org.apache.iceberg.spark.SparkCatalog
spark.sql.catalog.uc.type=rest
spark.sql.catalog.uc.uri=\
  https://<workspace>/api/2.1/unity-catalog/iceberg-rest
spark.sql.catalog.uc.warehouse=<uc-catalog-name>
# ... oauth2 settings
```

So on paper you could run Comet on your own cluster against tables Unity
Catalog governs. I haven't found anyone who has published that. I
couldn't find Unity Catalog anywhere on Comet's Iceberg page. Vended
credentials are the first snag: the native reader doesn't pick them up
on its own, so you wire them in through Comet's credential provider
bridge. It does read v3 deletion vectors, but I haven't seen it read
ones Databricks wrote. If both hold up, that's the bundle I
find most interesting: governance and writes on one side, a read-heavy
engine on the other.

## About that 4x

The number going around is that Photon is about four times faster than
tuned Comet (7,508 / 1,892, about 4.0). It traces back to one [10 TB
TPC-DS-derived suite](https://quanton.dev/benchmarks/) published by
Onehouse, which makes the Quanton engine: Photon on DBR 19 at 1,892
seconds, tuned Comet 1.2 at 7,508. It isn't an audited result. The table
puts Photon on Spark 4.2 and Comet on 4.1.3. DBR 19 is actually Spark
4.3. The page doesn't give Photon's configuration, and two of Comet's
queries (Q14a and Q14b, which ran out of memory at the suite's
settings) come from a separate run at half concurrency. The same table has
plain open-source Spark 4.1.3 at 10,506 seconds, so tuned Comet comes
out about 1.4x faster than Spark there (my division). Comet's own
[TPC-DS-derived
run](https://datafusion.apache.org/comet/contributor-guide/benchmark-results/tpc-ds.html)
at SF1000 has Comet 1.2.0 at 2.0x over Spark 4.2.0, and at 2.51x over
Spark 4.1.3, the version Onehouse used. (Most of the gap between those
two Spark baselines is the S3 input stream each one defaults to.)
Different scale and hardware, sure, but on the same Spark version
that's 1.4x against 2.5x, and the 4x and the 1.4x come from the same
table.

I'm not quoting either as a verdict. I haven't found a public run with
both engines on the same hardware and data and published configs, and
until I've done one I can't pick a side on speed.

## What I'm testing next

Part 2 runs in that repo. In order: read the explain markers on real
queries, try loading Comet on a classic DBR 18 cluster (labelled
unsupported), audit native coverage on TPC-H- and TPC-DS-derived queries
at small scale, check ANSI and decimal edge cases for correctness, and
point Comet at a Unity Catalog Iceberg v3 table. Timing comes last, on
matched hardware, with every config in the repo.

If you've run Comet against Unity Catalog, or on a Databricks cluster
recently, I'd like to hear how it went.

## Sources

- [Apache DataFusion Comet 1.2.0 release](https://datafusion.apache.org/blog/output/2026/11/02/datafusion-comet-1.2.0/)
- [Comet 1.2 installation](https://datafusion.apache.org/comet/user-guide/1.2/installation.html)
and [Spark version
notes](https://datafusion.apache.org/comet/user-guide/1.2/compatibility/spark-versions.html)
- [Comet 1.2 compatibility guide](https://datafusion.apache.org/comet/user-guide/1.2/compatibility/index.html)
- [Comet 1.2 Scala/Java UDFs](https://datafusion.apache.org/comet/user-guide/1.2/scala_java_udfs.html)
- [Comet 1.2 PyArrow UDFs](https://datafusion.apache.org/comet/user-guide/1.2/pyarrow-udfs.html)
- [Comet 1.2 Rust UDFs](https://datafusion.apache.org/comet/user-guide/1.2/rust_udfs.html)
- [Comet 1.2 Iceberg](https://datafusion.apache.org/comet/user-guide/1.2/iceberg.html)
- [Comet TPC-DS benchmark results](https://datafusion.apache.org/comet/contributor-guide/benchmark-results/tpc-ds.html)
- [Comet issue #190: NoSuchMethodError on Databricks](https://github.com/apache/datafusion-comet/issues/190)
- [Comet PR #207: makeCopy fix for FileSourceScanExec](https://github.com/apache/datafusion-comet/pull/207)
- [Photon (Databricks docs)](https://docs.databricks.com/aws/en/compute/photon)
- [Databricks Runtime versions](https://docs.databricks.com/aws/en/release-notes/runtime/)
- [Serverless compute limitations](https://docs.databricks.com/aws/en/compute/serverless/limitations)
- [User-defined functions in Databricks](https://docs.databricks.com/aws/en/udf/)
- [Unity Catalog Python UDFs](https://docs.databricks.com/aws/en/udf/unity-catalog)
- [Access Databricks tables from Iceberg clients](https://docs.databricks.com/aws/en/external-access/iceberg/)
- [Iceberg v3 managed tables](https://docs.databricks.com/aws/en/iceberg/iceberg-v3)
- [Quanton benchmarks (Onehouse)](https://quanton.dev/benchmarks/)
