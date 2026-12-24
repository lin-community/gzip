# gzip

纯 Lin 实现的 RFC 1951 DEFLATE、RFC 1950 zlib、RFC 1952 gzip 压缩/解压缩及 `std.io` 流式接口库。

## 特性

- **零逃逸裸指针（GC 安全修复）**：`HuffmanDecoder` 已移除退出 `fixed()` 后保留的裸 `*I64` 指针，改为 `fixedKind` 标记 `.rodata` 静态表 + 动态 `List[I64]` 索引，安全兼容未来 moving GC。
- **模块化结构（全文件 `<= 380L`）**：`tables.lin`、`huffman.lin`、`deflate_dec.lin`、`deflate_enc.lin`、`deflate_lz.lin`、`gzip.lin`、`error.lin`、`stream.lin`。
- **结构化错误（增量兼容）**：新增 `GzipErrorKind` / `GzipError` 与 `GzipDecompressChecked` / `DeflateDecompressChecked` / `ZlibDecompressChecked`。
- **流式 `std.io` API**：新增 `GzipReader[R]`（实现 `io.Reader`，强制 `maxOutput` 炸弹防御与 CRC32/ISIZE 校验）和 `GzipWriter[W]`（实现 `io.Writer` / `io.Flush`）。
- **SemVer 安全**：依赖已放宽为 `"lin-community/bytes" = ">=0.3.1"`。

## 安装与验证

```bash
lin add lin-community/gzip
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
