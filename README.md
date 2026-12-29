English | [简体中文](README.zh-CN.md)

# s3

Pure-Lin S3-compatible object storage client with built-in AWS Signature Version 4 (SigV4) signing, streaming multipart uploads, Object Lock WORM headers, presigned URL generation, XML response parsing, and HTTP/HTTPS keep-alive connection pooling for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Requirements

- Lin `>= 0.22.0`
- Pure-Lin dependency: `"lin-community/tls" = ">=0.5.0"` (SHA-256 / HMAC-SHA256 delegated directly to `std.crypto`)

## Features

- **100% Pure Lin (`[pure]`) with Zero External Binaries**: AWS SigV4 signer delegates SHA-256, HMAC-SHA256, and key zeroization directly to `std.crypto` with stack-allocated `Array[U8, 32]` digests and `Slice[U8]` inputs, paired with an RFC 3986 URI/query canonicalizer, UTC calendar formatter, S3 XML parser, and pure-Lin `lin-community/tls` HTTPS transport.
- **Verified against AWS SigV4 Test Suite**: Exact match on official AWS S3 SigV4 `GET`, `PUT`, `GET Bucket (List Objects)`, `GET Bucket Lifecycle`, and `Presigned GET URL` vectors, including `UNSIGNED-PAYLOAD` and STS `X-Amz-Security-Token` support.
- **Streaming Multipart Uploads**:
  - Low-level RPCs: `CreateMultipartUpload`, `CreateMultipartUploadWithObjectLock`, `UploadPart`, `CompleteMultipartUpload`, `AbortMultipartUpload`
  - High-level streaming helper: `MultipartUploader` (`Start`, `UploadId`, `WriteChunk`, `Finish`, `Abort`, `DEFAULT_MULTIPART_PART_SIZE = 5242880` / 5 MiB)
  - Pure XML codecs: `ParseInitiateMultipartUploadXml`, `BuildCompleteMultipartUploadXml`, `ParseCompleteMultipartUploadXml`
- **Object Lock (WORM) Support**:
  - `ObjectLockMode` (`Governance`, `Compliance`), `ObjectLockConfig` (`mode`, `retainUntilDate`, `legalHold`), `ValidateObjectLockConfig`, and `ApplyObjectLockHeaders`
  - `PutObjectWithObjectLock`, `PutObjectBytesWithObjectLock`, and `CreateMultipartUploadWithObjectLock`
- **Multi-Provider Endpoint Routing**: Supports both **path-style** and **virtual-hosted-style** addressing (`S3Config.Aws`, `S3Config.Minio`, `S3Config.R2`, `S3Config.AliyunOss`, or custom `S3Config.New`), including bracketed IPv6 endpoints such as `http://[::1]:9000` in path-style mode.
- **Presigned URLs**: `PresignGet`, `PresignPut`, and deterministic `PresignGetAt` / `PresignPutAt` / `PresignUrlAt`.
- **S3 XML Parser**: Parses `ListObjectsV2` (`<ListBucketResult>` with `<Contents>`, `<CommonPrefixes>`, `IsTruncated`, `NextContinuationToken`, and XML entity unescaping) and S3 `<Error>` payloads (`Code`, `Message`, `Resource`, `RequestId`, `HostId`).
- **HTTP/HTTPS Keep-Alive Pooling (`@When(BuildTarget.HAS_NET)`)**: `GetObject`, `GetObjectBytes`, `PutObject`, `PutObjectBytes`, `HeadObject`, `DeleteObject`, `ListObjectsV2`, `CreateBucket`, `DeleteBucket`, and extensible `DoSignedRequest`. Both plain `http://` TCP and `https://` TLS 1.3 connections support keep-alive pooling (`WithKeepAlive`, `IdleConnCount`, `Close`).

## Installation

```toml
[dependencies]
"lin-community/s3" = "0.3.3"
```

```bash
lin fetch
```

## Usage

### Upload, Download, List, and Presign Objects (MinIO / AWS S3 / R2 / OSS)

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

### Streaming Multipart Upload & Object Lock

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

## Transport, TLS, and Response Limits

- **HTTP/1.1 & HTTPS TLS 1.3 keep-alive**: `https://` requests use pure-Lin `lin-community/tls >=0.5.0` (TLS 1.3, ALPN `http/1.1`) with zero external binaries. Both TCP and TLS idle connections are pooled when keep-alive is enabled (`WithKeepAlive(true)`, default on); inspect with `IdleConnCount()` and release with `Close()`.
- **Certificate verification and custom CAs**: Server certificates and hostnames are verified by default. Provide a PEM-encoded custom root CA bundle with `S3Config.WithRootCaPem(pem)` or `S3Client.WithRootCaPem(pem)`; invalid or untrusted certificates are rejected.
- **Timeouts**: Configure socket and TLS read/write timeouts per client with `S3Client.WithTimeoutMs(timeoutMs)` (default 15000 ms).
- **Bounded responses**: Both HTTP and HTTPS transports enforce a 64 KiB response header limit and a 64 MiB response body limit with bounded reads; oversized, malformed, or truncated responses return a structured `S3Error`.
- **Structured errors**: All fallible public APIs return `T ! S3Error` carrying `kind: S3ErrorKind` (`InvalidInput`, `InvalidConfig`, `Protocol`, `Parse`, `LimitExceeded`, `Timeout`, `Io`, `Tls`, `Service`, `Internal`), `message`, and (for S3 HTTP/XML `<Error>` responses) `statusCode`, `code`, `resource`, `requestId`, and `hostId`. Both `S3ErrorKind` and `S3Error` implement `Eq` and `ToString`.

## Performance

Measured on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`, `lin bench . --samples 5 --time 200ms`):

| Benchmark | `0.3.2` Baseline | `0.3.3` Optimized | Speedup | Allocs / op |
| --- | ---: | ---: | ---: | ---: |
| `BenchS3PlainRequestWireHeadBuild` | `3.7 us` | `1.1 us` | **3.36x** | `16 -> 3` |
| `BenchS3ListObjectsV2Xml200` | `637.2 us` (`64.0 MB/s`) | `196.4 us` (`207.6 MB/s`) | **3.24x** | `611 -> 200` |
| `BenchParseListObjectsV2Xml` | `58.6 us` (`59.9 MB/s`) | `18.4 us` (`190.6 MB/s`) | **3.18x** | `48 -> 24` |
| `BenchS3UriEncodeAndQueryCanonical` | `3.4 us` | `1.4 us` | **2.43x** | `16 -> 8` |
| `BenchS3SigV4Sign` | `14.6 us` | `7.7 us` | **1.90x** | `55 -> 20` |
| `BenchValidateBucketName` | `73.8 ns` | `40.9 ns` | **1.80x** | `0 -> 0` |
| `BenchSignRequestV4` | `12.8 us` | `7.2 us` | **1.78x** | `52 -> 19` |
| `BenchS3PresignGetUrl` | `11.7 us` | `7.0 us` | **1.67x** | `52 -> 18` |
| `BenchS3LargeObjectChunkedDecode1MB` | `79.1 us` (`12.35 GB/s`) | `48.0 us` (`20.33 GB/s`) | **1.65x** | `23 -> 2` |
| `BenchS3ResolveTargetAndCanonicalUri` | `1.8 us` | `1.1 us` | **1.64x** | `13 -> 5` |

## Known Limitations

- **HTTP/1.1 only**: Both transports speak HTTP/1.1; HTTP/2 and HTTP/3 are not supported.
- **TLS 1.3 only**: HTTPS relies on `lin-community/tls`, which negotiates TLS 1.3 and ALPN `http/1.1`.
- **IPv6 literals require path-style**: Bracketed IPv6 endpoints (`http://[::1]:9000`) must use path-style addressing (`S3Config.Minio` or `WithPathStyle(true)`); virtual-hosted-style `bucket.[::1]` is rejected.

## License

Apache-2.0
