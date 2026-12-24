# s3

Pure-Lin S3-compatible object storage client with built-in AWS Signature Version 4 (SigV4) signing, presigned URL generation, and XML response parsing for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Pure Lin with zero external binaries; depends only on the pure-Lin `lin-community/hmac` and `lin-community/tls` packages**: AWS SigV4 signer delegating SHA-256, HMAC-SHA256, and key zeroization to `std.crypto` with stack-allocated `Array[U8, 32]` digests and `Slice[U8]` inputs (`std.crypto` / `std.encoding`, no `List[U8]`/`String` glue on the signing path), RFC 3986 URI/query canonicalizer, UTC calendar formatter, S3 XML parser, and an HTTPS transport backed by `lin-community/tls`.
- **Verified against AWS SigV4 Test Suite**: Exact match on official AWS S3 SigV4 `GET`, `PUT`, `GET Bucket (List Objects)`, `GET Bucket Lifecycle`, and `Presigned GET URL` vectors, including `UNSIGNED-PAYLOAD` and STS `X-Amz-Security-Token` support.
- **Multi-Provider Endpoint Routing**: Supports both **path-style** and **virtual-hosted-style** addressing out of the box (`S3Config.Aws`, `S3Config.Minio`, `S3Config.R2`, `S3Config.AliyunOss`, or custom `S3Config.New`), including bracketed IPv6 endpoints such as `http://[::1]:9000` in path-style mode.
- **Presigned URLs**: `PresignGet`, `PresignPut`, and deterministic `PresignGetAt` / `PresignPutAt` / `PresignUrlAt`.
- **S3 XML Parser**: Parses `ListObjectsV2` (`<ListBucketResult>` with `<Contents>`, `<CommonPrefixes>`, `IsTruncated`, `NextContinuationToken`, and XML entity unescaping) and S3 `<Error>` payloads (`Code`, `Message`, `Resource`, `RequestId`, `HostId`).
- **S3 Client (`@When(BuildTarget.HAS_NET)`)**: `GetObject`, `PutObject`, `HeadObject`, `DeleteObject`, `ListObjectsV2`, `CreateBucket`, `DeleteBucket`, and extensible `DoSignedRequest`. Plain HTTP uses the `std.net` v2 zero-copy write path (`io.WriteAll` over `Slice[U8]` / `tcp.Read`) with IPv4/IPv6 resolution (`net.Resolve` + `ConnectWith`).

## Installation

```toml
[dependencies]
"lin-community/s3" = "0.3.0"
```

```bash
lin fetch
```

## Usage

### Upload, Download, List, and Presign Objects (MinIO / AWS S3 / R2 / OSS)

```lin
import s3

pub fun Main() -> I64 {
	// Works with AWS S3, MinIO, Cloudflare R2, or Aliyun OSS:
	let cfg = s3.S3Config.Minio("http://127.0.0.1:9000", "minioadmin", "minioadmin")
	let client = s3.S3Client.New(cfg)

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

## Transport, TLS, and Response Limits

- **HTTPS over pure-Lin TLS**: `https://` requests (AWS S3, Cloudflare R2, Aliyun OSS, and other TLS endpoints) are sent through the pure-Lin `lin-community/tls` HTTP/1.1 client using TLS 1.3, with no external binary or subprocess. Plain `http://` endpoints use the built-in `std.net` v2 client (`net.Resolve` + `ConnectWith` with connect timeout/`TCP_NODELAY`, `io.WriteAll` over `Slice[U8]`, `tcp.Read` append buffers, IPv4/IPv6) with optional keep-alive connection pooling.
- **Certificate verification and custom CAs**: server certificates and hostnames are verified by default. Provide a PEM-encoded custom root CA bundle with `S3Config.WithRootCaPem(pem)` or `S3Client.WithRootCaPem(pem)`; invalid or untrusted certificates are rejected.
- **Timeouts**: configure socket and TLS read/write timeouts per client with `S3Client.WithTimeoutMs(timeoutMs)` (default 15000 ms).
- **Bounded responses**: both HTTP and HTTPS transports enforce a 64 KiB response header limit and a 64 MiB response body limit with bounded reads; oversized, malformed, or truncated responses return a structured `S3Error` (`S3ErrorKind`).
- **Structured errors (`0.3.0`)**: all fallible public APIs return `T ! S3Error` where `S3Error` carries `kind: S3ErrorKind` (`InvalidInput`, `InvalidConfig`, `Protocol`, `Parse`, `LimitExceeded`, `Timeout`, `Io`, `Tls`, `Service`, `Internal`), `message`, and (for S3 HTTP/XML `<Error>` responses) `statusCode`, `code`, `resource`, `requestId`, and `hostId`. Both `S3ErrorKind` and `S3Error` implement `Eq` and `ToString`.

## Known Limitations

- **HTTP/1.1 only**: both transports speak HTTP/1.1; HTTP/2 and HTTP/3 are not supported.
- **HTTPS connections are per-request**: keep-alive connection pooling applies only to plain `http://` endpoints; each `https://` request opens a fresh TLS connection.
- **TLS 1.3 only**: HTTPS relies on the `lin-community/tls` implementation, which negotiates TLS 1.3 and ALPN `http/1.1`.
- **IPv6 literals require path-style**: bracketed IPv6 endpoints (`http://[::1]:9000`) must use path-style addressing (`S3Config.Minio` or `WithPathStyle(true)`); virtual-hosted-style `bucket.[::1]` is rejected.

## License

Apache-2.0
