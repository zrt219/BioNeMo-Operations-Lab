## 2024-05-24 - Memoizing NLP Regex Compilation
**Learning:** NLP and clinical text evaluation repetitively instantiates the same compiled regexes and lexicons if missing memoization, leading to heavy redundant object compilation overhead.
**Action:** Always memoize deterministic lexicon object/regex instantiations (e.g. using @functools.lru_cache) and wrap return types in immutables to avoid performance bottlenecks in loops/text processing pipelines.
