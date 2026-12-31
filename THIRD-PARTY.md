# Third-party material

No third-party code or fixtures are shipped. The handshake key vector
(`dGhlIHNhbXBsZSBub25jZQ==` -> `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`) and the frame rules are from
RFC 6455 (the public WebSocket standard). `pkg/http` (Blood's own package) provides the
socket and HTTP pieces this package builds on.
