# OnePlus LSPosed / Vector late-load fix

This fork is intended to be used together with:

- `LoranaAurelia/ReSukiSU-OnePlus-LSPosed-FIX`

## Why this is needed

GhostLock obtains temporary root after Android userspace has already booted. ReSukiSU can then late-load KernelSU successfully, but Zygisk-based frameworks such as LSPosed / Vector may start their userspace daemons without being able to attach a bridge to the already-running `zygote` / `system_server`.

Observed failure modes on OnePlus 15T / ColorOS 16 include:

- LSPosed daemon starts, but `LSPosedService` repeatedly reports `no response from bridge`.
- LSPosed attempts a system-server restart but still fails to attach.
- Vector may enter repeated soft-restart recovery cycles and return with the framework inactive.
- ReSukiSU Manager's app-context `libksud.so` can be killed by Android seccomp on the reboot-syscall KSU fd handshake.

## Companion ReSukiSU behavior

The companion ReSukiSU fork changes the end of the non-Magica late-load path:

1. Load KernelSU and initialize the late-load module environment normally.
2. Keep the ReSukiSU Manager app stopped instead of restarting it from late-load.
3. Launch `ksud soft-reboot` from the root ksud context.
4. ReSukiSU's emulated userspace boot performs `stop`, replays `post-fs-data`, starts Android userspace again, then runs service and boot-completed stages.
5. Zygisk and LSPosed / Vector therefore see a fresh zygote/system_server lifecycle and can attach normally.

No boot image, bootloader, or AVB modification is involved by this compatibility fix. It only changes the runtime late-load lifecycle after GhostLock has already obtained root.

## Usage

Install the companion ReSukiSU Manager build, install Zygisk Next or NeoZygisk and LSPosed / Vector as desired, then run GhostLock normally.

GhostLock's existing command remains unchanged:

```sh
ksud late-load --kmi <detected-kmi>
```

The companion ReSukiSU fork automatically performs the required emulated userspace reboot at the end of that late-load operation.

## Tested behavior

The working sequence on OnePlus 15T PLZ110 / ColorOS 16.0.9.400 was validated manually first:

```sh
am force-stop com.resukisu.resukisu
/data/adb/ksu/bin/ksud soft-reboot
```

After the emulated userspace boot, LSPosed reported a live bridge (`binder received` / service delivered to bridge), and Vector also initialized normally.
