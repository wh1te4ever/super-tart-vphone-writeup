# Virtual iPhone (VPHONE600AP) Setup Guide

Based on analysis of the [super-tart-vphone writeup](https://github.com/nicoskye/super-tart-vphone-writeup) and [project source](https://github.com/wh1te4ever/super-tart-vphone).

---

## Prerequisites

### Hardware
- Apple Silicon Mac (M1 or later)
- Minimum 16GB RAM (32GB+ recommended)
- Confirmed working:
  - Apple M3, 16GB RAM, Sequoia 15.7.4
  - Apple M1 Pro, 32GB RAM, Tahoe 26.3

### macOS
- Sequoia 15.x or Tahoe 26.x
- Must support `pccvre` (check: https://security.apple.com/documentation/private-cloud-compute/vresetup)

### SIP & AMFI Must Be Disabled
This is **mandatory**. super-tart uses private Virtualization.framework APIs that are blocked by SIP/AMFI.

```bash
# Reboot into Recovery Mode (hold power button on Apple Silicon)
# Open Terminal from Utilities menu, then:
csrutil disable
# Reboot
```

Verify after reboot:
```bash
csrutil status
# Expected: System Integrity Protection status: disabled.
```

---

## Step 1: Install Required Tools

### Homebrew packages
```bash
brew install libimobiledevice libirecovery idevicerestore
brew install blacktop/tap/ipsw
```

### Python tools
```bash
pip3 install pyimg4
```

### Build tools from source

**img4tool** (IM4P packing):
```bash
git clone https://github.com/tihmstar/img4tool.git
cd img4tool
# Follow build instructions in its README
```

**img4** (IM4P extraction & IMG4 signing):
```bash
git clone https://github.com/xerub/img4lib.git
cd img4lib
make
# Place binary in a tools/ directory
```

**ldid** (code signing):
```bash
# Get arm64 macOS binary from:
# https://github.com/ProcursusTeam/ldid/releases
```

**trustcache** (trustcache creation):
```bash
# Get arm64 macOS binary from:
# https://github.com/CRKatri/trustcache/releases
```

### Verify all tools are available
```bash
which idevicerestore irecovery ipsw pyimg4 git python3 swift xcodebuild
```

---

## Step 2: Verify Virtualization Framework Files

These should already exist on your Mac:
```bash
ls -la /System/Library/Frameworks/Virtualization.framework/Resources/AVPBooter.vresearch1.bin
ls -la /System/Library/Frameworks/Virtualization.framework/Versions/A/Resources/AVPSEPBooter.vresearch1.bin
```

If they don't exist, your macOS version may not include vresearch support.

---

## Step 3: Clone & Build super-tart-vphone

```bash
git clone https://github.com/wh1te4ever/super-tart-vphone.git
cd super-tart-vphone
swift build -c release
```

Key modifications in super-tart-vphone vs stock tart:
- Hardware model: `vresearch101` (platformVersion=3, boardID=0x90, ISA=2)
- Custom bootrom (AVPBooter.vresearch1.bin) and SEPROM (AVPSEPBooter.vresearch1.bin)
- SEP coprocessor config with SEPStorage
- USB touch screen support (`_VZUSBTouchScreenConfiguration`)
- Display: 1179x2556 @ 460ppi (iPhone 15 Pro dimensions)
- Serial number: `AAAAAA1337`, ECID: `0x1111111111111111`

### VM directory setup
```bash
mkdir -p ~/.tart/vms/vphone
# After firmware restore, these files will exist here:
#   disk.img    - main disk image
#   nvram.bin   - auxiliary storage / NVRAM
#   SEPStorage  - SEP storage file
```

---

## Step 4: Download Firmware

You need two firmware images:

### cloudOS 26.1 (23B85) — PCC firmware
Contains: kernelcache, agx, all_flash, ane, dfu, pmp, sptm, txm, and other vphone components.

### iOS 26.1 iPhone17,3 (23B85) — iPhone 16 firmware
Contains: SystemVolume, SystemVolumeCanonicalMetadata, OS, StaticTrustCache, RestoreTrustCache, RestoreRamDisk.

Extract both:
```bash
# Use ipsw to download/extract, or manually unzip the IPSW files
mkdir iPhone17,3_26.1_23B85_Restore
# Extract iOS IPSW contents here
```

### Mix firmware components
```bash
# Copy vphone-specific components FROM cloudOS INTO the iPhone restore directory:
cp cloudOS_extracted/kernelcache.* iPhone17,3_26.1_23B85_Restore/
cp cloudOS_extracted/Firmware/agx/* iPhone17,3_26.1_23B85_Restore/Firmware/agx/
cp cloudOS_extracted/Firmware/all_flash/* iPhone17,3_26.1_23B85_Restore/Firmware/all_flash/
cp cloudOS_extracted/Firmware/ane/* iPhone17,3_26.1_23B85_Restore/Firmware/ane/
cp cloudOS_extracted/Firmware/dfu/* iPhone17,3_26.1_23B85_Restore/Firmware/dfu/
cp cloudOS_extracted/Firmware/pmp/* iPhone17,3_26.1_23B85_Restore/Firmware/pmp/
cp cloudOS_extracted/Firmware/*.im4p iPhone17,3_26.1_23B85_Restore/Firmware/
```

### Replace manifest files
Use the pre-built plists from this writeup repo:
```bash
cp contents/BuildManifest.plist iPhone17,3_26.1_23B85_Restore/
cp contents/Restore.plist iPhone17,3_26.1_23B85_Restore/
```

---

## Step 5: Patch AVPBooter.vresearch1.bin

Patch the system's AVPBooter to bypass image4 signature verification:

1. Open `/System/Library/Frameworks/Virtualization.framework/Resources/AVPBooter.vresearch1.bin` in IDA Pro
2. Use "Text-search (slow!)" to search for `0x4447`
3. Find `image4_validate_property_callback`
4. Patch the function epilogue to always return 0

Reference: https://gist.github.com/steven-michaud/fda019a4ae2df3a9295409053a53a65c#iboot-stage-0-avpbootervmapple2binorg

---

## Step 6: Patch Firmware Components

All patches use the pattern: extract IM4P → patch raw binary → repack to IM4P.

### iBSS (Firmware/dfu/iBSS.vresearch101.RELEASE.im4p)
```python
# Bypass image4_validate_property_callback
patch(0x9D10, 0xd503201f)   # nop
patch(0x9D14, 0xd2800000)   # mov x0, #0
```

### iBEC (Firmware/dfu/iBEC.vresearch101.RELEASE.im4p)
```python
# Bypass image4_validate_property_callback
patch(0x9D10, 0xd503201f)   # nop
patch(0x9D14, 0xd2800000)   # mov x0, #0
# Patch boot-args: "serial=3 -v debug=0x2014e %s"
patch(0x122d4, 0xd0000082)  # adrp x2, #0x12000
patch(0x122d8, 0x9101c042)  # add x2, x2, #0x70
patch(0x24070, "serial=3 -v debug=0x2014e %s")
```

### LLB (Firmware/all_flash/LLB.vresearch101.RESEARCH_RELEASE.im4p)
```python
# Bypass image4_validate_property_callback
patch(0xA0D8, 0xd503201f)   # nop
patch(0xA0DC, 0xd2800000)   # mov x0, #0
# Patch boot-args: "serial=3 -v debug=0x2014e %s"
patch(0x12888, 0xD0000082)  # adrp x2, #0x12000
patch(0x1288C, 0x91264042)  # add x2, x2, #0x990
patch(0x24990, "serial=3 -v debug=0x2014e %s")
# SSV bypass (allow edited rootfs + snaputil)
patch(0x2BFE8, 0x1400000b)
patch(0x2bca0, 0xd503201f)
patch(0x2C03C, 0x17ffff6a)
patch(0x2fcec, 0xd503201f)
patch(0x2FEE8, 0x14000009)
# Unknown patch, bypass panic
patch(0x1AEE4, 0xd503201f)  # nop
```

### TXM (Firmware/txm.iphoneos.research.im4p)
```python
# Allow binaries not in trustcache
patch(0x2c1f8, 0xd2800000)  # FFFFFFF0170301F8
patch(0x2bef4, 0xd2800000)  # FFFFFFF01702FEF4
patch(0x2c060, 0xd2800000)  # FFFFFFF017030060
```

### Kernelcache (kernelcache.research.vphone600)
```python
# Bypass SSV
patch(0x2476964, 0xd503201f)  # _apfs_vfsop_mount
patch(0x23cfde4, 0xd503201f)  # _authapfs_seal_is_broken
patch(0xf6d960, 0xd503201f)   # _bsd_init
```

### IM4P repack workflow
```bash
# Extract raw from IM4P
img4 -i firmware.im4p -o firmware.raw
# OR for kernelcache/TXM (preserves PAYP):
pyimg4 im4p extract -i firmware.im4p -o firmware.raw

# ... apply patches to firmware.raw ...

# Repack to IM4P (simple components):
img4tool -c firmware.im4p -t <tag> firmware.raw

# Repack to IM4P (components with PAYP structure like kernel, TXM):
pyimg4 im4p create -i firmware.raw -o firmware.im4p -f <tag> --lzfse
# Then manually append the PAYP structure from the original IM4P
# and fix the outer size field (bytes 2-5, big-endian)
```

---

## Step 7: Build libirecovery with vresearch101 support

The stock libirecovery doesn't know about vresearch101ap. Use the patched fork:
```bash
git clone https://github.com/wh1te4ever/libirecovery.git
cd libirecovery
./autogen.sh
make
sudo make install
```

---

## Step 8: Restore Firmware

Start the VM in DFU mode, then restore:
```bash
# Start super-tart-vphone VM (it will enter DFU mode)
# Then in another terminal:
idevicerestore -e -y ./iPhone17,3_26.1_23B85_Restore
```

After restore completes, the VM reboots but will panic because Cryptex files are missing. This is expected — proceed to Step 9.

---

## Step 9: SSH Ramdisk Boot (Fix Missing Cryptex)

### Fetch SHSH and create IM4M
```bash
idevicerestore -e -y ./iPhone17,3_26.1_23B85_Restore -t
mv shsh/[ECID]-iPhone99,11-26.1.shsh shsh/[ECID]-iPhone99,11-26.1.shsh.gz
gunzip shsh/[ECID]-iPhone99,11-26.1.shsh.gz
pyimg4 im4m extract -i shsh/[ECID]-iPhone99,11-26.1.shsh -o vphone.im4m
```

### Build IMG4 files for ramdisk boot
For each component, sign the patched IM4P with the IM4M:
```bash
# iBSS
img4 -i iBSS.vresearch101.RELEASE.im4p -o Ramdisk/iBSS.vresearch101.RELEASE.img4 -M vphone.im4m

# iBEC
img4 -i iBEC.vresearch101.RELEASE.im4p -o Ramdisk/iBEC.vresearch101.RELEASE.img4 -M vphone.im4m

# SPTM
img4 -i Firmware/sptm.vresearch1.release.im4p -o Ramdisk/sptm.vresearch1.release.img4 -M vphone.im4m -T sptm

# DeviceTree
img4 -i Firmware/all_flash/DeviceTree.vphone600ap.im4p -o Ramdisk/DeviceTree.vphone600ap.img4 -M vphone.im4m -T rdtr

# SEP
img4 -i Firmware/all_flash/sep-firmware.vresearch101.RELEASE.im4p -o Ramdisk/sep-firmware.vresearch101.RELEASE.img4 -M vphone.im4m -T rsep

# TXM (use pyimg4 for signing)
pyimg4 img4 create -p txm.im4p -o Ramdisk/txm.img4 -m vphone.im4m

# Kernel
pyimg4 img4 create -p krnl.im4p -o Ramdisk/krnl.img4 -m vphone.im4m

# Ramdisk + Trustcache (build custom ramdisk with SSH tools, re-sign binaries with ldid)
pyimg4 img4 create -p ramdisk1.dmg.im4p -o Ramdisk/ramdisk.img4 -m vphone.im4m
pyimg4 img4 create -p trustcache.im4p -o Ramdisk/trustcache.img4 -m vphone.im4m
```

### Boot with ramdisk
Put the VM in DFU mode, then run:
```bash
#!/bin/zsh
irecovery -f Ramdisk/iBSS.vresearch101.RELEASE.img4
irecovery -f Ramdisk/iBEC.vresearch101.RELEASE.img4
irecovery -c go

sleep 1
irecovery -f Ramdisk/sptm.vresearch1.release.img4
irecovery -c firmware

irecovery -f Ramdisk/txm.img4
irecovery -c firmware

irecovery -f Ramdisk/trustcache.img4
irecovery -c firmware
irecovery -f Ramdisk/ramdisk.img4
irecovery -c ramdisk
irecovery -f Ramdisk/DeviceTree.vphone600ap.img4
irecovery -c devicetree
irecovery -f Ramdisk/sep-firmware.vresearch101.RELEASE.img4
irecovery -c firmware
irecovery -f Ramdisk/krnl.img4
irecovery -c bootx
```

Wait for the Minecraft Creeper face to appear. Check System Information > USB for "iPhone Research...". Then connect:
```bash
iproxy 2222 22 &
ssh root@127.0.0.1 -p2222
# password: alpine
```

### Rename root snapshot (allows rootfs modification)
```bash
mount_apfs -o rw /dev/disk1s1 /mnt1
snaputil -l /mnt1
# Note the hash, then:
snaputil -n com.apple.os.update-<HASH> orig-fs /mnt1
umount /mnt1
```

### Install Cryptex files
```bash
# On the host Mac, decrypt the Cryptex AEA:
ipsw fw aea --key iPhone17,3_26.1_23B85_Restore/043-54303-126.dmg.aea
# Use the output key:
aea decrypt -i 043-54303-126.dmg.aea -o CryptexSystemOS.dmg -key-value '<key>'
cp 043-54062-129.dmg CryptexAppOS.dmg

# Mount both:
hdiutil attach -mountpoint CryptexSystemOS CryptexSystemOS.dmg -owners off
hdiutil attach -mountpoint CryptexAppOS CryptexAppOS.dmg -owners off

# SSH into VM and prepare:
ssh root@127.0.0.1 -p2222
mount_apfs -o rw /dev/disk1s1 /mnt1
rm -rf /mnt1/System/Cryptexes/App /mnt1/System/Cryptexes/OS
mkdir -p /mnt1/System/Cryptexes/App /mnt1/System/Cryptexes/OS
exit

# Copy Cryptex files (takes ~3 minutes):
scp -r -P 2222 CryptexSystemOS/. root@127.0.0.1:/mnt1/System/Cryptexes/OS
scp -r -P 2222 CryptexAppOS/. root@127.0.0.1:/mnt1/System/Cryptexes/App

# Create symlinks:
ssh root@127.0.0.1 -p2222
ln -sf ../../../System/Cryptexes/OS/System/Library/Caches/com.apple.dyld /mnt1/System/Library/Caches/com.apple.dyld
ln -sf ../../../../System/Cryptexes/OS/System/DriverKit/System/Library/dyld /mnt1/System/DriverKit/System/Library/dyld
```

### Patch seputil (fix gigalocker lookup)
```bash
# Grab from VM, patch byte at 0x1B3F1 to "AA", re-sign with ldid, push back
# This makes seputil always look for AA.gl instead of a UUID-based .gl file
# Also rename the actual gigalocker file:
mount_apfs -o rw /dev/disk1s3 /mnt3
mv /mnt3/*.gl /mnt3/AA.gl
```

### Patch launchd_cache_loader
```bash
# Grab from VM, patch offset 0xB58 to 0xd503201f (nop), re-sign, push back
# This applies launchd_unsecure_cache=1 so modified launchd.plist loads
```

### Install iosbinpack64 (bash, dropbear SSH, etc.)
```bash
# SCP iosbinpack64.tar to VM, extract to /mnt1
# Set up LaunchDaemons for bash, dropbear, trollvnc
# Inject them into /System/Library/xpc/launchd.plist
```

### Install Metal support
```bash
# Copy /System/Library/Extensions/AppleParavirtGPUMetalIOGPUFamily.bundle
# from a PCC virtual machine into the vphone rootfs at the same path.
# Note: libAppleParavirtCompilerPluginIOGPUFamily.dylib inside the bundle
# references a dylib missing from iPhone 16 dyld_shared_cache — this dylib
# must be reverse-engineered from the PCC's dyld_shared_cache and rebuilt.
```

### Halt and reboot normally
```bash
ssh root@127.0.0.1 -p2222
halt
```

---

## Step 10: Normal Boot

Start the VM normally with super-tart-vphone. You should see the iOS setup screen with a background. Connect via:
```bash
iproxy 2222 22 &
ssh root@127.0.0.1 -p2222
```

### Touch interaction
- **macOS Tahoe 26.x**: Touch works natively via `VZVirtualMachineView`
- **macOS Sequoia 15.x**: Requires the custom `VirtualMachineView` class (see `contents/ScreenSharingVNC.swift` in the writeup repo) that overrides mouse events and translates them to multi-touch events via private `_VZMultiTouchEvent` / `_VZTouch` APIs

---

## Quick Reference: Key Files & Paths

| Item | Path |
|---|---|
| AVPBooter (bootrom) | `/System/Library/Frameworks/Virtualization.framework/Resources/AVPBooter.vresearch1.bin` |
| AVPSEPBooter (SEPROM) | `/System/Library/Frameworks/Virtualization.framework/Versions/A/Resources/AVPSEPBooter.vresearch1.bin` |
| VM storage | `~/.tart/vms/vphone/` (disk.img, nvram.bin, SEPStorage) |
| super-tart-vphone source | https://github.com/wh1te4ever/super-tart-vphone |
| Patched libirecovery | https://github.com/wh1te4ever/libirecovery |
| Writeup + plists | https://github.com/nicoskye/super-tart-vphone-writeup |

## Quick Reference: Patch Offsets Summary

| Component | Offset | Patch | Purpose |
|---|---|---|---|
| iBSS | 0x9D10-0x9D14 | nop + mov x0,#0 | Bypass image4 sig verify |
| iBEC | 0x9D10-0x9D14 | nop + mov x0,#0 | Bypass image4 sig verify |
| iBEC | 0x122D4-0x24070 | adrp+add+string | Boot-args serial debug |
| LLB | 0xA0D8-0xA0DC | nop + mov x0,#0 | Bypass image4 sig verify |
| LLB | 0x12888-0x24990 | adrp+add+string | Boot-args serial debug |
| LLB | 0x2BFE8-0x2FEE8 | various | SSV bypass for rootfs edit |
| LLB | 0x1AEE4 | nop | Bypass panic |
| TXM | 0x2c1f8, 0x2bef4, 0x2c060 | mov x0,#0 | Skip trustcache check |
| Kernel | 0x2476964 | nop | SSV: _apfs_vfsop_mount |
| Kernel | 0x23cfde4 | nop | SSV: _authapfs_seal_is_broken |
| Kernel | 0xf6d960 | nop | SSV: _bsd_init |
| seputil | 0x1B3F1 | "AA" | Hardcode gigalocker name |
| launchd_cache_loader | 0xB58 | nop | Allow modified launchd.plist |

> **Note:** These offsets are specific to cloudOS/iOS 26.1 (23B85). Different firmware versions will have different offsets — you must re-analyze in IDA Pro.
