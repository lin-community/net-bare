# net-bare

English | [简体中文](README.zh-CN.md)

Zero-GC, 100% safe pure-Lin bare-metal zero-heap TCP/IP network stack built directly on `lin-community/net-pkt` and `lin-community/bytes`. Compiles cleanly across freestanding `--bare` (`aarch64-none`, `riscv64-none`), `native`, `x86_64-linux`, `x86_64-windows`, `wasm32-wasi`, and `js-none`. Requires Lin `>=0.22.0`.

## Architecture & Zero-Duplication Layering

- **Zero Duplicated Wire Codecs**: All Ethernet II, ARP, IPv4, IPv6, ICMPv4, ICMPv6, UDP, TCP header parsing, serialization, and RFC 1071 / pseudo-header checksums delegate directly to `lin-community/net-pkt`.
- **Shared L2 DIP Contract (`src/device.lin`)**: Exposes `pub trait NetDevice` (`Mtu`, `MacAddr`, `RecvFrame`, `SendFrame`) for bare-metal NIC drivers (e.g., virtio-net in `lin-os`) plus deterministic zero-GC `LoopbackNetDevice` with packet drop, frame reorder, and byte corruption fault injection.
- **Hosted Utilities (`src/host_util.lin`, `@file:When(BuildTarget.HAS_GC)`)**: Integrates `lin-community/bytes` for hex frame/MAC formatting and managed buffer cloning without compromising `--bare` compilation.

## Features

- **Fixed-Capacity ARP & NDP Caches (`src/arp.lin`, `@file:NoGC`)**:
  - 16-entry IPv4 ARP cache with deterministic TTL aging and LRU eviction.
  - 8-entry IPv6 Neighbor Discovery cache updated from Neighbor Solicitation / Advertisement frames.
- **IPv4, IPv6, ICMPv4 & ICMPv6 (`src/stack.lin`, `src/stack_ipv4.lin`, `src/stack_ipv6.lin`, `@file:NoGC`)**:
  - Automatic ARP request/reply handling, ICMPv4 Echo Request/Reply (ping), IPv6 ICMPv6 Neighbor Solicitation/Advertisement, and ICMPv6 Echo Request/Reply.
  - Strict bounds and checksum verification (`VerifyIpv4HeaderChecksum`, `VerifyIcmpv4Checksum`, `VerifyIpv4UdpChecksum`, `VerifyIpv4TcpChecksum`, `VerifyIcmpv6Checksum`) rejecting truncated or corrupted frames without panicking.
- **UDP Sockets (`src/stack_udp.lin`, `@file:NoGC`)**:
  - Fixed-capacity zero-heap socket table (`UdpBind`, `UdpSendTo`, `UdpRecvFrom`, `UdpClose`, `UdpIsOpen`, `UdpLocalPort`, `UdpRxPending`).
- **RFC 9293 Simplified TCP State Machine (`src/tcp.lin` + `src/stack_tcp.lin` + `src/stack_tcp_rx.lin`, `@file:NoGC`)**:
  - Full state lifecycle: `Closed`, `Listen`, `SynSent`, `SynRcvd`, `Established`, `FinWait1`, `FinWait2`, `CloseWait`, `Closing`, `LastAck`, `TimeWait`.
  - Fixed 4 KiB per-connection RX/TX ring buffers, sliding window flow control with zero-window probing, modular 32-bit sequence/ack wraparound arithmetic, exponential-backoff retransmit timer, duplicate/overlap trimming, and RFC-compliant RST generation & handling.
- **PAL-47 Readiness Poll & Non-Blocking Deadline Primitives (`src/poll.lin`, `src/pal_net.lin`, `@file:NoGC`)**:
  - Multi-socket readiness polling (`POLL_READABLE`, `POLL_WRITABLE`, `POLL_ERR`, `POLL_HUP`, `PollEntry`, `PollReady`, `PollSockets`, `lin_pal_net_poll`, `lin_pal_net_poll_ready`, `lin_pal_net_socket_events`) across TCP and UDP sockets.
  - Monotonic deadline/timeout state helpers (`NetDeadline`, `SocketTimeouts`, `NetIoStatus`, `NetIoResult`, `UdpRecvResult`, `lin_pal_net_deadline_*`) and non-blocking `lin_pal_net_tcp_*` / `lin_pal_net_udp_*` primitives.
- **DHCPv4 Codec (`src/dhcp.lin`, `@file:NoGC`)**:
  - Zero-heap Discover / Offer / Request / Ack encoder and bounds-checked TLV decoder (`EncodeDhcpv4`, `DecodeDhcpv4`, `SendDhcpDiscover`).

## Usage

```toml
[dependencies]
net_bare = { pkg = "lin-community/net-bare", version = ">=0.2.1" }
```

```lin
import net_bare

fun PingLoopback() -> Bool {
	let macA = net_bare.MakeMac(0x02u8, 0u8, 0u8, 0u8, 0u8, 1u8)
	let macB = net_bare.MakeMac(0x02u8, 0u8, 0u8, 0u8, 0u8, 2u8)
	let ipA = net_bare.MakeIpv4(10u8, 0u8, 0u8, 1u8)
	let ipB = net_bare.MakeIpv4(10u8, 0u8, 0u8, 2u8)
	let mask = net_bare.MakeIpv4(255u8, 255u8, 255u8, 0u8)

	var stackA = net_bare.NetStack.New(net_bare.NetConfig.New(macA, ipA, mask, ipA))
	var stackB = net_bare.NetStack.New(net_bare.NetConfig.New(macB, ipB, mask, ipB))
	var devA = net_bare.LoopbackNetDevice.New(macA, net_bare.DEFAULT_MTU)
	var devB = net_bare.LoopbackNetDevice.New(macB, net_bare.DEFAULT_MTU)

	_ = stackA.SendArpRequest(var devA, ipB)
	_ = net_bare.TransferLoopback(var devA, var devB)
	_ = stackB.Poll(var devB, 100u64)
	_ = net_bare.TransferLoopback(var devA, var devB)
	_ = stackA.Poll(var devA, 100u64)
	stackA.ResolveArp(ipB, 100u64) != .None
}
```

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` on `aarch64-macos` (`Lin 0.22.0-rc.1`):

| Benchmark | Before (`0.1.0`) | After (`0.1.1`) | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchNetBareArpIcmp` | `20.9 us` | `12.0 us` | `1.74x` | `18.5 MB/s` | `0 B` | `0` |
| `BenchNetBareTcpLoopback` | `46.1 us` | `41.9 us` | `1.10x` | `23.3 MB/s` | `0 B` | `0` |

## Cross-Target Verification

Passes `lin check --deny-warnings` across:
- `--bare` (freestanding)
- `--bare --target aarch64-none`
- `--bare --target riscv64-none`
- `native --include-tests`
- `--target x86_64-linux`
- `--target wasm32-wasi`

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
