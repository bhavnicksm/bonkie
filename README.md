<div align="center">

<img src="./assets/bonkie-logo.png" alt="bonkie" width="460">

# 🩸 bonkie

[![Release](https://img.shields.io/badge/release-v0.1.0-dc2626.svg)](https://github.com/bhavnicksm/bonkie/releases/tag/v0.1.0)
[![Language](https://img.shields.io/badge/blood-v0.0.19-991b1b.svg)](https://blood-lang.org/)
[![Tokenizer](https://img.shields.io/badge/tokenizer-bigatoken_v0.1.1-b91c1c.svg)](https://github.com/bhavnicksm/bigatoken)
[![Property Tests](https://img.shields.io/badge/property_tests-150%2F150_passing-16a34a.svg)](#guarantees)

_The tiny, fast, and correct chunking library — [Chonkie v2.0](https://github.com/feyninc/chonkie/tree/v2) rewritten in [Blood](https://blood-lang.org/)_

[Chunkers](#chunkers) •
[Tokenizers](#tokenizers) •
[Guarantees](#guarantees) •
[Benchmarks](#benchmarks) •
[Installation](#installation) •
[Usage](#usage)

</div>

Tired of making your gazillionth chunker? Sick of bloated RAG ingestion stacks? Want to chunk your texts quickly, losslessly, and in pure [Blood](https://blood-lang.org/)? **bonkie** is here to help — all the BONK, none of the bloat.

**🩸 Pure Blood core**: One small, readable codebase compiled straight to native LLVM (`--opt 3 --lto thin`)<br>
**🔤 Powered by [bigatoken](https://github.com/bhavnicksm/bigatoken)**: Universal tokenization — all 10 ByteLevel BPE schemes, SentencePiece BPE, HuggingFace `tokenizer.json` auto-detection, `.tiktoken`, plus `chars`, `words`, `bytes`, and custom delimiters<br>
**⚡ Fast**: Chunks all 3.36 MB of *War and Peace* into 1,831 lossless 512-token GPT-2 chunks in **293.6 ms** (including full 50,257-token vocab load & JSON output)<br>
**✅ Correct**: Chunks that add back up to your exact text, every single time — verified by 150 seeded property tests<br>
**🔒 Capability-safe**: `bigatoken` runs as a pure library dependency granted only `caps: [.Scheduler]` — zero filesystem, stdio, or host access<br>
**✨ Easy to use**: Native CLI and clean Blood library API that "**just works**"

---

## Chunkers

Three chunkers. Small, fast, lossless. That's the list.

| Name | CLI (`-c`) | Description |
| --- | --- | --- |
| `RecursiveChunker` | `recursive` | Splits text hierarchically across ordered delimiter levels (`\n\n`, sentences, punctuation, spaces), greedily merges neighbors up to `chunk_size`, and falls back to UTF-8 character cuts. |
| `TokenChunker` | `token` | Splits text into fixed-size token windows with optional `Overlap.Tokens` or `Overlap.Fraction` using galloping + binary search. |
| `SentenceChunker` | `sentence` | Splits text on sentence boundaries and groups sentences up to `chunk_size`, falling back to character cuts for oversized sentences. |

## Tokenizers

`bonkie` wraps [`bigatoken`](https://github.com/bhavnicksm/bigatoken) (`v0.1.1`) and built-in lightweight counters behind one unified `Tokenizer` API, so every chunker works with any tokenization strategy out of the box:

| Category | CLI (`-t`) | Models / Formats |
| --- | --- | --- |
| **HuggingFace Auto** | `auto` + `-v tokenizer.json` | Auto-detects pretokenizer scheme, explicit `model.merges` rank ordering, `ignore_merges`, `added_tokens` flags (`lstrip`, `rstrip`, `single_word`, `special`), NFC normalization, and SentencePiece BPE (`<0xHH>` byte fallback + Metaspace `▁`). |
| **ByteLevel BPE (10 schemes)** | `gpt2`, `gpt4`/`cl100k`, `qwen2`, `qwen35`, `olmo3`, `deepseek_v3`, `o200k`, `nemotron`, `nemotron_right_aligned`, `kimi` | OpenAI `.tiktoken` (`r50k_base`, `cl100k_base`, `o200k_base`) or HuggingFace `tokenizer.json` (GPT-2, GPT-4/4o, Llama 3/4, Qwen 2.5/3/3.5, OLMo 2/3, DeepSeek V3/R1, ModernBERT, Phi-4, GLM-4/5, Nemotron, Kimi K2). |
| **SentencePiece BPE** | `sentencepiece` / `spm` / `auto` | Llama 2, TinyLlama, Mistral, Gemma (`tokenizer.json` with `byte_fallback` & `Metaspace`). |
| **Built-in Lightweight** | `chars`, `words`, `bytes`, `delim:<sep>`, `gpt2` | Zero external files required — Unicode scalar values, word spans, UTF-8 byte budgets, custom delimiter splitting, or starter GPT-2 BPE. |

## Guarantees

Every chunker holds all five [Chonkie v2](https://github.com/feyninc/chonkie/tree/v2) invariants, verified by 16 unit tests and 150 seeded property-based test cases (`blood test -k property --seeds 0:50`):

1. **Reconstruction**: with zero overlap, joining chunk texts reproduces the exact original input (including `\r\n` and multilingual UTF-8).
2. **Offsets**: `source[chunk.start..chunk.end] == chunk.text` for every chunk.
3. **Token counts**: `chunk.token_count` matches the tokenizer and never exceeds `chunk_size` (except an indivisible single codepoint).
4. **Reproducibility**: identical input always produces identical chunks.
5. **No mangling**: no dropped whitespace or delimiters, and every chunk boundary is a valid UTF-8 character boundary.

## Benchmarks

End-to-end chunking on *War and Peace* (3.36 MB, UTF-8 with `\r\n`) using the release binary (`--opt 3 --lto thin`) with full 50,257-token GPT-2 vocab:

| Workload | Output | Wall Time (incl. vocab load + JSON) | Lossless |
| --- | --- | ---: | :---: |
| `bonkie -c recursive -t gpt2 -v gpt2.tiktoken -s 512 -j` | 1,831 chunks (`max_tok = 512`) | **293.6 ms** | 100% |

Under the hood, [`bigatoken`](https://github.com/bhavnicksm/bigatoken) encodes at up to **540.3 MB/s** across GPT-2, OLMo 2/3, DeepSeek V3, Qwen 2.5, ModernBERT, and TinyLlama SentencePiece — faster than GigaToken (Rust) on 6/6 HuggingFace tokenizers with 100% bit-exact oracle parity.

## Installation

### Prebuilt Linux Binary

Download `bonkie-v0.1.0-linux-x86_64` from the [v0.1.0 Release](https://github.com/bhavnicksm/bonkie/releases/tag/v0.1.0):

```sh
chmod +x bonkie-v0.1.0-linux-x86_64
./bonkie-v0.1.0-linux-x86_64 --help
```

### Build from Source

Requires [Blood](https://github.com/anomalyco/blood) (`v0.0.19`) and Clang 16+:

```sh
git clone https://github.com/bhavnicksm/bonkie.git
cd bonkie
blood pkg lock
blood build --opt 3 --lto thin bonkie.main -o ./bonkie
```

## Usage

### CLI

```sh
# Recursive chunking with any HuggingFace tokenizer.json (auto-detects BPE or SentencePiece)
./bonkie -c recursive -t auto -v tokenizer.json -s 512 -f document.txt --json

# Token chunking with overlap using OpenAI cl100k / o200k .tiktoken
./bonkie -c token -t o200k -v o200k_base.tiktoken -s 256 -o 32 -f document.txt --json

# Sentence chunking with built-in word counter
./bonkie -c sentence -t words -s 120 -f document.txt --json

# Custom delimiter tokenizer
printf "alpha,beta,gamma,delta" | ./bonkie -c recursive -t "delim:," -s 2 --json

# Parallel encode & decode roundtrip via bigatoken (optional -m <MB> cache cap)
printf "Hello, bonkie!" | ./bonkie -t auto -v tokenizer.json -e -j | ./bonkie -t auto -v tokenizer.json -d
```

### Library

```blood
// Recursive chunking with any HuggingFace tokenizer.json (BPE or SentencePiece)
let tok = bonkie.Tokenizer.from_hf_json_auto(json_str)?
let chunks = bonkie.RecursiveChunker.new(move tok)
    .with_chunk_size(512)
    .chunk(text)?

// Token chunking with fractional overlap using OpenAI o200k .tiktoken
let tik = bonkie.Tokenizer.from_tiktoken(tiktoken_str, .O200k)?
let windowed = bonkie.TokenChunker.new(move tik)
    .with_chunk_size(256)
    .with_overlap(.Fraction { ratio: 0.25 })
    .chunk(text)?

// Sentence chunking with built-in word or character counting
let sents = bonkie.SentenceChunker.new(bonkie.Tokenizer.words())
    .with_chunk_size(128)
    .chunk(text)?
```

### Verification

```sh
blood check
blood test
blood test -k property --seeds 0:50
blood lint
```

## Acknowledgements

- **[Chonkie v2](https://github.com/feyninc/chonkie/tree/v2)** — for the clean chunker architecture and the 5 invariants that every chunker here obeys.
- **[Blood](https://blood-lang.org/)** — for making capability-safe native systems programming a joy.
- **[bigatoken](https://github.com/bhavnicksm/bigatoken)** (inspired by [GigaToken](https://github.com/marcelroed/gigatoken)) — for blazing-fast pure-Blood tokenization across every major LLM tokenizer family.

> _"I like them big, I like them bonkie."_
