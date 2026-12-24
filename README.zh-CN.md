# s3

纯 Lin（`[pure]`）S3 / MinIO / R2 兼容对象存储客户端与 AWS SigV4 签名库（零 `curl`、原生 HTTPS）。

## 特性

- **零 FFI、全文件 `<= 520L`**（按语义拆分为 `error` / `s3` / `sigv4` / `presign` / `xml_parse` / `client` / `http_wire` / `object_ops`）。
- **结构化错误（`0.3.0`）**：全部可失败公开 API 返回 `T ! S3Error`（复用 `S3Error`，含 `S3ErrorKind`，实现 `Eq` 与 `ToString`），保留 `statusCode`、`code`、`resource`、`requestId`、`hostId`。
- **SemVer 安全**：依赖已对齐为 `"lin-community/hmac" = ">=0.2.0"`、`"lin-community/tls" = ">=0.3.6"`。

## 安装与验证

```bash
lin add lin-community/s3
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
