# Architecture Overview

This page is the map: boot to shell, in order, with the one thing you
need to understand before any of the per-subsystem pages make sense - the
ring0/ring3 split. For the detailed API of any individual header, see
[kernel/README.md](https://github.com/PenguineDavid/GannetOS/blob/main/kernel/README.md);
this page won't repeat that, it exists to give you the picture that
README assumes you already have.

## Ring0 vs ring3, once

x86 protection rings show up constantly in this codebase, so it's worth
being precise about it once here instead of re-explaining it on every
page.

- **Ring0 (kernel mode)** is where the kernel itself runs: full hardware
  access, no memory protection against it. `kernel.c`, the drivers, the
  scheduler, the filesystem, all of it.
- **Ring3 (user mode)** is where every app and the window manager run.
  Ring3 code cannot execute privileged instructions or touch memory it
  hasn't been explicitly mapped into, so it can only affect the rest of
  the system through the syscall gate.
- **The transition between them** happens two ways: a task switch (the
  scheduler picks a different task to run) or a syscall
  (`int $0x80` from ring3 lands in `syscall_dispatch`, running in ring0,
  which validates every pointer argument against the calling task's own
  memory before touching it - see `kernel/proc/syscall.c`'s
  `user_range_ok`/`user_str_ok`).

Isolation between ring3 tasks is a work in progress rather than finished;
see [[Roadmap]] for where that stands.

## Boot sequence

`kernel.c`'s `kmain()` is the actual entry point and the real source of
truth (BIOS hands off to `boot.asm`, which does just enough - real mode
to protected mode - to jump into `kmain`). Its init order matters: later
calls depend on earlier ones having already run. As of this writing, the
order is:

1. `gdt_init()` - installs the real GDT (ring0/ring3 segment selectors,
   the TSS), replacing `boot.asm`'s minimal one
2. `idt_init()` - interrupt/exception gates
3. `syscall_init()` - installs the `int $0x80` gate
4. `keyboard_init()`, `mouse_init()`
5. `fs_init()` - mounts the filesystem
6. `fb_init()`, `terminal_init()`
7. `rtl8139_init()` - network card driver
8. `net_init(...)` - brings up Ethernet → ARP → IPv4 → UDP → TCP → DNS,
   using QEMU's usermode networking defaults
9. `paging_init()` - turns on virtual memory (see [[Roadmap]] for which
   phase of memory isolation this currently represents)
10. `df_handler_init(...)` - double-fault handler, needs a real CR3 from
    paging, so it has to come after
11. `loader_init()`, `shell_init()`, `wm_init()`
12. `task_init()` - claims the current boot context as task 0
13. `pit_init(100)` - starts the 100 Hz timer tick, which is what makes
    preemptive scheduling actually start happening

Everything before `pit_init()` runs serially, single-threaded, as part of
boot. Once the timer starts firing, the scheduler in `kernel/proc/task.c`
takes over.

## Running a command

This is the path from typing a command in the shell to an app actually
running in ring3, which touches most of the subsystems above at once:

```
shell reads a line
  -> loader_exec(name, argc, argv, path_env)   [kernel/proc/loader.c]
       -> searches PATH_ENV, finds the file in the filesystem
       -> load_elf_blob(path, &mem_size)
            -> fs_open/fs_read the file
            -> checks the header's magic against ELF_MAGIC
            -> copies the flattened body into a kernel-side exec buffer
       -> task_create_app_ring3(...)            [kernel/proc/task.c]
            -> new page directory, private frames for the app
            -> jumps into the app at entry_offset, in ring3
  -> app runs, calling into app_api_t (sys/syscall.h) for anything
     that needs the kernel - each call is an int $0x80 into
     syscall_dispatch
  -> app returns or exits -> task_reap() reclaims its slot
```

See [[The elf App Format]] for exactly what's in that flattened body and
header, and [[Filesystem]] for what `fs_open`/`fs_read` are actually
reading from.