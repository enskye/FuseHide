# Pixel storage isolation measurements

Tested on 2026-11-22 with a Pixel 10 Pro XL, Android 17 (API 37),
kernel `6.12.81-android16-6-g20ed81c930ec-ab16434324-4k` (aarch64),
and Google MediaProvider 17 (version code 37). FuseHide 1.215 was built
from `07d3bb2`. Debug APK, release APK and Zygisk ZIP builds succeeded.

## Device procedure

Two target-SDK-37 test APKs with distinct package names each created
`probe-child` inside their own external data and OBB package directories.
Each receiver called `android.system.Os.stat` and `Os.access(F_OK)` on its
own and the other package's directories and children. The peer checks ran
twice. Both receivers ran again as needed after the peer created its child.
A nonexistent package with a similar name and the public Download directory
served as controls.

| Caller and target | FuseHide enabled via LSPosed | FuseHide disabled |
|---|---|---|
| Ordinary UID, own directory or child | Both calls succeeded | Both calls succeeded |
| Ordinary UID, existing directory or child of a different UID | Both returned ENOENT on both attempts | Same |
| Ordinary UID, missing package | Both returned ENOENT | Same |
| Ordinary UID, public Download directory | Both calls succeeded | Both calls succeeded |
| Root, both packages' children under data and obb | stat succeeded for all four paths | Untested |
| Two packages sharing a UID, existing peer directory or child | Untested | Both calls succeeded in both directions |

For the disabled control, the MediaProvider PID changed from 22101 to 29819
and its registered FuseHide status receiver disappeared. PackageManager
reported UID 10539 for both shared-UID packages. All probe APKs were removed
after testing. Repeated calls do not establish that the kernel served a cache
hit. The tests did not trace individual requests into MediaProvider.

The enabled and disabled results for ordinary app UIDs were identical. The
separate detector report labels two findings as FUSE stat and omits the
probed paths, return values and errno. The controlled measurements do not
establish the cause of those findings or a requirement for a kernel module.

## MediaProvider trace with the module enabled

Debug build 1.217 (commit `1279c6e`) reported both ordinary test packages
in its ownership snapshot. Tests used distinct UIDs 10540 and 10541 and a
second pair sharing UID 10542. Once both peer directories existed, the
shared-UID pair could stat and access each other's directories and children
in both directions with the module enabled, matching the disabled control.

To isolate a single call, the receiver for UID 10540 logged a begin marker,
called either Os.stat or Os.access(F_OK) once on the existing directory
`/storage/emulated/0/Android/data/dev.fuseprobe.oneplus`, then logged the
result. Four separate receiver invocations produced the following trace.
Each begin/end interval contained a MediaProvider lookup postfilter record
for UID 10540 and that package name, followed by its matching FUSE error reply.

| Local time | Call | Lower lookup error in | FUSE reply | App result |
|---|---|---:|---|---|
| 09:12:13.589 | stat | 0 | ENOENT | ENOENT |
| 09:12:13.696 | repeated stat | 0 | ENOENT | ENOENT |
| 09:12:13.814 | access(F_OK) | 0 | ENOENT | ENOENT |
| 09:12:13.901 | repeated access(F_OK) | 0 | ENOENT | ENOENT |

There were no package decision records from the added data-path policy in
the MediaProvider process for these calls. The postfilter was reached even
on the repeated calls. This measurement is specific to the tested path and
caller on this build. The detector report contains no equivalent per-call
trace for comparison.
