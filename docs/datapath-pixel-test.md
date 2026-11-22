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

## Exact detector probe and caller identity

The public source at detector commit
`5fbf59f551ede82db6c5c76f664e9bf9569d2913` implements FUSE stat as
`File(path).exists() && File(path).isDirectory` for data and obb. The
installed detector was subsequently updated to
`693400fbb7f34849dd40a0921f70e7889c32a749`, which has the same check.

A target-SDK-37 test APK calling those Java methods and Os.stat on the two
reported packages returned false/false/ENOENT on all four paths. Own
directories succeeded. It was removed after the measurement.

The detector process had UID 10417, groups 1079, 3003, 9997, 20417 and 50417,
and SELinux context `u:r:untrusted_app:s0:c161,c257,c512,c768`. A separate
process launched with that identity initially observed both reported OBB
directories. They remained observable without group 1079, so that group
alone did not explain the observation. This process did not reproduce the
detector's entire process state or mount namespace.

After reinstalling debug 1.217 and restarting MediaProvider, repeated
queries with that identity returned ENOENT. Debug records identified
`pf_lookup_postfilter hide uid=10417` for both packages. After restoring
release 1.217 and restarting MediaProvider again, all four data/obb paths
returned ENOENT with the detector UID, groups and SELinux context. No code
change was required for that transition. This establishes a runtime-state
dependency, but does not distinguish stale hooks from cached filesystem
state. A fresh detector report remains necessary to validate its own process.

## BPF access gate correction

A real detector scan at 18:39:42 reached lookup postfilter for both reported
packages. Data lookups returned ENOENT, whereas OBB lookups returned successful
reply_buf payloads. The data-path policy previously attached to
is_app_accessible_path was bypassed by this postfilter route.

The device library exports
MediaProviderWrapper::isUidAllowedAccessToDataOrObbPath(unsigned int,
const std::__1::string&). The shared runtime now hooks that exact symbol under
its existing classic-string ABI check. The gate supplies the complete path
and caller UID. Successful known-package BPF wire replies have their FUSE
entry/attribute validity cleared, preserving the trailing BPF data.

Debug 1.221, commit 2889d55, logged the actual detector UID 10417 being denied
OBB access to org.lsposed.manager (owner 10457) and
moe.shizuku.privileged.api (owner 10434) during its fresh scan at 18:44:12.
Both ordinary-UID and shared-UID test pairs retained the expected results.
assembleDebug and assembleRelease succeeded. Release 1.221 was installed and
MediaProvider restarted. All four probe packages and the temporary tracer
were removed. A final exported detector report for release 1.221 remains
unverified.

Final on-device UI verification with release 1.221 completed after restarting
the detector. The Dangerous Apps card displayed Hits 0 and Hidden 0.
Its expanded Detection methods section explicitly displayed
"FUSE stat — 0 package hit(s)". The card retained a separate
"Platform behavior mismatch observed" warning. The detector's update prompt
was dismissed with Later, and its installed version remained unchanged.
This final check used the detector itself without an attached tracer.
