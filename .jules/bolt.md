
## 2024-08-21 - [Memoizing Expensive Lexicon Instantiation]
**Learning:** Instantiating classes and compiling large numbers of regex patterns (such as in rule-based NLP components like ConText lexicons) every time an inference function is called is extremely slow in Python.
**Action:** When working on NLP/text-processing pipelines (like `openmed.clinical`), always memoize deterministic compilations and lexicon generation using `@functools.lru_cache` to prevent severe performance bottlenecks during repeated evaluations.
