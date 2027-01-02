[English](README.md) | 简体中文

# s3

面向 [Lin](https://github.com/linlang-dev/lin) 编程语言的纯 Lin S3 兼容对象存储客户端，内置 AWS Signature Version 4（SigV4）签名、流式分片上传、Object Lock WORM 响应头、预签名 URL 生成、XML 响应解析与 HTTP/HTTPS 长连接池（支持 AWS S3、MinIO、Cloudflare R2、阿里云 OSS）。

## 环境要求

- Lin `>= 0.22.0`
- 纯 Lin 依赖：`"lin-community/tls" = ">=0.5.0"`（SHA-256 / HMAC-SHA256 直接委托标准库 `std.crypto`）

## 核心特性

- **100% 纯 Lin（`[pure]`）、零外部二进制**：AWS SigV4 签名器直接复用 `std.crypto` 的 SHA-256、HMAC-SHA256 与密钥清零能力（栈分配 `Array[U8, 32]` 摘要与 `Slice[U8]` 输入），内置 RFC 3986 URI/查询规范化、UTC 时间格式化、S3 XML 解析器以及基于 `lin-community/tls` 的原生 HTTPS 传输层。
- **通过官方 AWS SigV4 测试向量校验**：与 AWS S3 SigV4 `GET`、`PUT`、`GET Bucket`、`GET Bucket Lifecycle` 及 `Presigned GET URL` 测试向量完全一致，支持 `UNSIGNED-PAYLOAD` 与 STS `X-Amz-Security-Token`。
- **流式分片上传（Multipart Upload）**：
  - 底层接口：`CreateMultipartUpload`、`CreateMultipartUploadWithObjectLock`、`UploadPart`、`CompleteMultipartUpload`、`AbortMultipartUpload`
  - 高层流式助手：`MultipartUploader`（`Start`、`UploadId`、`WriteChunk`、`Finish`、`Abort`，默认分片大小 `DEFAULT_MULTIPART_PART_SIZE = 5242880` / 5 MiB）
  - 纯 XML 编解码：`ParseInitiateMultipartUploadXml`、`BuildCompleteMultipartUploadXml`、`ParseCompleteMultipartUploadXml`
- **Object Lock（WORM）合规锁**：
  - 提供 `ObjectLockMode`（`Governance`、`Compliance`）、`ObjectLockConfig`（`mode`、`retainUntilDate`、`legalHold`）、`ValidateObjectLockConfig` 与 `ApplyObjectLockHeaders`
  - 支持 `PutObjectWithObjectLock`、`PutObjectBytesWithObjectLock` 与 `CreateMultipartUploadWithObjectLock`
- **多厂商端点路由**：开箱支持 **path-style** 与 **virtual-hosted-style** 寻址（`S3Config.Aws`、`S3Config.Minio`、`S3Config.R2`、`S3Config.AliyunOss` 或自定义 `S3Config.New`），path-style 下支持 IPv6 地址如 `http://[::1]:9000`。
- **预签名 URL**：`PresignGet`、`PresignPut` 及确定性 `PresignGetAt` / `PresignPutAt` / `PresignUrlAt`。
- **S3 XML 解析器**：解析 `ListObjectsV2`（`<ListBucketResult>`、`<Contents>`、`<CommonPrefixes>`、`IsTruncated`、`NextContinuationToken` 与 XML 实体反转义）及 S3 `<Error>` 载荷。
- **HTTP/HTTPS Keep-Alive 连接池（`@When(BuildTarget.HAS_NET)`）**：提供 `GetObject`、`GetObjectBytes`、`PutObject`、`PutObjectBytes`、`HeadObject`、`DeleteObject`、`ListObjectsV2`、`CreateBucket`、`DeleteBucket` 与可扩展的 `DoSignedRequest`。明文 `http://` TCP 与 `https://` TLS 1.3 连接均支持复用（`WithKeepAlive`、`IdleConnCount`、`Close`）。

## 安装

```toml
[dependencies]
"lin-community/s3" = "0.3.6"
```

```bash
lin fetch
```

## 快速开始

### 上传、下载、列举与预签名（MinIO / AWS S3 / R2 / OSS）

```lin
import s3

pub fun Main() -> I64 {
	let cfg = s3.S3Config.Minio("http://127.0.0.1:9000", "minioadmin", "minioadmin")
	let client = s3.S3Client.New(cfg)
	defer { client.Close() }

	if let .Err(e) = client.CreateBucket("demo") {
		Println("create bucket: " + e.ToString())
	}

	if let .Ok(put) = client.PutObject("demo", "hello.txt", "Hello from Lin!", "text/plain") {
		Println("uploaded ETag=" + put.etag)
	}

	if let .Ok(obj) = client.GetObject("demo", "hello.txt") {
		Println("downloaded: " + obj.body)
	}

	if let .Ok(list) = client.ListObjectsV2("demo", "", "/", 100, "") {
		for item in list.contents {
			Println(item.key + " (" + item.size.ToString() + " bytes)")
		}
	}

	if let .Ok(url) = client.PresignGet("demo", "hello.txt", 3600) {
		Println("presigned GET URL: " + url)
	}
	0
}
```

### 流式分片上传与 Object Lock

```lin
import s3

pub fun UploadLarge(client: s3.S3Client, chunk: Slice[U8]) -> s3.CompleteMultipartUploadOutput ! s3.S3Error {
	var uploader = try s3.MultipartUploader.Start(client, "demo", "archive.bin", "application/octet-stream", s3.DEFAULT_MULTIPART_PART_SIZE)
	try uploader.WriteChunk(chunk)
	uploader.Finish()
}

pub fun PutImmutable(client: s3.S3Client) -> s3.PutObjectOutput ! s3.S3Error {
	let lock = s3.ObjectLockConfig{
		mode: .Compliance
		retainUntilDate: "2027-01-01T00:00:00Z"
		legalHold: .Some(true)
	}
	client.PutObjectWithObjectLock("demo", "audit.log", "immutable record", "text/plain", lock)
}
```

## 传输、TLS 与响应上限

- **HTTP/1.1 与 HTTPS TLS 1.3 长连接复用**：`https://` 请求通过纯 Lin `lin-community/tls >=0.5.0`（TLS 1.3、ALPN `http/1.1`）发起，零外部二进制依赖。TCP 与 TLS 空闲连接默认开启 keep-alive 池化复用（`WithKeepAlive(true)`），可通过 `IdleConnCount()` 查看并通过 `Close()` 释放。
- **证书校验与自定义 CA**：默认严格校验服务端证书链与主机名；可通过 `S3Config.WithRootCaPem(pem)` 或 `S3Client.WithRootCaPem(pem)` 指定自定义根 CA PEM。
- **超时与响应限制**：通过 `WithTimeoutMs` 配置读写超时（默认 15000 ms）；响应头上限 64 KiB、响应体上限 64 MiB，超限或截断返回结构化 `S3Error`。
- **结构化错误**：全部公开可失败 API 返回 `T ! S3Error`，携带 `kind: S3ErrorKind`（`InvalidInput`、`InvalidConfig`、`Protocol`、`Parse`、`LimitExceeded`、`Timeout`、`Io`、`Tls`、`Service`、`Internal`）、`message` 及 S3 XML 错误字段（`statusCode`、`code`、`resource`、`requestId`、`hostId`），均实现 `Eq` 与 `ToString`。

## 性能基准

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0`，`lin bench --opt speed --time 100ms --samples 3 .`）实测结果：

| 基准项 | 中位数 | 均值 | 吞吐 | B / op | Allocs / op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchValidateBucketName` | `77.5 ns` | `76.0 ns` | `-` | `0 B` | `0` |
| `BenchS3UriEncodeAndQueryCanonical` | `915.0 ns` | `917.6 ns` | `-` | `175 B` | `3` |
| `BenchS3ResolveTargetAndCanonicalUri` | `1.5 us` | `1.5 us` | `-` | `225 B` | `5` |
| `BenchS3PlainRequestWireHeadBuild` | `1.6 us` | `1.6 us` | `-` | `849 B` | `3` |
| `BenchS3PresignGetUrl` | `7.1 us` | `8.1 us` | `-` | `583 B` | `5` |
| `BenchSignRequestV4` | `9.8 us` | `10.8 us` | `-` | `1.9 KB` | `14` |
| `BenchS3SigV4Sign` | `18.0 us` | `18.1 us` | `-` | `2.1 KB` | `14` |
| `BenchParseListObjectsV2Xml` | `29.5 us` | `34.5 us` | `119.0 MB/s` | `2.0 KB` | `24` |
| `BenchS3LargeObjectChunkedDecode1MB` | `88.2 us` | `95.4 us` | `11.07 GB/s` | `1.0 MB` | `2` |
| `BenchS3ListObjectsV2Xml200` | `231.3 us` | `225.9 us` | `176.2 MB/s` | `23.9 KB` | `212` |
| `BenchS3LargeObjectPayloadHash1MB` | `318.0 us` | `323.9 us` | `3.07 GB/s` | `0 B` | `0` |

## 并发压测与故障注入验证

在 `aarch64-macos`（`Lin 0.22.0 --opt speed`）上通过独立 `62.04s`（实际墙钟 `62.37s`）8 并发工作线程压测与故障注入验证（`6` 个高频 CPU 编解码/签名/预签名/XML 线程 + `2` 个本地回环 Keep-Alive Mock S3 HTTP/分片上传线程）：

- **总吞吐**：完成 `8,315,852` 次操作（`134,040 ops/s`，处理 `6.02 GiB` / `99.40 MB/s`），涵盖 `1,140,544` 次 SigV4 签名、`1,140,544` 次预签名 URL、`3,421,632` 次 XML 解析/构建，以及跨 `175` 条复用 Keep-Alive 连接的 `36,484` 次回环 S3 HTTP 请求（`2,606` 次完整分片上传 + `2,606` 次中止清理）。
- **故障注入**：`2,576,648 / 2,576,648` 次注入故障全部精确拦截或恢复，未出现任何意外错误（覆盖 XML 炸弹/DOCTYPE/ENTITY、嵌套深度 `> 64`、截断 XML、CRLF 头注入、篡改/缺失分片 ETag 与 `400 InvalidPart`、`403 RequestTimeTooSkewed`、`503 SlowDown`）。
- **内存与稳定性**：峰值 RSS `49.08 MiB`（`51,462,144 B`），`0` 缺页异常、`0` Swap，`Close()` 后连接池 `IdleConnCount() == 0`。
- **范围说明**：本验证基于本地 `aarch64-macos` 的 `>= 60s` 并发压测与 `--race` 测试，未执行 24 小时 `x86_64-linux` 浸泡测试。

## 已知限制（Known Limitations）

- **仅支持 HTTP/1.1**：暂不支持 HTTP/2 与 HTTP/3。
- **仅支持 TLS 1.3**：HTTPS 依赖 `lin-community/tls` 协商 TLS 1.3 与 ALPN `http/1.1`。
- **IPv6 字面量需启用 path-style**：如 `http://[::1]:9000` 须使用 `S3Config.Minio` 或 `WithPathStyle(true)`。

## 本地验证

```bash
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
