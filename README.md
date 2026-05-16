# @sys/getrandom

**OS-level random number generation for Zeta**

Fill buffers with system entropy via the Zeta runtime's host OS abstraction layer.

## Usage

```zeta
const getrandom = @import("@sys/getrandom");

// Fill a buffer with random bytes
var buf: [256]u8 = undefined;
try getrandom.getrandom(buf[0..]);

// Convenience helpers
const byte = getrandom.randomByte();
const num = getrandom.randomU64();
```

## API

| Function | Description |
|----------|-------------|
| `getrandom(buf: []u8) !void` | Fill buffer with system entropy |
| `getrandomOrPanic(buf: []u8) void` | Fill buffer, panic on failure |
| `randomByte() u8` | Get a single random byte |
| `randomU64() u64` | Get a random 64-bit unsigned integer |
| `randomU32() u32` | Get a random 32-bit unsigned integer |

## Platform Support

The crate wraps the Zeta runtime's `host_getrandom()` call, which maps to:

- **Linux:** `getrandom()` syscall / `/dev/urandom`
- **macOS/BSD:** `getentropy()`
- **Windows:** `BCryptGenRandom`
- **Other:** platform-specific entropy sources

## License

MIT — see LICENSE
