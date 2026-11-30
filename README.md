# proton-writewatch-fast

Wine / Proton Experimental 11 (`dlls/ntdll/unix/virtual.c`) patch that speeds up `NtGetWriteWatch` and `NtResetWriteWatch` for memory-tracking heavy workloads such as [VIctory-Linux](https://github.com/Vortr3x/VIctory-Linux).

Tested against `ValveSoftware/wine` commit `4c5e47d4` (`experimental_11.0`, matching Proton Experimental 11) on Linux with kernel `PAGEMAP_SCAN` + `userfaultfd` write-watch enabled (`use_kernel_writewatch = 1`).

## What the patch does

1. **Level 1 (`virtual_rwlock`):** replaces `virtual_mutex` with `pthread_rwlock_t` and per-thread recursion counters (`virtual_read_depth` / `virtual_write_depth`) so concurrent readers do not serialize and nested read sections cannot deadlock under writer-preferring rwlocks.
2. **Level 2 (`ww_ranges` + `ww_rwlock`):** tracks `VPROT_WRITEWATCH` views in a compact sorted table guarded by a dedicated `ww_rwlock` (`O(log N)` lookup instead of walking the full VMA tree).
3. **Level 3 (lock-decoupled fast path + `PAGEMAP_SCAN` batching):** under `use_kernel_writewatch && !enable_write_exceptions`, `NtGetWriteWatch` and `NtResetWriteWatch` acquire only `ww_rwlock` (never `virtual_rwlock`), avoiding contention with `NtProtectVirtualMemory` / `NtMapViewOfSection`, and raise the `PAGEMAP_SCAN` region buffer from `rgns[256]` to `rgns[2048]`.

## Measured impact

Live 3D-world benchmark in [VIctory-Linux](https://github.com/Vortr3x/VIctory-Linux) (GTA VI 1.0.2.1, i5-9600KF, RX 6600, Proton Experimental 11, Linux 7.3):

| Metric | Before | After |
| --- | :---: | :---: |
| `GetWriteWatch` (all threads / frame) | 130–187 ms | **2.0–2.8 ms** (~60–80×) |
| `GetWriteWatch` (submitting thread) | 28–56 ms | **3.6–3.7 ms** |
| Frame prep | 186–287 ms | **111–126 ms** |
| In-world FPS (native 720p) | 3.3–5.1 fps | **7.0–7.8 fps** |

*(Measured together with VIctory's view-memory `GetWriteWatch` filter.)*

## Build & install

> Your Wine source tree must match your installed Proton's `SERVER_PROTOCOL_VERSION` (for Proton Experimental 11, check out the matching `experimental_11.0` / `bleeding-edge` commit).

```bash
git clone --depth 1 -b experimental_11.0 https://github.com/ValveSoftware/wine.git wine-src
git -C wine-src apply /path/to/proton-writewatch-fast.patch

mkdir wine-build && cd wine-build
../wine-src/configure \
  --enable-archs=i386,x86_64 \
  --with-vulkan --with-x \
  --without-gstreamer --without-ffmpeg --without-freetype
make -j"$(nproc)" dlls/ntdll/ntdll.so

PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental"
NTDLL="$PROTON/files/lib/wine/x86_64-unix/ntdll.so"

# Back up the original once, then install
cp -n "$NTDLL" "${NTDLL}.bak"
install -m 755 dlls/ntdll/ntdll.so "$NTDLL"
```

Rollback:

```bash
cp "${NTDLL}.bak" "$NTDLL"
```

## License

LGPL-2.1-or-later (same as Wine's `dlls/ntdll/unix/virtual.c`; see [LICENSE](LICENSE)).
