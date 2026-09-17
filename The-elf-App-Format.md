# The .elf App Format

GannetOS uses the extension `.elf` for two genuinely different things in
the same build, which is confusing enough to deserve its own page. This
was a deliberate rename (the format used to be called `.pexe`); the
tradeoff was accepted on the understanding that this page, `mkelf.c`'s
own doc comment, and the Makefile comments around the build rules all
explain it clearly enough that it doesn't bite anyone.

## Two different "elf" files

| | Real ELF | GannetOS's `.elf` |
|---|---|---|
| Produced by | the cross linker (`x86_64-elf-ld`) | `mkelf`, from the real ELF |
| On disk as | `build/apps/<name>.link.elf` (intermediate) | `build/apps/<name>.elf` (final, injected into the disk image) |
| Format | standard 32-bit LE ELF, `Elf32_Ehdr`/`Elf32_Phdr` | GannetOS's own 16-byte header + flat body |
| Who reads it | `mkelf` (as input) | the kernel loader, `load_elf_blob` in `kernel/proc/loader.c` |

The real ELF is a completely ordinary linker output: an ELF header, a
program header table, `PT_LOAD` segments. GannetOS's own format is much
simpler: a fixed 16-byte header (`struct elf_header` in `include/elf.h`)
followed by the app's code and data as one flat, already-relocated
blob, ready to be copied straight into memory and jumped into.

```c
struct elf_header
{
    uint32_t magic;         /* ELF_MAGIC, 0x464C457F ("\x7fELF" in LE) */
    uint32_t entry_offset;  /* byte offset of app_main from the start of the blob */
    uint32_t mem_size;      /* total size to allocate, including .bss */
    uint32_t reserved1;
} __attribute__((packed));
```

`ELF_MAGIC` deliberately reuses the real ELF magic number
(`\x7fELF`), which is part of why the extension was chosen too. Nothing
in the kernel loader tries to parse this as a *real* ELF file though;
it only checks the magic and then trusts `entry_offset`/`mem_size`.

## The build pipeline

For each file under `apps/` (and the same for `wm/`):

```
name.c
  -> name.o             (CC, ordinary compile)
  -> name.link.elf       (LD, -Ttext 0x200000 --entry=app_main)
  -> name.elf            (mkelf, reads name.link.elf, writes name.elf)
```

`--entry=app_main` matters: it's what makes the linked ELF's `e_entry`
point at `app_main` rather than whatever symbol would otherwise be
first, which is what `mkelf` reads to compute `entry_offset`.

`mkelf` itself:

1. Opens the real linked ELF and validates its ELF header (magic,
   32-bit, little-endian).
2. Finds the `PT_LOAD` segment that actually contains the entry point
   (not just the first `PT_LOAD` - a segment covering only the ELF
   header itself is common, and using that one's `p_vaddr` as the load
   base would silently shift every offset).
3. Computes `entry_offset = e_entry - load_base`.
4. Flattens every `PT_LOAD` segment at or above that load base into one
   contiguous buffer, and separately tracks the full `p_memsz` extent
   (not just `p_filesz`) so the kernel knows how much to zero for
   `.bss`.
5. Writes `struct elf_header` followed by that flat buffer to the
   output `.elf` file.

## Reading it back: `load_elf_blob`

`kernel/proc/loader.c`'s `load_elf_blob` is the inverse operation, in
ring0: `fs_open`/`fs_read` the file, check `hdr.magic == ELF_MAGIC`,
read the body into a kernel-side exec buffer, and hand back a pointer
the loader can jump into at `entry_offset` once the app's page
directory is set up. See [[Architecture Overview]] for where this fits
into running a command end to end.

## Writing a new app

1. Create `apps/yourapp.c` with an `app_main(int argc, char **argv, void *api)`
   entry point, and `#include <sys/syscall.h>` to get `app_api_t` and the
   rest of the app-facing syscall surface.
2. `make apps` picks it up automatically - the Makefile globs
   `apps/*.c`, so there's no per-app Makefile entry needed for the build
   itself.
3. To actually ship it on the disk image, add an `fswrite` line for it
   under the `inject` target in the Makefile, following the existing
   entries (`$(FSWRITE) $(OS_IMG) /bin/yourapp $(BUILD_DIR)/apps/yourapp.elf`).
4. `make flash` and `make run` to see it in the shell.