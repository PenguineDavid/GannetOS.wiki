# Filesystem

GannetOS's filesystem (`filesys/fs.c`, `filesys/fs.h`) is a flat,
fixed-layout image format, not something derived from FAT/ext/etc. This
page walks through the on-disk layout and the syscall-level API apps
actually see; for the ATA driver underneath it, see `filesys/ata.h`
directly (not covered here yet).

## On-disk layout

The image is laid out as fixed sector ranges, defined in `fs.h`:

| Region | Sector | Size |
|---|---|---|
| Superblock | 256 | 1 sector |
| Inode table | 257 | 171 sectors |
| Data | 428 onward | rest of the image |

The superblock (`struct fs_super`) holds a magic number
(`FS_MAGIC`, `"PNGS"`), a version, and counts - `inode_count`,
`data_start`, `data_sectors` - so `fs_init` can validate the image and
find everything else without re-deriving the layout by hand.

There's a fixed maximum of `FS_MAX_INODES` (512) inodes, each one a
`struct fs_inode`:

```c
struct fs_inode
{
    char name[FS_NAME_MAX];  /* full absolute path, e.g. /home/file.txt - 128 bytes */
    uint32_t size;
    uint32_t start_block;
    uint32_t block_count;
    uint8_t type;             /* FREE / FILE / DIR */
};
```

Two things worth noting about that: there's no separate directory entry
structure, each inode just stores its own full absolute path directly,
and there's no notion of hard links or multiple names for one inode -
name and inode are one-to-one.

## The open-file table

Up to `FS_MAX_OPEN` (8) files can be open at once, each tracked as a
`struct fs_fd { int inode_idx; off_t offset; }` - just which inode and
how far into it the next read/write will happen. `off_t` here is
GannetOS's own typedef from `sys/types.h`, not a system one.

## The API, from an app's point of view

```c
int fs_open(const char *path, int create);
ssize_t fs_read(int fd, void *buf, uint32_t len);
ssize_t fs_write(int fd, const void *buf, uint32_t len);
void fs_close(int fd);
int fs_find(const char *path);       /* inode index, or -1 */
int fs_delete(const char *path);

int fs_mkdir(const char *path);
int fs_rmdir(const char *path);      /* fails if non-empty */
int fs_rrmdr(const char *path);      /* recursive remove */
int fs_isdir(const char *path);

int fs_stat(int idx, char *name_out, uint32_t *size_out, uint8_t *type_out);
void fs_get_parent(const char *path, char *parent_out);
int fs_inode_count(void);
```

`fs_read`/`fs_write` return `ssize_t` - a signed count of bytes actually
transferred, or a negative value on failure. Apps reach these through
`app_api_t` (see [[Architecture Overview]]'s syscall section), not by
calling them directly; only kernel code inside `fs.c` and the syscall
dispatcher call the real functions.

## Known limitations

- No permissions, ownership, or multi-user concept at all - this is
  part of why `sys/types.h` doesn't define `mode_t`/`uid_t`/`gid_t`,
  there's nothing in the filesystem that would use them.
- `FS_NAME_MAX` (128 bytes) caps the full absolute path length, not just
  one path component.
- The inode table size (`FS_MAX_INODES`, 512) is fixed at image-creation
  time; there's no dynamic growth.