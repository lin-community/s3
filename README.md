# s3

Pure-Lin S3-compatible object storage client with built-in AWS Signature Version 4 (SigV4) signing, presigned URL generation, and XML response parsing for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **Zero third-party dependencies; pure Lin, depending only on the pure-Lin `lin-community/hmac` package**: AWS SigV4 signer (HMAC-SHA256/SHA-256/hex helpers via `lin-community/hmac`), RFC 3986 URI/query canonicalizer, UTC calendar formatter, and S3 XML parser.
- **Verified against AWS SigV4 Test Suite**: Exact match on official AWS S3 SigV4 `GET`, `PUT`, `GET Bucket (List Objects)`, `GET Bucket Lifecycle`, and `Presigned GET URL` vectors, including `UNSIGNED-PAYLOAD` and STS `X-Amz-Security-Token` support.
- **Multi-Provider Endpoint Routing**: Supports both **path-style** and **virtual-hosted-style** addressing out of the box (`S3Config.Aws`, `S3Config.Minio`, `S3Config.R2`, `S3Config.AliyunOss`, or custom `S3Config.New`).
- **Presigned URLs**: `PresignGet`, `PresignPut`, and deterministic `PresignGetAt` / `PresignPutAt` / `PresignUrlAt`.
- **S3 XML Parser**: Parses `ListObjectsV2` (`<ListBucketResult>` with `<Contents>`, `<CommonPrefixes>`, `IsTruncated`, `NextContinuationToken`, and XML entity unescaping) and S3 `<Error>` payloads (`Code`, `Message`, `Resource`, `RequestId`, `HostId`).
- **S3 Client (`@When(BuildTarget.HAS_NET)`)**: `GetObject`, `PutObject`, `HeadObject`, `DeleteObject`, `ListObjectsV2`, `CreateBucket`, `DeleteBucket`, and extensible `DoSignedRequest`.

## Installation

```toml
[dependencies]
"lin-community/s3" = "0.1.4"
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
		Println("create bucket: " + e)
	}

	if let .Ok(put) = client.PutObject("demo", "hello.txt", "Hello from Lin!", "text/plain") {
		Println("uploaded ETag=" + put.etag)
	}

	if let .Ok(obj) = client.GetObject("demo", "hello.txt") {
		Println("downloaded: " + obj.body)
	}

	if let .Ok(list) = client.ListObjectsV2("demo", "", "/", 100, "") {
		for item in list.contents {
			Println(item.key + " (" + I64ToString(item.size) + " bytes)")
		}
	}

	if let .Ok(url) = client.PresignGet("demo", "hello.txt", 3600) {
		Println("presigned GET URL: " + url)
	}
	0
}
```

## Known Limitations

- **HTTPS transport requires the external `curl` binary**: HTTPS requests (and therefore AWS S3, Cloudflare R2, and other TLS endpoints) are executed via `curl`. Plain `http://` endpoints use the built-in `std.net` client. Missing `curl` returns a clear error; a custom binary can be supplied with `S3Client.WithCurlPath`.
- **HTTPS credentials are kept off the process command line**: signed headers (including `Authorization`) and the staged request body path are passed to `curl` through a temporary `curl -K` configuration file created with mode `0600` on Unix and wiped/deleted after the request. Command-line arguments contain only non-sensitive method/URL/timeout flags and the temporary config path.
- **Replacement path**: when `lin-community/tls` (or `std.http`) exposes a TLS-capable HTTP client, `SendHttpsCurlRaw` can be replaced without changing the public `S3Client` API.

## License

Apache-2.0
