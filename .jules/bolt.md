## 2024-08-25 - [Memoizing Deterministic Regex Compilations]
**Learning:** NLP and text-processing pipelines, especially within `openmed.clinical`, heavily rely on compiling sets of strings into regex patterns (`_cue_pattern`). Without caching, iterating over sentences/documents triggers repetitive regex parsing, slowing down throughput dramatically.
**Action:** Always memoize deterministic regex compilations and lexicon generation (e.g., using `@functools.lru_cache`) with tuple parameters instead of lists to prevent severe performance bottlenecks during repeated string/span evaluations.
