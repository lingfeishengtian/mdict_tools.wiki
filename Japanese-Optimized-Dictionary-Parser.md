The Japanese language is a very unique language, namely due to the fact that it uses 3 writing systems heavily influenced by historical reasons. The three scripts it uses are: Kanji, Hiragana, and Katakana. Kanji is a logographic script of Chinese origin that represents meaning while the latter two are syllabaries that represent sound. In modern day Japanese, these scripts are mixed in a single sentence.

I highly recommend reading about [Mdict Files](https://github.com/zhansliu/writemdict/blob/master/fileformat.md) first before continuing for a broader context, but I try to explain concepts without prior understanding of Mdict files.

Due to their unique writing system, a single word can often be written in multiple ways. It could depend on context, nuance, style, or historical reasons.

For example: わかる (wakaru – “to understand”)
- わかる (very common modern spelling)
- 分かる (standard kanji form)
- 判る / 解る (less common variants, but historically attested)

There are also cases where entirely different kanji share the same pronunciation but carry different meanings. For example, はし (hashi) can mean:
- 橋 (bridge)
- 箸 (chopsticks)
- 端 (edge)

Therefore we run into a few problems computationally when searching a dictionary.

# Big O Notation Legend

- `C(x)`: The time it takes to compress X
- `UC(x)`: The time it takes to uncompress X
- `K`: Number of keys (searchable entries)
- `R`: Number of records
- `SR`: Number of search results

Note that `K >= R`

# Mdict Preface

Before we dive in to the computational challenges and solutions, a rough understanding of Mdict files should be obtained before continuing.

Jitendex, one of the most popular open source English to Japanese dictionaries, uses two file formats: Yomitan and Mdict. Yomitan is essentially just a cluster of JSON files, which becomes inefficient, computationally expensive, and large (upwards of 500 MB). Mdict is a compressed version of the dictionary format. It comprises of 2 files: an MDX file and MDD file. We will mostly focus on MDX files here.

An MDX file can be said to be split into three sections. Header, KeySection, and RecordSection.

The header provides basic information like metadata, versioning, etc.

The key section provides a compressed and fast index for searching the records. To search for a record, it takes `O(log K + UC(key_block))` (more details below)

The records section contains compressed blocks of records. To obtain a record, it takes `O(log R + UC(record_block))`. However, I will be mostly focusing on key section, I will ignore the time complexity to obtain a record for simplicity.

**An important note: Decompression is extremely expensive**

# Orthographic Normalization Problem

Taking the わかる (wakaru) example from above, each unique reading of the word must be able to be searched and result to the same dictionary record. Furthermore, learners should be able to look at the search results and instantly see all the readings for a certain word[^1].


> [!NOTE]
> There are many reasons why a reader may read a reading and not initially understand the meaning until after seeing the other readings. For example: Seeing an uncommon reading such as 判る may be daunting to a learner (or even native), but after seeing the more common reading 分かる would instantly help the reader understand the word without reading the definition.


In an Mdict file, we are unable to figure out the list of readings from a key search. One can view the Mdict file such as SearchKey -> Record. There is no in between to tell us what the list of readings are. We could loop every single key and figure out which keys overlap, but this would be `O(K * UC(block))`[^2]. If we were to do a prefix search query, this would be `O(SR * K * UC(block))` (although one could probably utilize caching to bring this back down to `O(log K)` with an insanely large RAM cost). This is unacceptable in scenarios where we need instantaneous results.

> [!TIP]
> Read [Mdict Analysis](#mdict-big-o-analysis-deatils) for initial explanation. Worst case scenario, each block contains one key, every single block would need decompression to figure out which keys link to the same canonical record.

In other words, Mdict's KeySeciton is a forward-only map $f: K \to R$

The inverse function:

$$
f^{-1}(r) = \{ k \in K \mid f(k) = r \}
$$

would cost `O(K * UC(block))` to compute since we would have to loop through every single key multiplying decompression costs.

# FST Map Solution

The solution to this lies in the new optimized format that this package [mdict_tools](https://github.com/lingfeishengtian/mdict_tools) brings. The expensive task of mapping the keys that have the same records is done once and stored on disk in an extremely efficient compressed format using `fst maps` which are finite state machine representations of sets and maps. 

Furthermore, another section is added (uncompressed) that stores the list of readings. So we can think of the new format as SearchKey -> Readings List -> Record. This makes searching for a key and their readings `O(len(search_query))` (fst decompression is so light that we can amortize it to `O(1)`, [read more about this Big O calculation](https://docs.rs/fst/latest/fst/index.html)).

```mermaid
flowchart TD

    A[User Input: Search Key] --> B[FST Map Lookup]
    B --> C{Is Key Found?}
    
    C -- Yes --> D[Retrieve Readings List]
    D --> E[Access Canonical Record]
    
    C -- No --> F[Return Not Found]

```

The downside is storage on disk cost. Assuming $L$ is the average key length:

$$
\sum_{i=1}^{K} |key_i| \sim O(K \cdot L)
$$

This will add around, in application, added 10MB to the Jitendex dictionary size (from 35MB to 45MB).

# Mdict Big O Analysis Details

An Mdict KeySection is, in short, a bunch of blocks in continuous memory. These blocks are compressed, but when uncompressed, contain a list of (KeyName, KeyID) sorted lexicographically (although this rule is broken sometimes) in contiguous memory. The KeyID is the file offset to the record it references. Decompression is extremely expensive, therefore we cannot scale decompression at all. This means binary searching through the entire list of blocks would cost `O(log K * UC(block))`, causing decompression to scale linearly. To fix this, Mdict comes with a block index. This is an uncompressed list sorted lexicographically that describes the first and last word of each block. This allows us to search keys with a binary search and decode a single block to find our desired KeyID, reducing time complexity to `O(log K + UC(block))`.


```
+--------------------------------------------------+
| Block Index (UNCOMPRESSED)                       |
|--------------------------------------------------|
| firstKey   lastKey   blockOffset                 |
| firstKey   lastKey   blockOffset                 |
| firstKey   lastKey   blockOffset                 |
+--------------------------------------------------+

+--------------------------------------------------+
| Compressed Key Block 0                           |
+--------------------------------------------------+
| Compressed Key Block 1                           |
+--------------------------------------------------+
| Compressed Key Block 2                           |
+--------------------------------------------------+
| ...                                              |
+--------------------------------------------------+


Decompressed Block N:

+--------------------------------------------------+
| KeyName    KeyID                                 |
| KeyName    KeyID                                 |
| KeyName    KeyID                                 |
+--------------------------------------------------+
```

Jitendex works around this by making every key resolve to a record with a `Link`. This link must be binary searched in the key list again to find the actual definition record. This gives us the benefit of not having to repeat the storage of canonical definition records. **Note**: Mdict does not support having multiple keys mapped to the same record.


```mermaid
flowchart TD

    A[Search Key 分かる] --> B[Binary Search Block Index]
    B --> C[Decompress Target Block]
    C --> D[Find KeyID]
    D --> E[Seek Record Section]

    E --> F{Record Contains Link?}

    F -- Yes --> G[Extract Link Target Key]
    G --> H[Binary Search Block Index Again]
    H --> I[Decompress Target Block]
    I --> J[Find Canonical KeyID]
    J --> K[Seek Definition Record]

    F -- No --> K

```

## Extra Section: Improvement Calculations Including Record Retrieval

Using a finite state transducer (FST):

- Surface key → canonical ID lookup: $O(|q|)$, where $|q|$ is the length of the query.
- Retrieve readings list: $O(1)$
- Retrieve record: $`O(\log R + UC(\text{record\_block}))`$

Total cost:

$`
T_{\text{FST}} = O(|q| + \log R + UC(\text{record\_block}))
`$

Compare to MDict-only:

$`
O(K \cdot UC(\text{key\_block}) + \log R + UC(\text{record\_block}))
`$