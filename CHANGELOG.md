# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.0] - 2026-12-19

First stable release under the bare-swift stability policy (docs/stability.md). The public API is unchanged from 0.1.0.

### Changed
- `BytesError` is documented as non-frozen: later minor releases may add cases, so `switch` statements over it should include a `default:` case.
- CI now checks API stability against the latest tag on every pull request.
- Minimum toolchain raised to Swift 6.4 (`swift-tools-version: 6.4`), per [RFC-0044](https://github.com/bare-swift/bare-swift/blob/main/rfcs/0044-swift-6.4-toolchain-floor.md). CI now builds and tests on Swift 6.4 on macOS and Linux. No source or API changes.

## [0.1.0] - 2026-05-07

### Added
- `Bytes` value type — Sendable, Hashable, ExpressibleByArrayLiteral, RandomAccessCollection. Owned `ContiguousArray<UInt8>` storage. Inits from `[UInt8]`, `ContiguousArray<UInt8>`, `some Sequence<UInt8>`, repeating, reservingCapacity. Subscript by `Int` (mutable) and `Range<Int>` (copy-out).
- Mutation: `append(_:)` (byte / sequence / Bytes), `reserveCapacity(_:)`, `removeAll(keepingCapacity:)`.
- Pointer access: `withUnsafeBufferPointer(_:)`, `withUnsafeMutableBufferPointer(_:)`.
- Conversion: `array`, `toArray()`.
- `BytesReader` — `~Copyable` decode cursor. `readByte`, `peekByte`, `readUInt{16,32,64}{LE,BE}`, `readBytes(_:)`, `skip(_:)`, `offset`, `remaining`, `isAtEnd`.
- `BytesWriter` — encode cursor with `consuming finish() -> Bytes`. `writeByte`, `writeUInt{16,32,64}{LE,BE}`, `writeBytes(_:)` for `Bytes` / `[UInt8]` / `Sequence<UInt8>`.
- `BytesError` — typed error enum with single case `.truncated`.
- DocC documentation, full README example, NOTICE referencing RFC-0006.

### Limitations (out of scope for v0.1)
- Mutable slicing without copy (waits on stdlib `MutableSpan`).
- Variable-length integer encoding (composes with swift-varint).
- UTF-8 view (use `String(decoding: bytes.storage, as: UTF8.self)`).
- Arena / pooled allocator.
- Endian-generic accessors (`readInteger<T>(as:endian:)`).
- `Span<UInt8>` / `RawSpan` bridges (waits on stdlib stabilization).
- `swift-nio.ByteBuffer` bridges (caller-side; not built-in).
