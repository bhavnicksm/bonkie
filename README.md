<div align="center">

<img src="./assets/bonkie-logo.png" alt="bonkie" width="460">

_A tiny, fast, and correct text chunker — Chonkie v2.0 in [Blood](https://blood-lang.org/), powered by [bigatoken](https://github.com/bhavnicksm/bigatoken)_

</div>

## Chunkers

| Chunker | Description |
| --- | --- |
| `RecursiveChunker` | Splits text hierarchically across ordered delimiter levels (`\n\n`, sentences, punctuation, spaces), merges neighbors up to `chunk_size`, and falls back to UTF-8 character cuts. |
| `TokenChunker` | Splits text into fixed-size token windows with optional `Overlap.Tokens` or `Overlap.Fraction` using galloping + binary search. |
| `SentenceChunker` | Splits text on sentence boundaries and groups sentences up to `chunk_size`, falling back to character cuts for oversized sentences. |

## Universal Tokenizer

`bonkie` supports any tokenization strategy through a single `Tokenizer` abstraction backed by [`bigatoken`](https://github.com/bhavnicksm/bigatoken) (`v0.1.1`):

- **HuggingFace `tokenizer.json` (`auto` detection)** — automatically detects pretokenizer scheme, explicit `model.merges` rank ordering, `ignore_merges`, `added_tokens` flags (`lstrip`, `rstrip`, `single_word`, `special`), NFC normalization, and SentencePiece BPE (`byte_fallback` `<0xHH>` + Metaspace `▁`).
- **`.tiktoken` vocab files** — loads OpenAI `<base64> <rank>` files for `gpt2` (`r50k_base`/`p50k_base`), `cl100k` (`cl100k_base`), and `o200k` (`o200k_base`).
- **All 11 `bigatoken` schemes**: `gpt2` (r50k/p50k/ModernBERT), `gpt4` (`cl100k`/Llama 3/Phi-4), `qwen2` (Qwen 2.5/Qwen 3), `qwen35` (Qwen 3.5), `olmo3` (OLMo 2/3/Dolma2), `deepseek_v3` (DeepSeek V3/R1), `o200k` (GPT-4o/Llama 4/GLM-4/5), `nemotron`, `nemotron_right_aligned`, `kimi` (Kimi K2), and `sentencepiece` (Llama 2/Mistral/Gemma).
- **Built-in lightweight tokenizers**: `chars` (Unicode scalar values), `words` (word/whitespace/punctuation spans), `bytes` (UTF-8 byte budget), `delim:<sep>` (custom delimiter splitting), and a starter `gpt2` vocab with zero external files.

## Guarantees

Every chunker is verified against Chonkie v2's 5 invariants (via matrix tests and Blood's seeded property-based tests):

1. **Reconstruction**: with zero overlap, concatenating chunk texts reproduces the exact input (including `\r\n` and multilingual UTF-8).
2. **Offsets**: `source[chunk.start..chunk.end] == chunk.text` for every chunk.
3. **Token counts**: `chunk.token_count` matches the tokenizer and never exceeds `chunk_size` (except an indivisible single codepoint).
4. **Reproducibility**: identical input always produces identical chunks.
5. **No mangling**: no dropped whitespace or delimiters, and every chunk boundary is a valid UTF-8 character boundary.

End-to-end check on War and Peace (3.36 MB) with full GPT-2 50,257-token vocab: **1,831** lossless 512-token recursive chunks in **293.6 ms** (including vocab load and JSON output).

## Quickstart

Requires [Blood](https://github.com/anomalyco/blood) (`v0.0.19`) and Clang 16+.

```sh
blood pkg lock
blood check
blood test
blood test -k property --seeds 0:50
blood lint
blood build --opt 3 --lto thin bonkie.main -o ./bonkie
```

### CLI

```sh
# Recursive chunking with any HuggingFace tokenizer.json (auto-detects BPE or SentencePiece)
./bonkie -c recursive -t auto -v tokenizer.json -s 512 -f document.txt --json

# Token chunking with overlap using OpenAI cl100k / o200k .tiktoken
./bonkie -c token -t o200k -v o200k_base.tiktoken -s 256 -o 32 -f document.txt --json

# Built-in lightweight tokenizers: chars, words, bytes, delim:<sep>, starter gpt2
printf "a,b,c,d,e" | ./bonkie -c recursive -t "delim:," -s 2 --json
printf "First paragraph.\n\nSecond paragraph." | ./bonkie -c recursive -t gpt2 -s 8 --json

# Parallel encode & decode roundtrip through bigatoken (optional -m <MB> cache cap)
printf "Hello, bonkie!" | ./bonkie -t auto -v tokenizer.json -e -j | ./bonkie -t auto -v tokenizer.json -d
```

### Library

```blood
// Any HuggingFace tokenizer.json (ByteLevel BPE or SentencePiece) with auto-detection
let tok = Tokenizer.from_hf_json_auto(json_str)?
let chunks = RecursiveChunker.new(move tok).with_chunk_size(512).chunk(text)?

// Any .tiktoken file with explicit scheme (or built-in chars / words / bytes / delimiter / gpt2)
let tik = Tokenizer.from_tiktoken(tiktoken_str, .O200k)?
let windowed = TokenChunker.new(move tik)
    .with_chunk_size(256)
    .with_overlap(.Fraction { ratio: 0.25 })
    .chunk(text)?
```
