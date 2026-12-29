# gzip

[English](README.md) | 简体中文

纯 Lin 实现的 RFC 1951 DEFLATE、RFC 1950 zlib、RFC 1952 gzip 压缩/解压缩及 `std.io` 流式接口库。

## 特性

- **零逃逸裸指针（GC 安全修复）**：`HuffmanDecoder` 已移除退出 `fixed()` 后保留的裸 `*I64` 指针，改为 `fixedKind` 标记 `.rodata` 静态表 + 动态 `List[I64]` 索引，安全兼容未来 moving GC。
- **模块化结构（全文件 `<= 380L`）**：`tables.lin`、`huffman.lin`、`deflate_dec.lin`、`deflate_enc.lin`、`deflate_lz.lin`、`gzip.lin`、`error.lin`、`stream.lin`。
- **结构化错误（`0.3.0` 破坏性升级）**：全部可失败公开函数（`DeflateDecompress*`、`ZlibDecompress*`、`GzipDecompress*`、`GzipReadHeader`、`GzipReader.New`）统一返回 `! GzipError`；`GzipErrorKind` / `GzipError` 均实现 `Eq` 与 `ToString`。`*Checked` 包装继续保留并直接委托 `*WithLimit`。
- **SIMD 匹配优化与 `unsafe` 审计**：LZ77 匹配长度扫描使用 `core.simd.U8x16` + `core.bits.TrailingZeros32` 加速；全部非测试 `unsafe` 均附准确 `// SAFETY:` 注释（0 `SAFE003`）。
- **有界解压与炸弹防御（`DecompressBounded` / `GzipDecompressBounded` / `ZlibDecompressBounded` / `DeflateDecompressBounded` / `GzipDecompressWithMetaBounded` / `GzipDecompressStringBounded` / `GzipDecompressStringWithLimit`）**：解压过程在分配无界内存之前逐块/逐符号拦截超限输出并返回 `.LimitExceeded`，同时保留全部 `*WithLimit` 与 `*Checked` 兼容接口；严格拒绝 `HDIST > 30` 及 `maxBits > 1` 单符号残缺 Huffman 树。
- **热路径零分配与性能打磨**：`BitReader.FillBits` 维持 32 位批量填充并预计算 `HuffmanDecoder.mask`；`BitWriter.WriteBits` 32 位批量落盘；LZ77 token 压缩为紧凑 `U32`（体积缩减 6 倍）并在多块压缩中复用频次与 Huffman 临时缓冲区。
- **双向外部互操作验证**：内置离线测试向量覆盖 Python `gzip`/`zlib` 与 Node.js `zlib`（0B、1B、ASCII、64 KiB 重复零、64 KiB 不可压缩随机数据、155 KiB 多块流与跨编码器多成员 `.gz`）。
- **流式 `std.io` API**：提供 `GzipReader[R]`（实现 `io.Reader`，强制 `maxOutput` 炸弹防御与 CRC32/ISIZE 校验）和 `GzipWriter[W]`（实现 `io.Writer` / `io.Flush`）。
- **SemVer 安全**：依赖已放宽为 `"lin-community/bytes" = ">=0.3.1"`。

## 安装与验证

```bash
lin add lin-community/gzip
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
