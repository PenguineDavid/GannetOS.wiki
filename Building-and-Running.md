# Building and Running

The [README](https://github.com/PenguineDavid/GannetOS#readme) covers what
you need and the basic commands. This page is the troubleshooting layer on
top of that: installing the cross-compiler on each platform, what to do
when the build breaks, and a full cheat sheet of `make` targets.

## Installing the cross-compiler

There's no official package for `x86_64-elf-gcc` on any mainstream distro,
since it's a toolchain that targets a specific bare-metal triplet rather
than a real OS. The usual options, in order of least to most effort:

- **A prebuilt tap or PPA for your distro**, if one exists. Search for
  `x86_64-elf-gcc <your distro>` before doing anything else.
- **[crosstool-NG](https://crosstool-ng.github.io/)** - builds the whole
  toolchain (binutils + gcc) from source for a target triplet you pick.
  This is the OSDev community's usual recommendation and works the same
  way on Linux, WSL, and macOS.
- **Build binutils and gcc from source by hand** - the
  [OSDev wiki's cross-compiler guide](https://wiki.osdev.org/GCC_Cross-Compiler)
  walks through this; it's more manual but has no crosstool-ng
  dependency of its own.

Once built, make sure `x86_64-elf-gcc`, `x86_64-elf-g++`, `x86_64-elf-ld`,
and `x86_64-elf-objcopy` are all on `PATH`. `make check` (see the target
list below) is a quick way to confirm the toolchain and kernel link both
still work without doing a full build.

### WSL

WSL is a real Linux userspace, so the Linux instructions above apply as
written, nothing WSL-specific about building. For `make run`, note that
QEMU's window needs a display: WSLg (built into current Windows 11 WSL)
handles this automatically, but if you're on an older WSL setup without
WSLg, you'll need an X server on the Windows side and `DISPLAY` set
before `make run` will show a window rather than just hanging.

### macOS

`brew install nasm qemu` covers two of the four build requirements
directly. The cross-compiler itself isn't in core Homebrew; look for a
tap that provides an `x86_64-elf-gcc` or `i686-elf-gcc` formula, or fall
back to crosstool-NG or a from-source build as above.

## Common build errors

- **`x86_64-elf-gcc: command not found`** - the toolchain isn't on `PATH`,
  or you built it with a different prefix. Check what your toolchain is
  actually called, then either fix `PATH` or override it:
  `make CROSS_PREFIX=i686-elf-`.
- **`nasm: command not found`** - install NASM through your platform's
  package manager; there's no bundled fallback.
- **`qemu-system-x86_64: command not found`**, or you built a 32-bit-only
  QEMU - override with `make QEMU=qemu-system-i386 run` (either QEMU
  binary can run the kernel; the Makefile just defaults to the x86_64
  one since it's the more commonly installed variant).
- **`-Wsign-compare` warnings during the build** - these are expected in
  a few spots where a signed offset type is compared against an
  unsigned size, and don't fail the build (there's no `-Werror` in the
  Makefile's `CFLAGS`). If you see a *new* one after touching code that
  didn't have it before, it's worth a second look, but an existing one
  reappearing isn't a break.
- **Build succeeds but `make run` immediately exits or shows a black
  screen** - check `boot.log` in the repo root; QEMU's serial output
  usually lands there and will show where boot got stuck.

## `make` targets

| Target | What it does |
|---|---|
| `make` / `make all` | Builds the OS image plus every app and the WM, without injecting them |
| `make apps` | Builds every file under `apps/` through the full `.c` → `.o` → `.link.elf` → `.elf` pipeline |
| `make wms` | Same pipeline, for `wm/` |
| `make inject` | Builds apps and wms, then writes each one into the disk image at its target path (see the Makefile's `inject` recipe for the exact list) |
| `make flash` | `fullclean` + `all` + `inject` in one go - the "just give me a working image" target |
| `make run` | Boots the existing image in QEMU |
| `make hosttests` / `make run-hosttests` | Builds and runs everything under `hosttest/` with the host's own `gcc`, no cross-compiler or QEMU involved |
| `make check` | Builds the kernel `.elf` and runs `check_link_regions` against it - a sanity check that the linker script didn't put anything somewhere it shouldn't |
| `make clean` | Removes build output but keeps the disk image |
| `make fullclean` | `clean`, plus removes the disk image itself |

Any tool variable can be overridden without editing the Makefile, e.g.
`make CROSS_PREFIX=i686-elf- HOSTCC=gcc` or `make QEMU=qemu-system-i386 run`.