## Supported Encoding Libraries

| Status  | Encoding | Header |  Go Library | Notes |
|---------|----------|--------|-------------|-------|
| ☑       | `gzip`   | `gzip` | [compress/gzip](https://pkg.go.dev/compress/gzip)  | |
| ☐       | `brotli` | `br`   | [github.com/andybalholm/brotli](https://pkg.go.dev/github.com/andybalholm/brotli) | As of `v0.4.1` support is working in simple tests but has issues with larger content |
| ☑       | `zlib`   | `deflate` | [compress/zlib](https://pkg.go.dev/compress/zlib) | |
| ☐       | `lzw`   | `compress` | [compress/lzw](https://pkg.go.dev/compress/lzw) | This compression's use is limited and will likely not be implemented |
| ☑       | `identity`   | `identity` or ` ` | `(not compressed)` | |
