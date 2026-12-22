# badblocks-split

A patched `badblocks` from [e2fsprogs](https://github.com/tytso/e2fsprogs)
that runs the write and read halves of a destructive test as separate,
resumable commands. This is an unofficial patch, not part of e2fsprogs.

With large drives, `badblocks -w` runs for many hours. An interrupted
`-t random` run also loses its pattern, so the data already written cannot be
verified later. Here the pattern comes from a file you keep.

- `--write-test` writes the pattern and flushes the drive's write cache.
- `--read-test` opens the device read-only and compares it with the pattern.
- `--pattern-file FILE` is used by both. Block N of the device always holds
  block N modulo the pattern length.
- Ctrl-C prints the two arguments to add to the same command to resume.
- A read test stops early if nothing in the first batch matches, which
  usually means the wrong pattern file (`-f` overrides).

**`--write-test` erases the device.** Check the device name twice.

## Build

Needs a C compiler and make.

```sh
git clone --depth 1 -b badblocks-split https://github.com/grommit/e2fsprogs.git
cd e2fsprogs
mkdir build && cd build
../configure
make -j"$(nproc)"
sudo install -m 755 misc/badblocks /usr/local/sbin/badblocks-split
```

Do not run `make install`: it would replace your system's e2fsprogs.

## Use

```sh
head -c 4M /dev/urandom > pattern
sudo badblocks-split -b 4096 -c 1024 -sv --write-test --pattern-file pattern -o bad.txt /dev/sdX
sudo badblocks-split -b 4096 -c 1024 -sv --read-test  --pattern-file pattern -o bad.txt /dev/sdX
```

Keep the pattern file off the device under test, and use the same `-b` for
both halves. See `misc/badblocks.8.in` ("SPLIT TESTS") for details.

## Status

Based on upstream commit `76b5934a` (e2fsprogs 1.47.4 development). The
`b_split_*` regression tests run against simulated devices and image files.
It has not yet been run on a physical disk.

## License

GPL version 2, as for e2fsprogs' `badblocks`. See `NOTICE`. The original
project's README is in `README`.
