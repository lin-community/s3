# s3

纯 Lin（`[pure]`）S3 / MinIO / R2 兼容对象存储客户端与 AWS SigV4 签名库（零 `curl`、原生 HTTPS）。

## 特性

- **零 FFI、全文件 `<= 520L`**（按语义拆分为 `s3` / `sigv4` / `presign` / `xml_parse` / `client` / `http_wire` / `object_ops`）。
- **SemVer 安全**：依赖已放宽为 `"lin-community/hmac" = ">=0.1.4"`。

## 安装与验证

```bash
lin add lin-community/s3
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
