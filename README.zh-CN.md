# net-bare

[English](README.md) | 简体中文

基于 `lin-community/net-pkt` 与 `lin-community/bytes` 构建的零 GC、100% 安全纯 Lin 裸机零堆 TCP/IP 网络协议栈。支持裸机无运行时 `--bare`（`aarch64-none`、`riscv64-none`）、`native`、`x86_64-linux`、`x86_64-windows`、`wasm32-wasi` 与 `js-none` 目标。要求 Lin `>=0.22.0`。

## 架构与零重复分层

- **零重复线协议编解码**：所有 Ethernet II、ARP、IPv4、IPv6、ICMPv4、ICMPv6、UDP、TCP 首部解析、构造及 RFC 1071 / 伪首部校验和均直接复用 `lin-community/net-pkt`。
- **共享 L2 DIP 契约（`src/device.lin`）**：定义供裸机网卡驱动（如 `lin-os` virtio-net）实现的 `pub trait NetDevice`（`Mtu`、`MacAddr`、`RecvFrame`、`SendFrame`），并提供带丢包、乱序和比特损坏故障注入能力的确定性零 GC `LoopbackNetDevice`。
- **宿主辅助工具（`src/host_util.lin`，`@file:When(BuildTarget.HAS_GC)`）**：在宿主 GC 环境下复用 `lin-community/bytes` 提供帧/MAC 十六进制格式化与切片克隆工具，同时保持核心协议栈 100% 兼容 `--bare`。

## 特性

- **定容 ARP 与 NDP 缓存（`src/arp.lin`，`@file:NoGC`）**：
  - 16 槽位 IPv4 ARP 缓存，支持确定性 TTL 老化与 LRU 淘汰。
  - 8 槽位 IPv6 邻居发现（NDP）缓存，自动从邻居请求/通告帧学习映射。
- **IPv4、IPv6、ICMPv4 与 ICMPv6（`src/stack.lin`、`src/stack_ipv4.lin`、`src/stack_ipv6.lin`，`@file:NoGC`）**：
  - 自动响应 ARP 请求、ICMPv4 Echo Ping、IPv6 邻居请求/通告（NS/NA）及 ICMPv6 Echo Ping。
  - 严格边界与校验和校验（`VerifyIpv4HeaderChecksum`、`VerifyIcmpv4Checksum`、`VerifyIpv4UdpChecksum`、`VerifyIpv4TcpChecksum`、`VerifyIcmpv6Checksum`），对任意截断或损坏帧零 panic 静默丢弃并统计计数。
- **UDP 套接字（`src/stack_udp.lin`，`@file:NoGC`）**：
  - 固定容量零堆 UDP 套接字表（`UdpBind`、`UdpSendTo`、`UdpRecvFrom`、`UdpClose`、`UdpIsOpen`、`UdpLocalPort`、`UdpRxPending`）。
- **RFC 9293 精简 TCP 状态机（`src/tcp.lin` + `src/stack_tcp.lin` + `src/stack_tcp_rx.lin`，`@file:NoGC`）**：
  - 完整状态机：`Closed`、`Listen`、`SynSent`、`SynRcvd`、`Established`、`FinWait1`、`FinWait2`、`CloseWait`、`Closing`、`LastAck`、`TimeWait`。
  - 每连接固定 4 KiB 收发环形缓冲区、滑动窗口流控与零窗口探测、32 位模回绕序号/确认号比较、指数退避重传定时器、重叠/重复段裁剪以及符合 RFC 的 RST 收发处理。
- **PAL-47 多套接字就绪轮询与非阻塞超时原语（`src/poll.lin`、`src/pal_net.lin`，`@file:NoGC`）**：
  - 跨 TCP 与 UDP 套接字的多路就绪轮询（`POLL_READABLE`、`POLL_WRITABLE`、`POLL_ERR`、`POLL_HUP`、`PollEntry`、`PollReady`、`PollSockets`、`lin_pal_net_poll`、`lin_pal_net_poll_ready`、`lin_pal_net_socket_events`）。
  - 单调截止时间/超时状态助手（`NetDeadline`、`SocketTimeouts`、`NetIoStatus`、`NetIoResult`、`UdpRecvResult`、`lin_pal_net_deadline_*`）及非阻塞 `lin_pal_net_tcp_*` / `lin_pal_net_udp_*` 原语。
- **DHCPv4 编解码器（`src/dhcp.lin`，`@file:NoGC`）**：
  - 零堆 Discover / Offer / Request / Ack 编码与严格边界校验的 TLV 解码器（`EncodeDhcpv4`、`DecodeDhcpv4`、`SendDhcpDiscover`）。

## 使用示例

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

## 基准测试

在 `aarch64-macos`（`Lin 0.22.0-rc.1`）下运行 `lin bench --opt speed --samples 5 --time 200ms .` 实测结果：

| Benchmark | 优化前（`0.1.0`） | 优化后（`0.1.1`） | 加速比 | 吞吐量 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchNetBareArpIcmp` | `20.9 us` | `12.0 us` | `1.74x` | `18.5 MB/s` | `0 B` | `0` |
| `BenchNetBareTcpLoopback` | `46.1 us` | `41.9 us` | `1.10x` | `23.3 MB/s` | `0 B` | `0` |

## 跨目标验证

以下目标均通过 `lin check --deny-warnings`：
- `--bare`（裸机无运行时）
- `--bare --target aarch64-none`
- `--bare --target riscv64-none`
- `native --include-tests`
- `--target x86_64-linux`
- `--target wasm32-wasi`

## 许可证

采用 Apache License 2.0 许可协议，详见 [LICENSE](LICENSE)。
