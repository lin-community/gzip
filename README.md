# gzip

English | [简体中文](README.zh-CN.md)

Pure-Lin RFC 1951 DEFLATE, RFC 1950 `zlib`, and RFC 1952 `gzip` compression and decompression library for the [Lin](https://github.com/linlang-dev/lin) programming language (`>= 0.22.0`).

## Features

- **零第三方依赖；纯 Lin，仅依赖 lin-community 纯 Lin 包（lin-community/bytes）**: All RFC 1951/1950/1952 codec logic is implemented in pure Lin with no `std.ffi` / `@Extern` / `@Link`; raw byte/string/equality helpers reuse the published pure-Lin `lin-community/bytes` 0.3.1 package, and header/trailer endian reads use `core.bits.ReadU32LE`.
- **Zero-Allocation Checksum Kernels (`List[U8]`)**: `@NoGC` slicing-by-8 IEEE 802.3 `Crc32` / `Crc32Bytes` / `Crc32Range(data, start, endExclusive)` (8 static `.rodata` lookup tables) and `@NoGC` RFC 1950 `Adler32` / `Adler32Bytes` (modulo `65521`) operating directly on raw `List[U8]` bytes (`0x00..0xFF` safe, zero heap allocation).
- **Static `.rodata` Huffman & Length/Distance Tables**: All RFC 1951 length/distance/base-extra tables, fixed canonical codes, and fixed Huffman decode tables live in read-only static tables with `@NoGC` bit/CRC/Adler hot kernels; dynamic code-length arrays use stack `Array[I64, N]` scratch space and streaming buffers reuse capacity via `Clear`/raw-pointer appends.
- **RFC 1951 DEFLATE Decompressor (`DeflateDecompress`)**: LSB-first bit reader supporting all three block types (`BTYPE=00` stored blocks with `LEN`/`NLEN` one's-complement verification, `BTYPE=01` fixed Huffman codes, and `BTYPE=10` dynamic Huffman codes with RLE `16`/`17`/`18` and canonical table decoding), 32 KiB sliding window, overlapping RLE back-references (`dist < len`), and strict malformed-bitstream rejection.
- **RFC 1951 DEFLATE Compressor (`DeflateCompress`, `DeflateCompressLevel`)**: Level `0` stored-block emitter (`<= 65535` bytes/block) and levels `1..9` hash-chain LZ77 match finder (`3..258` length, `1..32768` distance, lazy matching) with optimal per-block Stored / Fixed Huffman / length-limited Dynamic Huffman selection interoperable with C `zlib` and `gunzip`.
- **RFC 1950 `zlib` Wrapper (`ZlibCompress`, `ZlibDecompress`)**: `CMF`/`FLG` modulo-31 header check, `CM=8` & `CINFO<=7` validation, `FDICT` rejection, and big-endian Adler-32 verification.
- **RFC 1952 `gzip` Wrapper (`GzipCompress`, `GzipCompressWithMeta`, `GzipDecompress`, `GzipDecompressWithMeta`, `GzipReadHeader`)**: Full support for `GzipMetadata` (`mtime`, `filename`, `comment`, `os`), `FTEXT`/`FHCRC`/`FEXTRA`/`FNAME`/`FCOMMENT` header flags, concatenated multi-member `.gz` streams (RFC 1952 §2.2), little-endian CRC-32 and `ISIZE` (`mod 2^32`) verification, plus `GzipCompressString` and `GzipDecompressString` helpers.
- **Structured Error Model (`GzipError` / `GzipErrorKind`)**: Starting in `0.3.0`, all fallible public APIs (`DeflateDecompress*`, `ZlibDecompress*`, `GzipDecompress*`, `GzipReadHeader`, `GzipReader.New`) return `! GzipError` with `GzipErrorKind` (`.Truncated`, `.InvalidHeader`, `.InvalidChecksum`, `.InvalidStream`, `.LimitExceeded`, `.Io`), implementing `Eq` and `ToString`.
- **SIMD Match-Length Scanning & Audited `unsafe`**: LZ77 match scanning uses portable `core.simd.U8x16` vector compares with `core.bits.TrailingZeros32` (falling back cleanly on scalar tails), and every non-test `unsafe` site is documented with a `// SAFETY:` invariant comment (zero escaping raw pointers).
- **Bounded Decompression (`DecompressBounded`, `GzipDecompressBounded`, `GzipDecompressWithMetaBounded`, `GzipDecompressStringBounded`, `ZlibDecompressBounded`, `DeflateDecompressBounded`, plus `*WithLimit` / `*Checked`)**: Caller-specified byte caps enforced incrementally during inflation (stored blocks, literals, and LZ77 matches) so decompression bombs fail closed BEFORE allocating unbounded memory with `.LimitExceeded` (`"gzip: decompressed output exceeds configured limit"`). Exact-limit outputs succeed; negative limits are rejected. `DeflateDecompress`, `ZlibDecompress`, `GzipDecompress`, `GzipDecompressWithMeta`, and `GzipDecompressString` enforce `DEFAULT_MAX_OUTPUT_BYTES` (256 MiB) by default; use `*Bounded` / `*WithLimit` when an explicit cap is needed.
- **Bidirectional Cross-Implementation Interop**: Verified offline against both Python `gzip`/`zlib` and Node.js `zlib` across empty, 1B, ASCII, 64 KiB repetitive/bomb, 64 KiB incompressible PRNG, 155 KiB multi-block, and concatenated multi-member gzip streams.

## Installation

```toml
[dependencies]
"lin-community/gzip" = "0.3.7"
```

```bash
lin fetch
```

## Benchmarks (`Lin 0.22.0`, `aarch64-macos`)

Measured locally with `lin bench --opt speed --time 100ms --samples 3 .` on `Lin 0.22.0` (`aarch64-macos`, `gzip 0.3.7`):

| Benchmark | Median | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `crc32_64k` | `61.2 us` | `930.0 MB/s` | `0 B` | `0` |
| `adler32_64k` | `18.4 us` | `3.02 GB/s` | `0 B` | `0` |
| `gzip_compress_64k` | `275.1 us` | `206.7 MB/s` | `181.7 KB` | `29` |
| `deflate_compress_4k` | `56.1 us` | `57.9 MB/s` | `42.5 KB` | `29` |
| `gzip_decompress_64k` | `155.7 us` | `365.4 MB/s` | `165.8 KB` | `12` |
| `deflate_decompress_64k` | `125.9 us` | `451.7 MB/s` | `162.7 KB` | `12` |

## Verification

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
```

## Usage

```lin
import gzip

pub fun Main() -> I64 {
	// 1. Compress and decompress a UTF-8 string as an RFC 1952 .gz stream
	let gzBytes = gzip.GzipCompressString("Hello from pure-Lin RFC 1952 gzip!\n")
	let text = match gzip.GzipDecompressString(gzBytes) {
		.Ok(s) => s
		.Err(_) => return 1
	}
	Print(text)

	// 2. Binary payload with RFC 1952 header metadata (FNAME, FCOMMENT, MTIME, OS)
	let raw: List[U8] = [0x00 as U8, 0x89 as U8, 0x50 as U8, 0x4E as U8, 0x47 as U8, 0xFF as U8]
	let meta = gzip.GzipMetadata{
		mtime: 1700000000 as U32
		filename: "header.bin"
		comment: "PNG magic bytes"
		os: 3 as U8
	}
	let gzWithMeta = gzip.GzipCompressWithMeta(raw, meta)
	match gzip.GzipDecompressWithMeta(gzWithMeta) {
		.Ok(res) => {
			Println("Decoded ${res.1.filename} (${res.0.Len()} bytes, CRC32=${gzip.Crc32(res.0)})")
		}
		.Err(_) => return 1
	}

	// 3. Raw RFC 1951 DEFLATE and RFC 1950 zlib round-trips
	let zStream = gzip.ZlibCompress(raw)
	if let .Err(_) = gzip.ZlibDecompress(zStream) {
		return 1
	}
	let defStream = gzip.DeflateCompressLevel(raw, 6)
	if let .Err(_) = gzip.DeflateDecompress(defStream) {
		return 1
	}

	// 4. Bounded decoding rejects oversized output (e.g. decompression bombs) before allocating
	let bounded = match gzip.DecompressBounded(gzBytes, 65536) {
		.Ok(b) => b
		.Err(_) => return 1
	}
	Println("Decoded ${bounded.Len()} bytes with limit")
	0
}
```

## License

Apache-2.0
