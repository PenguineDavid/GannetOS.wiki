# Roadmap

The README lists this in one line as "future work." This page exists to
break that down into something with actual detail per item, and to note
where each one currently stands rather than just naming it.

## Full per-process memory privacy

Paging is built up in phases, documented at the top of
`kernel/arch/x86/paging.h`: phase 1 (identity-mapped, no isolation at
all) and phase 2 (one page directory per task) are done. Private
physical frames per task exist too (`paging_map_private_page`), and
that's what backs an app's own memory today. What's not done yet is
making that airtight: `loader.c`'s comment on `task_reap` notes that a
reaped app currently leaks its private frames and page tables rather
than freeing them, which is exactly the kind of gap this item covers.

## x86_64 kernel support

The current target is 32-bit x86 throughout, built with `-m32` and
linked as `elf_i386` even though the default cross-compiler prefix is
`x86_64-elf-` (that prefix is about the toolchain's target triplet, not
what the kernel itself is compiled as - see [[Building and Running]]).
A native 64-bit kernel is a separate, larger effort: different paging
structure (4-level instead of 2-level), a different calling convention,
and a decision about whether 32-bit apps stay supported at all
afterward.

## Broader hardware support

Right now the target is specifically QEMU: the RTL8139 network driver
assumes that specific NIC, the physical memory manager has a hardcoded
pool range rather than parsing a real BIOS memory map (also noted in
`paging.h`), and there's no ACPI or PCI enumeration beyond what's needed
to find the one NIC. Real hardware support means all of that becoming
dynamic instead of assumed.

## Audio

Not started. No driver, no mixer, no app-facing API yet.

## TLS

`fetch`'s `http_get` is plaintext HTTP only (see [[Networking]]). TLS
would need a full handshake/record-layer implementation sitting between
`tcp.h` and `http.h`, which is a substantial project on its own even
before deciding whether to write one from scratch or port something
existing.

## SSH

Not started, and blocked on TLS or at least on `tcp.h` being solid
enough to build a second protocol on top of, plus its own key exchange
and auth implementation.

---

If you're picking up any of these, it's worth opening an issue first
describing your approach - see
[CONTRIBUTING.md](https://github.com/PenguineDavid/GannetOS/blob/main/CONTRIBUTING.md).