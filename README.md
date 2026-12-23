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

Built-in tokenizers (no external model files required): `Tokenizer.Characters` (Unicode scalar values), `Tokenizer.Words` (pretoken-style word/whitespace/punctuation spans), and `Tokenizer.Bytes` (UTF-8 byte budget).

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
# Recursive chunking from stdin as JSON
printf "First paragraph.\n\nSecond paragraph.\n\nThird." | ./bonkie -c recursive -t chars -s 20 --json

# Token chunking with overlap
printf "blood bonkie chunks fast" | ./bonkie -c token -t words -s 3 -o 1 --json

# Sentence chunking from a file
./bonkie -c sentence -t chars -s 120 -f document.txt
```

### Library

```blood
let chunks = RecursiveChunker.new(.Characters)
    .with_chunk_size(512)
    .chunk(text)?

let windowed = TokenChunker.new(.Words)
    .with_chunk_size(128)
    .with_overlap(.Fraction { ratio: 0.25 })
    .chunk(text)?
```
