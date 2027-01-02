# gzip

[English](README.md) | 简体中文

纯 Lin 实现的 RFC 1951 DEFLATE、RFC 1950 zlib、RFC 1952 gzip 压缩/解压缩及 `std.io` 流式接口库（适用 [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`，当前版本 `0.3.7`）。

## 特性

- **零逃逸裸指针（GC 安全修复）**：`HuffmanDecoder` 已移除退出 `fixed()` 后保留的裸 `*I64` 指针，改为 `fixedKind` 标记 `.rodata` 静态表 + 动态 `List[I64]` 索引，安全兼容未来 moving GC。
- **模块化结构（全非测试文件 `<= 600L`）**：`tables.lin`、`crc32_tables.lin`、`huffman.lin`、`deflate_dec.lin`、`deflate_dec_fast.lin`、`deflate_enc.lin`、`deflate_lz.lin`、`gzip.lin`、`error.lin`、`stream.lin`。
- **结构化错误**：全部可失败公开函数（`DeflateDecompress*`、`ZlibDecompress*`、`GzipDecompress*`、`GzipReadHeader`、`GzipReader.New`）统一返回 `! GzipError`；`GzipErrorKind` / `GzipError` 均实现 `Eq` 与 `ToString`。`*Checked` 包装继续保留并直接委托 `*WithLimit`。
- **SIMD 匹配优化与 `unsafe` 审计**：LZ77 匹配长度扫描使用 `core.simd.U8x16` + `core.bits.TrailingZeros32` 加速；全部非测试 `unsafe` / `@Unsafe` 均附紧邻 `// SAFETY:` 不变量说明（100% 覆盖）并通过 `--ubsan` 与 `--race` 验证。
- **有界解压与炸弹防御（`DecompressBounded` / `GzipDecompressBounded` / `ZlibDecompressBounded` / `DeflateDecompressBounded` / `GzipDecompressWithMetaBounded` / `GzipDecompressStringBounded` / `GzipDecompressStringWithLimit`）**：解压过程在分配无界内存之前逐块/逐符号拦截超限输出并返回 `.LimitExceeded`，同时保留全部 `*WithLimit` 与 `*Checked` 兼容接口；严格拒绝 `HDIST > 30`、保留块类型、非法 Huffman 树及越界距离码。
- **热路径零分配与性能打磨**：`BitReader.FillBits` 维持 32 位批量填充并预计算 `HuffmanDecoder.mask`；`BitWriter.WriteBits` 32 位批量落盘；LZ77 token 压缩为紧凑 `U32`（体积缩减 6 倍）并在多块压缩中复用频次与 Huffman 临时缓冲区。
- **双向外部互操作验证**：内置离线测试向量覆盖 Python `gzip`/`zlib` 与 Node.js `zlib`（0B、1B、ASCII、64 KiB 重复零、64 KiB 不可压缩随机数据、155 KiB 多块流与跨编码器多成员 `.gz`）。
- **流式 `std.io` API**：提供 `GzipReader[R]`（实现 `io.Reader`，强制 `maxOutput` 炸弹防御与 CRC32/ISIZE 校验）和 `GzipWriter[W]`（实现 `io.Writer` / `io.Flush`）。
- **SemVer 安全**：依赖为 `"lin-community/bytes" = ">=0.3.1"`，`0.3.6 -> 0.3.7` 保持 0 破坏性变更。

## 基准测试（`Lin 0.22.0`，`aarch64-macos`）

在 `Lin 0.22.0`（`aarch64-macos`，`gzip 0.3.7`）下本地运行 `lin bench --opt speed --time 100ms --samples 3 .` 的实测结果：

| 基准项 | 中位数 | 吞吐量 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `crc32_64k` | `61.2 us` | `930.0 MB/s` | `0 B` | `0` |
| `adler32_64k` | `18.4 us` | `3.02 GB/s` | `0 B` | `0` |
| `gzip_compress_64k` | `275.1 us` | `206.7 MB/s` | `181.7 KB` | `29` |
| `deflate_compress_4k` | `56.1 us` | `57.9 MB/s` | `42.5 KB` | `29` |
| `gzip_decompress_64k` | `155.7 us` | `365.4 MB/s` | `165.8 KB` | `12` |
| `deflate_decompress_64k` | `125.9 us` | `451.7 MB/s` | `162.7 KB` | `12` |

## 安装与验证

```toml
[dependencies]
"lin-community/gzip" = "0.3.7"
```

```bash
lin fetch
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache .
lin test --no-cache --opt speed .
lin test --no-cache --race .
lin test --no-cache --ubsan .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
