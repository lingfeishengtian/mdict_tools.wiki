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

The records section contains compressed blocks of records. To obtain a record, it takes `O(log R + UC(record_block))`

**An important note: Decompression is extremely expensive**

# Orthographic Normalization

Taking the わかる (wakaru) example from above, each unique reading of the word must be able to be searched and result to the same dictionary record. Furthermore, learners should be able to look at the search results and instantly see all the readings for a certain word*.

In an Mdict file, we are unable to figure out the list of readings from a key search. One can view the Mdict file such as SearchKey -> Record. There is no in between to tell us what the list of readings are. We could loop every single key and figure out which keys overlap, but this would be `O(K * UC(block))`. If we were to do a prefix search query, this would be `O(SR * K * UC(block))` (although one could probably utilize caching to bring this back down to `O(log K)` with an insanely large RAM cost). This is unacceptable in scenarios where we need instantaneous results.

- Coming soon more math!

The solution to this lies in the new optimized format that this package brings. The expensive task of mapping the keys that have the same records is done once and stored on disk in an extremely efficient compressed format using `fst maps` which are finite state machine representations of sets and maps. Furthermore, another section is added (uncompressed) that stores the list of readings. So we can think of the new format as SearchKey -> Readings List -> Record. This makes searching for a key and their readings `O(len(search_query))` (fst decompression is so light that we can amortize it to `O(1)`, [read more about this Big O calculation](https://docs.rs/fst/latest/fst/index.html)).

The downside is storage on disk cost. This will add around `O(K * len_str)` of storage which in application added 10MB to the dictionary size (from 35MB to 45MB).

*: There are many reasons why a reader may read a reading and not initially understand the meaning until after seeing the other readings. For example: Seeing an uncommon reading such as 判る may be daunting to a learner (or even native), but after seeing the more common reading 分かる would instantly help the reader understand the word without reading the definition.

# Mdict Big O Analysis Details

- coming soon