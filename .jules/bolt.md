## 2024-05-19 - Regex Compilation Caching
**Learning:** Repetitive regex compilation, particularly when driven by a language parameter across multi-layer logic like `_compiled_context_lexicon`, forms a severe performance bottleneck if not cached.
**Action:** Always memoize functions that return deterministic regular expressions derived from lexicons using `@functools.lru_cache`, provided their arguments are hashable and the returned object is immutable.
