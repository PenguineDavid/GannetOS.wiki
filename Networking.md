# Networking

The network stack lives under `kernel/drivers/net/`, built up in layers
that mirror the usual naming: link layer, internet layer, transport
protocols, application layer. `net_init()` (called once from `kmain`,
see [[Architecture Overview]]) brings up every layer in order and wires
them together, tuned for QEMU's usermode networking (SLIRP) defaults -
gateway `10.0.2.2`, DNS proxy at `10.0.2.3`.

## Tracing a packet, bottom to top

```
kernel/drivers/rtl8139/     the NIC driver itself - gets raw frames on/off the wire
kernel/drivers/net/link_layer/ethernet.h    struct eth_header, driver-agnostic framing
kernel/drivers/net/link_layer/arp.h          RFC 826 - IP-to-MAC resolution and cache
kernel/drivers/net/internet_layer/ipv4.h     20-byte header (no options), checksums, routing
kernel/drivers/net/internet_layer/icmp.h     RFC 792 - what `ping` is built on
kernel/drivers/net/transport_protocols/udp.h RFC 768
kernel/drivers/net/transport_protocols/tcp.h RFC 793 (no options - data_offset is always 20 bytes on send)
kernel/drivers/net/application_layer/dns.h   resolver, defaults to SLIRP's built-in proxy
kernel/drivers/net/application_layer/http.h  one blocking HTTP/1.1 GET - what `fetch` is built on
```

Each layer follows the same rough shape: an `_init()`, a way to send
(`arp_resolve`, `ipv4_send`, `tcp_send`, ...), and a `_handle_frame`/
`_handle_packet` that the layer below calls into when something for it
arrives. `net_poll()` is what actually drives incoming traffic through
that chain - it's called from the main loop rather than from an
interrupt handler directly.

## What each app is built on

- **`ping`** → `icmp_ping(dest_ip, seq, &rtt_ticks_out)`
- **`fetch`** → `http_get(host, port, path, body_buf, body_buf_len)`,
  which returns the HTTP status code on success, or a negative value if
  the request failed before any status line arrived (see `http.h` for
  exactly which negative value means what)

Both of these are good starting points for understanding how an app-facing
feature maps down through the stack, since they're each built on exactly
one clean call at the top of a specific layer.

## Byte order

`kernel/drivers/net/include/net_byteorder.h` provides the usual
`htons`/`ntohs`/`htonl`/`ntohl`. Both directions share the same
underlying swap function (a byte swap is its own inverse), so the
distinct names exist purely so call sites read correctly - `htons(x)` at
a send site, `ntohs(x)` at a receive site, even though they compile to
the same operation.

## What's stubbed vs finished

As of this page being written: ARP, IPv4, ICMP, UDP, TCP, DNS, and one
blocking HTTP GET are implemented (see the README's "Current scope"
section). There's no TLS, so `fetch` is HTTP-only. See [[Roadmap]] for
what's planned beyond that.