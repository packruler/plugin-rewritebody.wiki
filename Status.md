## Supported Encoding Libraries

| Status             | Encoding   | Header            | Go Library used                                                                   | Notes |
|--------------------|------------|-------------------|-----------------------------------------------------------------------------------|-------|
| :white_check_mark: | `gzip`     | `gzip`            | [compress/gzip](https://pkg.go.dev/compress/gzip)                                 | |
| :o:                | `brotli`   | `br`              | [github.com/andybalholm/brotli](https://pkg.go.dev/github.com/andybalholm/brotli) | As of `v0.4.1` support is working in simple tests but has issues with larger content |
| :white_check_mark: | `zlib`     | `deflate`         | [compress/zlib](https://pkg.go.dev/compress/zlib)                                 | |
| :x:                | `lzw`      | `compress`        | [compress/lzw](https://pkg.go.dev/compress/lzw)                                   | This compression's use is limited and will likely not be implemented |
| :white_check_mark: | `identity` | `identity` or ` ` | `(not compressed)`                                                                | |
