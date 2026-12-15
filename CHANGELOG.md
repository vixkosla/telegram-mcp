# Changelog

All notable changes to **Telegram MCP** are documented here.

## [1.1.0] - 2026-12-15

### Added
- `delete_messages` tool (11 tools total): revokes 1–20 specific own messages (`out: true`) inside an explicit `peer` only when `confirm: true` is passed and both chat ownership and message authorship match.
- `textOffset` parameter on `get_messages` (plus `textOffset` and `textLength` in the response when offset > 0) to read messages longer than the 1 500-character window without truncation.
- Connection liveness checks (`cached.connected`), per-tool timeouts (`45s` default, `240s` for `download_media` and `send_file`), and automatic client reset (`resetClient`) after VPN or network drops.

### Changed
- Read-only calls (`status`, `list_dialogs`, `get_messages`, `search_messages`, `download_media`) automatically reconnect and retry once on timeout; write calls (`send_message`, `send_file`, `delete_messages`) reset the stale connection and return a clear warning to inspect chat history before retrying, preventing duplicate sends.
- Updated MCP `serverInfo.version` to `1.1.0`.

### Fixed
- Eliminated leaked MTProto client connections during login/auth flows (`login_send_code`, `login_sign_in`, `cliLogin`) and added automated stdio unit tests (`npm test`) with GitHub Actions CI.

## [1.0.0] - 2026-10-28

### Added
- Initial public release of the stdio MTProto MCP server (GramJS, Node.js 22, MIT).
- 10 tools: `status`, `list_dialogs`, `get_messages`, `search_messages`, `download_media`, `send_message`, `send_file`, `login_send_code`, `login_sign_in`, `logout`.
- Explicit `confirm: true` gates for sending/logout, `0600` file permissions for session/media, token scrubbing in errors, and SOCKS proxy support.
