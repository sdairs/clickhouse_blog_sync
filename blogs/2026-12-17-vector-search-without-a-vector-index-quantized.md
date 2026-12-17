---
title: "Vector search without a vector index: quantized codecs in ClickHouse"
date: "2026-12-17T10:40:34.101Z"
author: "Shankar Iyer and Zheguang Zhao"
category: "Engineering"
excerpt: "ClickHouse’s experimental quantized codecs let a similarity search scan compact codes and read full embeddings only for a shortlist of candidates. ClickHouse writes the codes as data arrives, with no vector index to build or maintain."
---

# Vector search without a vector index: quantized codecs in ClickHouse

## TL;DR

ClickHouse’s experimental quantized codecs let a similarity search scan compact codes and read full embeddings only for a shortlist of candidates. ClickHouse writes the codes as data arrives, with no vector index to build or maintain.

## Introduction

ClickHouse provides real-time analytics across a wide range of data types, from numeric and text to geospatial and JSON. But what about vector embeddings? Imagine a new Hacker News post just landed. How do you find the ten posts most like it? Each post has an embedding, a vector of numbers that represents its content. Posts about similar topics tend to have embeddings that point in similar directions. We measure that with cosine distance: the closer the directions, the smaller the distance.

ClickHouse can find those neighbors quickly with [**HNSW**](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/annindexes#using-a-vector-similarity-index), a graph index for vector search. But building that graph is expensive. For each new vector, ClickHouse traverses the graph to find nearby vectors and connect them. Vectors that are close in the graph can be far apart in memory, so following those connections can cause frequent CPU cache misses. ClickHouse does this work for every new data part and repeats it when parts merge. On a table that receives a steady stream of inserts, that work adds up.

When fast, continuous ingestion is the priority, [**quantized codecs**](https://clickhouse.com/docs/reference/engines/table-engines/mergetree-family/annindexes#vector-search-with-quantized-codecs) are worth testing. Quantized codecs write a compact code alongside each embedding on insert. Queries can scan those codes directly using the same parallel, columnar execution that ClickHouse uses for analytics. Also, during insert or merge, ClickHouse does not need to spend CPU cycles building a graph index. 

In this blog, we’ll use quantized codecs to find closest matches among Hacker News posts. We’ll follow the search from compact codes to full embeddings, then compare its speed and accuracy with exact scan and HNSW. We’ll also measure what happens as new posts arrive, when ClickHouse writes fresh data and later merges it.

## Why scan compact codes?

An exact scan computes the distance from the query vector to the full embedding of every eligible post. Could we use a smaller representation to find the most promising posts, then read their full embeddings?

That’s the idea behind [quantization](https://huggingface.co/blog/embedding-quantization). Think of rounding 0.81 and 0.84 to one decimal place. Both become 0.8. With fewer possible values, we can use fewer bits to represent them. For vector search, we can afford to lose some precision on the first pass if the smaller representation still gives us a good estimate of which posts are close.

ClickHouse offers two ways to make that trade-off. [QBit](https://clickhouse.com/blog/qbit-vector-search) lets each query choose how many bits of the original coordinates to read. It needs no separate search code. With `Quantized`, you choose the encoding when you define the column. On insert, ClickHouse keeps the full embedding in the `vec` column data file on disk and writes the compact code to a separate `vec.quantized` column data file. ClickHouse can scan that smaller file in parallel without reading the full embeddings.

Each Hacker News embedding has 384 `Float32` coordinates. At 52 bytes per post, the [RaBitQ](https://arxiv.org/abs/2405.12497) codes are about one-thirtieth the size of the original 1,536-byte vectors. We’ll see how RaBitQ builds that code after we’ve tried a search.

To find the ten closest posts, ClickHouse searches in two steps:

1. **Build a shortlist.** ClickHouse applies any SQL filters, scans the eligible posts’ quantized codes, and estimates their distances from the query vector. It deliberately keeps more than ten candidates. With `LIMIT 10` and `vector_search_index_fetch_multiplier = 5`, it keeps up to 50.
2. **Rescore the candidates.** ClickHouse reads the full embeddings for those candidates, computes their exact cosine distances, and returns the closest ten. A post that ranked twelfth by its code can still finish eighth once we compare the full vectors.

Let’s use the embedding on search term “[Opus 1.2 Released](https://news.ycombinator.com/item?id=14598136)” as our query. How quickly can we find ten similar posts among 300,000, and does our shortlist of 50 give us the same ten as an exact scan?

## Search 300,000 Hacker News posts

We ran the examples on a single AWS EC2 `m6i.8xlarge` instance with 32 vCPUs, 128 GiB of RAM, and EBS storage, using ClickHouse 26.11.16.15. The query-result cache was disabled.

Let's first load 300,000 posts from a [public Hacker News dataset](https://clickhouse.com/docs/get-started/sample-datasets/hacker-news-vector-search). Each post has a 384-dimensional embedding from [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2). Declaring the `Quantized` codec on the vector column tells ClickHouse to build a code for each post as it arrives. The codec shipped in [ClickHouse 26.7](https://clickhouse.com/blog/clickhouse-release-26-07). This example uses the `enable_quantized_codec` setting introduced in 26.8.

```sql
SET enable_quantized_codec = 1;

CREATE TABLE hackernews
(
    id         UInt32,
    title      String,
    type       LowCardinality(String),
    post_score Int32,
    vec        Array(Float32) CODEC(Quantized('rabitq', 384))
)
ENGINE = MergeTree ORDER BY id;

INSERT INTO hackernews
SELECT id, title, JSONExtractString(metadata, 'type'), post_score, vector
FROM s3(
    concat(
        'https://clickhouse-datasets.s3.amazonaws.com/',
        'hackernews-miniLM/hackernews_part_1_of_1.parquet'
    ),
    NOSIGN
)
WHERE length(vector) = 384
LIMIT 300000
-- Preserve file order so each run loads the same 300,000 posts.
-- Limit parallelism to help reproduce the two-part layout used below.
SETTINGS
    input_format_parquet_preserve_order = 1,
    max_threads = 1, max_insert_threads = 1;

```

Now find the ten posts closest to “Opus 1.2 Released” (ID `14598136`). The query takes that post’s vector as its reference and orders the candidates by cosine distance. A smaller distance means a closer match.

```sql
WITH (SELECT vec FROM hackernews WHERE id = 14598136) AS reference_vec
SELECT id, title, cosineDistance(vec, reference_vec) AS distance
FROM hackernews
ORDER BY distance
LIMIT 10
SETTINGS vector_search_use_quantized_codes = 1, 
          vector_search_index_fetch_multiplier = 5;
```

**Ten closest posts to “Opus 1.2 Released”**

| Post ID | Title | Cosine distance |
| :--- | :--- | :--- |
| 14597901 | Opus 1.2 Released | 0 |
| 14598136 | Opus 1.2 Released | 0 |
| 14567786 | Tensorflow 1.2 released | 0.21577787 |
| 11196179 | Pirouette 0.1.0 released | 0.24390322 |
| 11243159 | Jare.io, 0.1 released | 0.24638718 |
| 11002682 | Magit v2.5 released | 0.25274807 |
| 11139937 | WINE 1.9.4 Released | 0.25798035 |
| 11107986 | Musl 1.1.13 released | 0.26111197 |
| 14735688 | Astropy 2.0 Released | 0.26551956 |
| 11192888 | C4H 2.0 released | 0.26562124 |

**Search latency across all 300,000 posts**

| Search method | Median | p95 | Recall@10 |
| :--- | :--- | :--- | :--- |
| Exact scan | 314.9 ms | 319.2 ms | 10/10 |
| RaBitQ ×5 | 52.0 ms | 55.4 ms | 10/10 |
| HNSW ×1 | 9.5 ms | 10.0 ms | 10/10 |

After one warm-up per method, we timed 25 repetitions of the same Opus query. The table shows median and p95 latency. Recall@10 is the fraction of the exact scan’s ten nearest neighbors that each method returned. A score of 10/10 means it found all ten. The x value is the fetch multiplier, which ClickHouse multiplies by the LIMIT to calculate the number of candidates which the initial shortlisting step returns. For example, `LIMIT 10`, RaBitQ ×5 shortlists up to 50 posts for exact rescoring. HNSW ×1 sets a target of ten candidates for each graph search.

## What does ClickHouse read to find the top 10?

Suppose we want only stories that earned at least 50 points. We can keep the same search and add two conditions to the `WHERE` clause.

```sql
WITH (SELECT vec FROM hackernews WHERE id = 14598136) AS reference_vec
SELECT id, title, cosineDistance(vec, reference_vec) AS distance
FROM hackernews
WHERE type = 'story' AND post_score >= 50
ORDER BY distance
LIMIT 10
SETTINGS
    vector_search_use_quantized_codes = 1,
    vector_search_index_fetch_multiplier = 5
```

**Ten closest stories with at least 50 points**

| Post ID | Title | Cosine distance |
| :--- | :--- | :--- |
| 14598136 | Opus 1.2 Released | 0 |
| 11139937 | WINE 1.9.4 Released | 0.25798035 |
| 14432976 | ReactOS 0.4.5 Released | 0.2680658 |
| 14548285 | Tails 3.0 Released | 0.269413 |
| 11117510 | ReactOS 0.4.0 Released | 0.27932322 |
| 11121734 | Go 1.6 is Released | 0.32181334 |
| 14570997 | Calibre 3 released | 0.34548616 |
| 14549890 | React v15.6.0 Released | 0.36514884 |
| 1102633 | Rails 3.0 Beta Release | 0.38524848 |
| 17357177 | Erlang OTP 21.0 is Released | 0.40746844 |

**Search latency with the story and score filters**

| Search method | Median | p95 | Recall@10 |
| :--- | :--- | :--- | :--- |
| Exact scan | 315.0 ms | 319.0 ms | 10/10 |
| RaBitQ ×5 | 50.9 ms | 54.1 ms | 10/10 |
| HNSW ×5 | 11.8 ms | 12.9 ms | 10/10 |
| HNSW ×250 | 18.3 ms | 18.8 ms | 10/10 |

Here the multiplier acts at different stages. RaBitQ ×5 selects up to 50 candidates after applying the story and score filters. HNSW searches the graph first. With `LIMIT 10`, ×5 requests up to 50 candidates per graph search and ×250 requests up to 2,500, giving the filters more candidates to work with. Both HNSW runs achieved full recall on this two-part table.

Of the 300,000 posts, 2,531 met both filters. `EXPLAIN PLAN` shows the two stages, with the target vector as `reference_vec`:

```text
Output: id, title, cosineDistance(vec, reference_vec)

Limit (preliminary LIMIT)
│  Limit 10
│  Offset 0
└──Sorting (Sorting for ORDER BY)
   │  Sort description: cosineDistance(vec, reference_vec) ASC
   │  Limit 10
   └──JoinLazyColumnsStep
      ├──Limit (quantized shortlist limit)
      │  │  Limit 50
      │  │  Offset 0
      │  └──Sorting (quantized shortlist sort)
      │     │  Sort description: __quantizeDistance(
      │     │      vec.quantized, reference_vec, 'rabitq', 384, 0, 0
      │     │  ) ASC
      │     │  Limit 50
      │     └──ReadFromMergeTree (hackernews)
      │           Read type: Default
      │           Parts: 2 | Granules: 46
      │           Output: vec.quantized, _part_offset, _part_starting_offset
      │           Prewhere filter
      │           Prewhere filter column:  post_score >= 50 AND type = 'story'
      │           Indexes:
      │             PrimaryKey
      │               Condition: true
      │               Parts: 2/2
      │               Granules: 46/46
      │             Ranges: 2
      └──LazilyReadFromMergeTree
            Lazily read columns: id, title, vec
```

ClickHouse applies the story and score filters, scans the compact codes, and keeps up to 50 candidates. It [fetches their original vectors](https://clickhouse.com/blog/clickhouse-gets-lazier-and-faster-introducing-lazy-materialization) for exact rescoring. The shortlist reads its 52-byte codes from `vec.quantized`.

You can see the code file alongside the original vectors in the largest data part.

```bash
PART=$(clickhouse client -q "
    SELECT path
    FROM system.parts
    WHERE table = 'hackernews' AND active
    ORDER BY rows DESC
    LIMIT 1
")
ls -lh "$PART"/vec*.bin
```

```text
263M  vec.bin             # original vectors
8.9M  vec.quantized.bin   # RaBitQ codes
1.4M  vec.size0.bin       # array lengths
```

**Vector files in the largest part**

| File in largest part | Bytes | Contents |
| :--- | :--- | :--- |
| vec.bin | 274,949,639 | Original Float32 vectors |
| vec.quantized.bin | 9,308,623 | 52-byte RaBitQ codes |
| vec.size0.bin | 1,432,342 | Array lengths |

This part contains 178,999 posts. The RaBitQ code file occupies 9.31 MB, about one-thirtieth the size of the 275 MB file containing the original vectors. How does RaBitQ fit enough information into 52 bytes per post to recognize similar posts?

## How RaBitQ turns 384 dimensions into a 52-byte code

Of the 52 bytes in a RaBitQ code, 48 store one sign bit for each of the 384 coordinates. The other four store a correction factor. Before RaBitQ takes those signs, it rotates the embedding.

### What does rotating a vector do?

Imagine an arrow pointing from the origin to `(1, 0)`. Turn it 45° counterclockwise and its tip moves to about `(0.707, 0.707)`. The arrow is still one unit long, but now its length is spread across both coordinates. If you turn a second arrow by the same amount, the angle between the two stays the same.

RaBitQ applies the same rotation to every embedding in the column and to the query vector. That preserves the cosine distance between them. The benefit comes when RaBitQ keeps just the sign of each rotated coordinate. A large coordinate and a tiny one each get one bit, so a few large coordinates can be poorly represented. Rotation mixes their values across many coordinates, giving the sign bits a better chance of capturing the vector’s direction.

Let’s see what that looks like for “Opus 1.2 Released.” The first query plots the 384 coordinates of the original embedding. The second uses [`randomHadamardTransform`](https://clickhouse.com/docs/reference/functions/regular-functions/array-functions#randomHadamardTransform) to illustrate the rotation in SQL. When ClickHouse writes a RaBitQ code on insert, the codec performs its own rotation internally.

```sql
WITH (SELECT vec FROM hackernews WHERE id = 14598136) AS r
SELECT round(tupleElement(h, 1), 3) AS bin_from,
       bar(tupleElement(h, 3), 0, 100, 40) AS coordinates
FROM (SELECT arrayJoin(histogram(12)(x)) AS h FROM (SELECT arrayJoin(r) AS x))
ORDER BY bin_from
```

| bin_from | coordinates |
| :--- | :--- |
| -0.133 | `███▋` |
| -0.11 | `███` |
| -0.087 | `████████████` |
| -0.058 | `███████████████████████████` |
| -0.028 | `██████████████████████████████████` |
| 0.002 | `████████████████████████▎` |
| 0.025 | `██████████████████▏` |
| 0.043 | `█████████████▋` |
| 0.062 | `████████▏` |
| 0.081 | `█████▊` |
| 0.103 | `██▉` |
| 0.138 | `▋` |

Now apply three rotations with different seeds to the same embedding and plot its coordinates again.

```sql
WITH (SELECT vec FROM hackernews WHERE id = 14598136) AS v,
     randomHadamardTransform(
         randomHadamardTransform(
             randomHadamardTransform(v, 1), 2
         ), 3
     ) AS r
SELECT round(tupleElement(h, 1), 3) AS bin_from,
       bar(tupleElement(h, 3), 0, 100, 40) AS coordinates
FROM (SELECT arrayJoin(histogram(12)(x)) AS h FROM (SELECT arrayJoin(r) AS x))
ORDER BY bin_from
```

| bin_from | coordinates |
| :--- | :--- |
| -0.186 | `▍` |
| -0.174 | `▊` |
| -0.141 | `██▋` |
| -0.102 | `██████████▎` |
| -0.072 | `████████████████▊` |
| -0.046 | `███████████████████████████▊` |
| -0.022 | `██████████████████████████▌` |
| 0.002 | `███████████████████████▊` |
| 0.024 | `██████████████████▋` |
| 0.049 | `█████████████████▍` |
| 0.076 | `██████` |
| 0.103 | `██▎` |

After rotation, the coordinates form a more nearly bell-shaped distribution around zero. The histogram shows what happened to one vector.

To check what happened to similarity, take two posts and apply the same rotation to both. Compare their norms, L2 distance, and cosine distance before and after the transform.

```sql
WITH (SELECT vec FROM hackernews WHERE id = 11) AS a,
     (SELECT vec FROM hackernews WHERE id = 14598136) AS b,
     randomHadamardTransform(a, 1) AS ra,
     randomHadamardTransform(b, 1) AS rb
SELECT
    round(L2Norm(a), 5)               AS norm,
    round(L2Norm(ra), 5)              AS norm_rot,
    round(L2Distance(a, b), 5)        AS distance,
    round(L2Distance(ra, rb), 5)      AS distance_rot,
    round(cosineDistance(a, b), 5)    AS angle,
    round(cosineDistance(ra, rb), 5)  AS angle_rot
```

| norm | norm_rot | distance | distance_rot | angle | angle_rot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 1.37403 | 1.37403 | 0.94399 | 0.94399 |

### What can one bit per dimension tell us?

The cosine distance between the two posts was 0.94399 both before and after rotation. RaBitQ now makes a deliberate approximation. It keeps only the sign of each rotated coordinate. Nearby vectors tend to agree on more signs, so the pattern of signs gives us a quick estimate of similarity.

The codec writes a 1 for a nonnegative coordinate and a 0 for a negative one. For a 384-dimensional vector, those signs take up 48 bytes of the 52-byte code. ClickHouse handles the encoding on insert. Here’s what the first eight coordinates of our reference post look like using the same illustrative rotation.

```sql
WITH (SELECT vec FROM hackernews WHERE id = 14598136) AS x,
     randomHadamardTransform(
         randomHadamardTransform(
             randomHadamardTransform(x, 1), 2
         ), 3
     ) AS o
SELECT arrayMap(v -> round(v, 3), arraySlice(o, 1, 8))    AS v,
       arrayMap(v -> toUInt8(v >= 0), arraySlice(o, 1, 8)) AS sign,
       round(L2Norm(o) / L1Norm(o), 4)                     AS factor;
```

**First eight coordinates and their encoded bits**

| Coordinate | Rotated value | Sign bit |
| :--- | :--- | :--- |
| 1 | 0.065 | 1 |
| 2 | 0.012 | 1 |
| 3 | 0.033 | 1 |
| 4 | -0.059 | 0 |
| 5 | -0.057 | 0 |
| 6 | 0.002 | 1 |
| 7 | 0.006 | 1 |
| 8 | -0.041 | 0 |

The correction factor for all 384 coordinates was 0.0635.

Another advantage of a codec like `rabitq` is that calculating similarity becomes cheaper, as the floating-point multiplication per dimension gives way to SIMD-friendly bit counting ([`popcount`](https://en.wikipedia.org/wiki/Hamming_weight)).

## What do you gain from a larger shortlist?

Now let’s ask for 100 neighbors. How many of the true nearest neighbors do we recover by checking 500 candidates instead of 100?

If a post misses the shortlist, rescoring never sees its original vector. Increasing `vector_search_index_fetch_multiplier` gives more posts a chance to reach that second stage. For a top-100 search, ×1 asks for 100 candidates and ×5 asks for 500. We tried both settings on 300,000 Hacker News posts and on [10 million 768-dimensional image embeddings from LAION](https://clickhouse.com/docs/get-started/sample-datasets/laion5b).

Each timing row covers 30 reference queries run three times after warm-up on one data part per table. Recall@100 is the average share of the true 100 nearest neighbors returned. Each method returned 100 rows per query.

**Hacker News top 100 among 300,000 posts**

| Method | Warm median | Warm p95 | Recall@100 |
| :--- | :--- | :--- | :--- |
| Exact scan | 122.0 ms | 129.2 ms | 100% |
| RaBitQ ×1 | 43.9 ms | 60.3 ms | 68% |
| RaBitQ ×5 | 152.3 ms | 167.3 ms | 94.87% |
| RaBitQ ×20 | 159.6 ms | 173.8 ms | 99.93% |
| HNSW ×1 | 23.9 ms | 32.4 ms | 93.63% |
| HNSW ×10 with exact rescoring | 125.5 ms | 146.0 ms | 98.83% |

HNSW used a search candidate list of 1,024. At ×10 it reranked up to 1,000 candidates by exact distance.

**LAION top 100 among 10 million images**

| Method | Warm median | Warm p95 | Recall@100 |
| :--- | :--- | :--- | :--- |
| Exact scan | 560.3 ms | 572.1 ms | 100.00% |
| RaBitQ ×1 | 82.4 ms | 87.5 ms | 67.97% |
| RaBitQ ×5 | 152.3 ms | 160.6 ms | 97.07% |

The LAION tables stored 768-dimensional BFloat16 vectors. The exact baseline uses those same stored vectors.

**Hacker News top 100 among stories with at least 50 points**

| Method | Warm median | Warm p95 | Recall@100 |
| :--- | :--- | :--- | :--- |
| Exact scan | 119.9 ms | 128.4 ms | 100% |
| RaBitQ ×5 | 156.1 ms | 174.2 ms | 99.63% |
| HNSW ×800, then filter | 501.2 ms | 609.9 ms | 97.1% |

The story filter leaves 2,531 eligible posts. In this separate top-100 comparison, HNSW used a search candidate list of 512 and could request up to 80,000 candidates before filtering.

On Hacker News, the exact scan was faster than RaBitQ ×5 for top 100. On LAION, RaBitQ ×5 was 3.7× faster than exact and recovered 97.07% of the true neighbors.

## What happens when new vectors arrive?

HNSW gave us the fastest Opus lookup. What did that graph cost to maintain as new posts arrived?

We loaded 299,000 posts, inserted another 1,000 as a second data part, then forced ClickHouse to merge the two parts. The table shows the median time for each operation across three trials.

| Method | Insert 299,000 posts | Insert 1,000 more | Merge the two parts |
| :--- | :--- | :--- | :--- |
| Plain Float32 | 1.61 s | 22.5 ms | 1.65 s |
| RaBitQ | 2.32 s | 26.2 ms | 2.04 s |
| Product | 20.12 s | 1.90 s | 21.03 s |
| HNSW | 23.56 s | 36.4 ms | 23.54 s |

A 1,000-row insert took 26.2 ms with RaBitQ and 36.4 ms with HNSW. The larger difference came when those parts merged. RaBitQ finished in 2.04 seconds. HNSW took 23.54 seconds to build the graph for the merged part.

[Product quantization](https://doi.org/10.1109/TPAMI.2010.57) trains a codebook for each part. Even the batch of 1,000 posts took 1.90 seconds to insert.

**On-disk storage after merging the 300,000 posts**

| Method | Code or index files | Whole part |
| :--- | :--- | :--- |
| Plain Float32 | None | 419.13 MB |
| RaBitQ | 15.60 MB | 480.99 MB |
| Product | 14.79 MB | 480.18 MB |
| HNSW | 204.84 MB | 623.97 MB |

These are median compressed sizes across three trials, in decimal MB. Dedicated files include the code or index and its marks. The Product total also includes its codebook.

To test visibility during ingestion, we started with 288,000 posts and inserted twelve batches of 1,000. We ran an Opus search alongside each insert and probed for the new post immediately after acknowledgment. We continued searching during the merge of the 13 parts.

**Opus search latency while new posts arrived**

| Method | Median during insert | Median during merge | Merge probes | New ID on first check |
| :--- | :--- | :--- | :--- | :--- |
| Exact scan | 114.9 ms | 111.0 ms | 7 | 12/12 |
| RaBitQ ×5 | 33.7 ms | 31.1 ms | 8 | 12/12 |
| HNSW ×1 | 10.1 ms | 15.1 ms | 97 | 12/12 |

All twelve searches per method overlapped an insert. These are client-observed times. The longer HNSW merge allowed more probes at the same sampling interval.

## Which codec should you start with?

For embeddings like these, start with `rabitq` and a fetch multiplier of 5. Measure recall and latency on representative queries with the filters you expect to use. If recall falls short, raise the multiplier and measure the cost of rescoring more candidates. If a larger shortlist gets too expensive, try a longer code. The table shows the extra storage per 384-dimensional vector and when each codec is worth testing.

| Method | Code bytes | Distance | When to consider it |
| :--- | :--- | :--- | :--- |
| `rabitq` | 52 | cosine | Start here. Tune the multiplier against your recall target. |
| `turboquant` | 100 | cosine | Second bit plane. Compare the extra scan bytes with the recall gain. |
| `int8` | 388 | cosine, L2 | High recall at ×5 on these datasets. Check that the latency fits your workload. |
| `prefix` | depends on prefix length | cosine, L2 | For [Matryoshka-trained embeddings](https://www.sbert.net/examples/sentence_transformer/training/matryoshka/README.html). Test whether a short prefix is enough. |
| `product` | depends on sub-vector count | cosine, L2 | Cost for codebook training at insert and merge. Worth it when the search gain is validated. |

With `LIMIT 100` and a fetch multiplier of 5, each codec gets the same 500-candidate target. The following tables use the same 30 references and three warm runs per reference as the shortlist comparison.

**Hacker News codec comparison at ×5**

| Codec | Code per row | Warm median | Warm p95 | Recall@100 |
| :--- | :--- | :--- | :--- | :--- |
| RaBitQ | 52 B | 152.3 ms | 167.3 ms | 94.87% |
| TurboQuant | 100 B | 159.0 ms | 172.7 ms | 97.90% |
| int8 | 388 B | 182.7 ms | 199.8 ms | 97.93% |
| Product | 48 B | 158.2 ms | 173.0 ms | 97.37% |
| Prefix, int8 (96) | 100 B | 156.2 ms | 166.7 ms | 81.53% |

The Product encoding also required a 393,241-byte compressed codebook for this part. The prefix test used the first 96 of the 384 MiniLM coordinates with Int8 quantization.

**LAION codec comparison at ×5**

| Codec | Warm median | Warm p95 | Recall@100 |
| :--- | :--- | :--- | :--- |
| RaBitQ | 152.3 ms | 160.6 ms | 97.07% |
| TurboQuant | 209.3 ms | 220.2 ms | 98.00% |
| int8 | 604.7 ms | 618.3 ms | 100.00% |
| Product | 249.3 ms | 256.0 ms | 99.67% |

## When the next post arrives

For “Opus 1.2 Released,” ClickHouse scanned 52-byte RaBitQ codes, rescored up to 50 full embeddings, and found the same ten posts as the exact scan. The warm query took 52 ms with RaBitQ and 9.5 ms with HNSW. For that lookup, the graph was faster.

But a Hacker News feed keeps growing between searches. In our live test, both methods found the newly inserted post on the first check after each of twelve inserts. The difference showed up in the work ClickHouse did as the table grew. In the two-part merge test, the merge took 23.54 seconds with HNSW and 2.04 seconds with RaBitQ.

That’s when a quantized scan is worth considering. If scanning compact codes meets your latency and recall targets while new data is arriving, you can serve similarity search directly from the same MergeTree table you use for analytics. When the next post lands, its search code is already there.

HNSW and RaBitQ are just two of the many ways to perform vector search in ClickHouse. We’ve also briefly touched on [QBit](https://clickhouse.com/blog/qbit-vector-search) earlier in this post, and there’s more to explore.

Curious how these different approaches compare?

Alexey Milovidov built [embeddings.info](https://embeddings.info/), an interactive, ClickHouse-powered playground where you can explore millions of image embeddings and experiment with different vector search techniques.

![Embeddings Explorer showing the nearest matches for a white cat among millions of photos](https://clickhouse.com/uploads/embeddings_explorer_cats_abe08e4c5d.png)

Pick an image, find its nearest neighbors, and experiment with different quantization methods, bit precisions, and numbers of dimensions. You can see how each choice affects both search speed and the quality of the results.

We’ll take a closer look at the different vector search options in ClickHouse, their trade-offs, and when to use each in a future post.

In the meantime, [have fun finding similar cats](https://embeddings.info/#corpus=photos&ds=siglip2&mode=thumbs&proj=UMAP+3D&z=0&x=2147483648&y=2147483648&md5=16dbca1accca4e8a3c63569a69efaba7&type=Int8&rot=rotated&bits=2&dims=384). 🐱