---
type: Decision
resource: ../../src/coderag/chunk.py
title: One chunker ships, it is third-party, and the part we wrote is the header
description: Six splitter libraries and four boundary strategies were compared on August 2026 evidence. Semantic-text-splitter wins on zero dependencies and offsets, and the measured gain is in the scope header, not the boundary.
tags: [chunking, dependencies, retrieval, evidence]
generated: { by: claude/opus-5, at: 2026-08-19T09:40:00Z }
sources:
  - id: code-chunking-864
    resource: https://arxiv.org/abs/2605.04763
    title: "arXiv:2605.04763 - 864 controlled chunking configurations over RepoEval and CrossCodeEval"
    author: team:arxiv
  - id: no-strategy-dominates
    resource: https://arxiv.org/abs/2608.16586
    title: "arXiv:2608.16586 - eight chunking strategies under Fisher randomization"
    author: team:arxiv
  - id: practical-code-rag
    resource: https://arxiv.org/pdf/2510.20609
    title: Practical Code RAG at Scale
    author: team:arxiv
  - id: cast
    resource: https://arxiv.org/html/2506.15655v1
    title: "cAST - chunking via abstract syntax trees"
    author: team:arxiv
  - id: per-file-dedup
    resource: https://arxiv.org/abs/2608.14838
    title: "arXiv:2608.14838 - per-file dedup against single-shot resolve"
    author: team:arxiv
  - id: pyproject
    resource: ../../pyproject.toml
    title: "pyproject.toml"
---

# Decision

`chunk.py` wraps `semantic-text-splitter` 0.32 and prepends a scope header. There is **one**
splitter and there will not be a second. Every chunker in the index path costs a full re-index to
compare, doubles the store, and multiplies the eval matrix by its own arity. It does that over the
axis the evidence rates lowest.

This question was asked five times during the rebuild, in five different phrasings ("do we need
every chunker from every library", "what about a semantic chunker", "what about tree-sitter",
"what about cAST", "is it adaptive, could more third-party splitters make it more so"). It will be
asked again, which is why the answer is written down rather than left in the diff.

Three things a reader of `chunk.py` will otherwise have to rediscover:

- **`CodeSplitter` is in the pinned wheel.** `semantic-text-splitter` 0.32.0 exports
  `['CodeSplitter', 'MarkdownSplitter', 'TextSplitter']`. `CodeSplitter` is undocumented on the PyPI
  page and takes a tree-sitter grammar, replacing the newline rung with ascending syntax-tree depth.
  It is **declined on purpose**, not overlooked. It is the AST family the 864-config study
  measured as not better. Adopting it costs a `tree_sitter_<language>` package per language, a
  dispatch that does not exist, and a fallback for every file with no grammar. JSON, SVG, minified
  JS, config, the whole unlabeled bucket, which is exactly where the boundaries are actually bad.
- **This is not LangChain's `RecursiveCharacterTextSplitter`**. It binary-searches for the largest
  ladder rung that fits rather than descending a separator list. It never splits below the
  character level, so the degenerate one-character-chunk reports (langchain#10410, #9305) do not
  transfer. The live corpus agrees: **0.0%** sub-line chunks in go, typescript, java and xml across
  18,875 chunks.
- **[arXiv:2608.16586](https://arxiv.org/abs/2608.16586)** (2026-08-17), eight strategies under
  Fisher randomization over 10,000 permutations with Bonferroni correction across 28 comparisons:
  **no strategy dominates** — the winner depends on embedder, dataset, corpus size and metric. Prose
  corpora, so it corroborates rather than governs; 2605.04763 is still the code-specific ruling, and
  nothing code-specific has been published since.

# What the evidence actually says

- **Structure-aware chunking does not beat a sliding window on code.** [864 controlled
  configurations](https://arxiv.org/abs/2605.04763) over RepoEval and CrossCodeEval: Sliding
  Window leads every retriever it was paired with (27.60 / 28.23 / 29.15 / 28.60 EM) against cAST
  (26.84 / 28.42 / 28.73 / 28.79) and function-level chunking (23.40 / 23.98 / 25.10 / 24.35). All
  six pairwise differences important at *p* < 0.05. Function-vs-anything gives Cliff's δ = −1.0, a
  3.57–5.64 pp loss. The same paper reports that **chunk size itself has "a weaker, non-monotonic
  effect"**, and names no default. So 2,000 is a round number in a flat region, not an optimum.
  [*Practical Code RAG at Scale*](https://arxiv.org/pdf/2510.20609) agrees from the other side:
  line-based chunking matched or slightly exceeded LangChain's own syntax-aware splitter.
- **An embedding-breakpoint semantic chunker is the wrong tool twice.** It loses head-to-head on
  prose (69% for recursive 512-token against 54%, emitting 43-token fragments), and on code its
  *input* is broken. It measures topic drift between sentences produced by splitting on `.` and
  newlines, and `.` is a member-access operator. `pkg.Method` is two sentences before a single
  embedding is calculated. It also costs a second GPU pass at ~14× (0.33 MB/s against 4.82), which
  across 61,714 files is the difference between one overnight index and some days.
- **The one contradiction resolves.** [cAST's own paper](https://arxiv.org/html/2506.15655v1)
  reports +1.8 to +4.3 Recall@5 **over naive line-based chunking**, plus +2.67 SWE-bench Pass@1.
  That baseline has no boundary awareness at all. The 864-config study built a better window and
  the gap closed. cAST's delta is mostly the distance between naive and boundary-respecting. A
  library with a boundary hierarchy already closes that distance. Stating the baseline is what
  makes the tie legible, rather than citing only the study that produced it.

# Why this library and not the other five

Verified on PyPI in August 2026 — required dependencies and offset support, not stars:

| Library | Required deps | Offsets | Verdict |
|---|---|---|---|
| **`semantic-text-splitter` 0.32.0** | **none** | `chunk_indices()` | **Ships.** Rust, MIT, `from_callback` for a custom size unit |
| `semchunk` 4.1.1 | tqdm | yes | Close second, but token-oriented where this design counts non-whitespace characters |
| `langchain-text-splitters` 1.1.2 | `langchain-core` | yes | Rejected on the dependency. Its recursive splitter is also the exact baseline the second paper matched |
| `chonkie` 1.7.0 | 6, plus tree-sitter | yes | Rejected: `CodeChunker` is AST, flagged experimental, and warns chunks "may significantly exceed specified size limits" — fatal against a 768-token budget |
| `code-splitter`, `chunkipy`, `llama-index-core` | tree-sitter / 28 / 29 | — | Rejected: a grammar per language, or a framework to get a function |

Three API facts made it usable rather than merely small: `from_callback` lets the size unit be
**non-whitespace characters** (the unit cAST defines; the 864-config study explores 2,000 without
endorsing it — see the correction below). `chunk_indices()` returns each chunk **with its
offset**, so `start_line` is a prefix newline count rather than a re-derivation. A location the
engine had to guess at fails identically to one it calculated. And `overlap`/`trim` are constructor arguments, so measuring overlap stays a one-line arm.

# What we kept, and what we gave up

Kept: the **scope header** — prepended to the embedded and FTS text and never to the stored body.

**The justification given here was wrong and is corrected.** It said the header "is the mechanism
the winning AST chunker actually wins with … cAST has the same parser, lacks the header, and
loses." cAST prepends no header at all. Its gain is from AST boundaries, and its own limits
section says it works "without explicit contextual awareness". The authors name the header as
future work, not as their result.

What the evidence does say. Every *measured* gain for prepending context to a chunk before
embedding comes from one of two sources. One is an LLM-generated blurb (Anthropic's contextual
retrieval, 35% fewer top-20 failures, at one model call per chunk). The other is context trained
into the embedder (late chunking, contextual embedding models). **No published result isolates a
regex scope header**. Adjacent work says a *wrong* header is worse than none, since a topically adjacent but incorrect
distractor is the hardest kind.

So the header is kept as a cheap unevidenced bet with a live kill switch. `CHUNK_HEADER=0` is a
bake-off arm, and whichever way it falls is what ships. It is also the single place per-type
knowledge enters this pipeline, which is why it dispatches on language while the splitter does not.

Given up: the library's ladder has no **dedent** rung, so a column-0 `def` is not preferred over an
arbitrary line break. Accepted rather than worked around. Blank lines already separate top-level
declarations in this corpus, and the evidence rates the boundary axis lowest. Re-adding a regex to
snap boundaries reintroduces the code the library was used to delete.

# Measured 2026-08-21: bad boundaries are a filtering problem, not a splitter problem

157 stores, 70,218 files, 232,783 chunks. Counting chunks over 500 characters holding **one line
break or none** — meaning both the blank-line and the newline rung failed:

| lang | chunks | sub-line |
|---|---|---|
| go, typescript, java, xml | 18,875 | 0.0% |
| php, vue, python, markdown, yaml | 82,429 | 0.6–1.6% |
| css | 10,924 | 9.1% |
| json | 25,629 | 13.5% |
| javascript | 23,487 | 19.4% |
| html | 1,978 | 22.9% |
| unlabeled | 38,208 | 27.8% |

10.12% overall, and every point of it is in generated or minified content. Every chunk in the corpus
is in the 2,000 non-whitespace budget and per-language p50 runs 1,583–1,946, so the splitter
packs tightly and never overruns. **The fix for the 10% is upstream of the chunker**: the `.svg`,
minified and lockfile filters that landed the same day. Any splitter swap argued on this number is
aimed at the wrong module.

Re-measured after those filters landed: **4.64%** over 193,927 chunks, with the whole drop coming
from content leaving the index rather than from any boundary moving. What is left is json 12.1%,
javascript 13.6% and html 21.4%. Three formats the newline rung cannot help, because minified and
machine-emitted files have no newlines to find. The prediction on the day was under 4%. Recording
the miss is the point. The number says filtering is now spent, and the next increment has to come
from the JSON scope header below, which is still unbuilt.

Two things this measurement makes worth doing and neither is done:

- **A JSON key-path scope header.** 25,629 JSON chunks at 13.5%: a chunk starts mid-object with
  its key in the previous one. The header is the file-path trick one level deeper and needs no new
  dependency. Unbuilt because the file-path arm is the only header arm with evidence behind it.
  Building a second on none is what the derived-header line already cost once.
- **A `max_per_file` A/B.** [arXiv:2608.14838](https://arxiv.org/abs/2608.14838) (2026-08-14):
  disabling per-file dedup dropped gold-file recall 87.8% → 80.6%. It raised single-shot resolve
  by 7.6 pp (GPT) and 3.6 pp (open-weights). It **reversed to −3.2 pp with BM25**, which this
  engine fuses with dense. It maps onto `rank.diversify`, needs no re-index and no store rewrite,
  and the effect is larger than anything in the chunking literature. Separate commit.

Carried risk with its escape hatch: the size callback is Python called from Rust during a binary
search, O(log n) times per chunk over 61,714 files. If it measures badly, fall back to plain
character capacity at ~2,600 and **record the substitution**. The unit becomes approximate, and
that has to be said rather than absorbed.

# The carried risk landed, 2026-09-25

It landed on a different input than predicted. On one line of 7.7 MB the splitter has a single
line boundary to search across, so it measures candidates that grow with the file: the largest
was 853 KB at 3 MB of input, and the full file ran past 175 s. The Python callback is not the
cause. Plain character capacity took 2.69 s on a 1.5 MB one-line file, against 2.90 s through the
callback, so the fallback above would not have helped.

`chunk_text` now cuts any text with a line over `LONG_LINE` (32,768 characters) into windows at
the last newline, comma or space, and it chunks each window. The real file takes 2.08 s, and every
chunk stays within 2,000 units. A file with short lines never reaches the windows, so its chunks
are unchanged and no store is rebuilt. 324 of 141,099 indexed files, 0.23%, have lines that long.
See [the watcher-lane defect](../defects/the-watcher-lane-skipped-the-size-cap.md).
