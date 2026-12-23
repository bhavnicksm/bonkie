<div align="center">

<img src="./assets/bonkie-logo.png" alt="bonkie" width="460">

_A tiny, fast, and correct text chunking prototype — Chonkie v2.0 in [Blood](https://blood-lang.org/)_

</div>

## Chunkers

| Chunker | Description |
| --- | --- |
| `RecursiveChunker` | Splits text hierarchically across ordered delimiter levels (`\n\n`, sentences, punctuation, spaces), merges neighbors up to `chunk_size`, and falls back to UTF-8 character cuts. |
| `TokenChunker` | Splits text into fixed-size token windows with optional `Overlap.Tokens` or `Overlap.Fraction` using galloping + binary search. |
| `SentenceChunker` | Splits text on sentence boundaries and groups sentences up to `chunk_size`, falling back to character cuts for oversized sentences. |

Built-in tokenizers:
- `Tokenizer.gpt2()` / `Tokenizer.gpt2_from_tiktoken(content)` — GigaToken-inspired byte-level GPT-2 BPE tokenizer in pure Blood: hybrid `256×256` dense + packed-`u64` Fibonacci open-addressed pair-rank table, dual-path BPE merge (inline scan for `len <= 32`, `O(n log n)` doubly-linked list + binary min-heap for longer pretokens), packed-`u64` short-pretoken cache (`len <= 7`) backed by a flat token arena, hand-rolled GPT-2/r50k pretokenizer (also used as a fast `lower_bound` in `RecursiveChunker`), and `.tiktoken` (`<base64> <rank>`) vocabulary loading.
- `Tokenizer.characters()` (Unicode scalar values), `Tokenizer.words()` (word/whitespace/punctuation spans), and `Tokenizer.bytes()` (UTF-8 byte budget).

## Guarantees

Every chunker is verified against Chonkie v2's 5 invariants (via matrix tests and Blood's seeded property-based tests):

1. **Reconstruction**: with zero overlap, concatenating chunk texts reproduces the exact input.
2. **Offsets**: `source[chunk.start..chunk.end] == chunk.text` for every chunk.
3. **Token counts**: `chunk.token_count` matches the tokenizer and never exceeds `chunk_size` (except an indivisible single codepoint).
4. **Reproducibility**: identical input always produces identical chunks.
5. **No mangling**: no dropped whitespace or delimiters, and every chunk boundary is a valid UTF-8 character boundary.

## Quickstart

Requires [Blood](https://github.com/anomalyco/blood) (`v0.0.19`) and Clang 16+.

```sh
blood test
blood check
blood lint
blood build bonkie.main -o ./bonkie
```

### CLI

```sh
# Recursive chunking with the GigaToken-style GPT-2 BPE tokenizer
printf "First paragraph.\n\nSecond paragraph.\n\nThird." | ./bonkie -c recursive -t gpt2 -s 8 --json

# Encode with GPT-2 BPE (pass --vocab r50k_base.tiktoken for the full 50,257-token vocab)
printf "I'm bonkie, chunking the tokens in blood!" | ./bonkie --encode

# Token chunking with overlap
printf "blood bonkie chunks fast" | ./bonkie -c token -t words -s 3 -o 1 --json

# Sentence chunking from a file
./bonkie -c sentence -t chars -s 120 -f document.txt
```

### Library

```blood
let rc = RecursiveChunker.new(Tokenizer.gpt2()).with_chunk_size(512)
let chunks = rc.chunk(text)?

let tc = TokenChunker.new(Tokenizer.words())
    .with_chunk_size(128)
    .with_overlap(.Fraction { ratio: 0.25 })
let windowed = tc.chunk(text)?
```
