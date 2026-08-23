## 2025-10-23 - NLP regex compilation bottleneck in openmed
**Learning:** Frequent recompilation of regexes inside clinical context lexicon resolution in `openmed.clinical.context._compiled_context_lexicon` was a severe performance bottleneck during repeated string/span evaluations, resulting in >50% overhead for simple context lookups.
**Action:** Always memoize deterministic regex compilations and lexicon generation in text-processing pipelines (using `@functools.lru_cache`) to prevent repeating expensive regex compilation work.
