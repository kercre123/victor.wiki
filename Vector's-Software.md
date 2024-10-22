## Notable Partitions
(post-ABOOT. see [Chain of Security](Chain-of-Security) for what happens pre-kernel)
- boot_a, system_a
- boot_b, system_b
- recovery, recoveryfs
- emr
- oem
- switchboard
- userdata

* When first booted from the factory, Vector will boot into recovery (this is also known as factory OS). This OS is quite old and basic.
* Recovery allows the user to download an OTA update to the `a` slot. It then sets this active.
* The `b` slot is used for OTA updates. Vector will download updates to the inactive slot, then set it active, then reboot.
* `emr` contains Vector's "electronic medical record". Contains ESN, hardware version, and calibration data.
* `oem` is an ext4 partition mounted at /factory which contains the bot's cloud keys and calibration logs.
* `userdata` contains user data, like faces and pictures. 'The keys to this file system are stored in a blob within
“switchboard” but are encoded and decoded by a TrustZone key manager (which uses the
processor’s secret key). This file system can only be read by the MPU that created it.'
  * recovery doesn't mount userdata, it just uses a tmpfs.

## OS
- Linux 3.18.66 ([msm-3.18 source](https://git.codelinaro.org/clo/la/kernel/msm-3.18/-/tree/caf_migration/kernel.lnx.3.18.r31-rel?ref_type=heads))
- arm-linux-gnueabi
- Yocto Jethro (2.0.3)
- Built with GCC 4.9.3
- Yocto code: [vicos-oelinux](https://github.com/kercre123/vicos-oelinux)
- Tree used to build the recovery OS: https://github.com/kercre123/vicos-oelinux/tree/6886825
  - note that `master` has many more patches
- prod recoveryfs dump: https://wire.my.to/RECOVERYFS.bin.gz
- ASLR is enabled (1), there is no NX bit

## `victor`
- Originally a fork of `cozmo`
- Everything is C++, except for a couple Go programs and a couple Python scripts
- `vic-engine`: Vision, behavior
- `vic-anim`: Audio processing, showing animations, text to speech
- `vic-robot`: Abstracts communication with the bodyboard and IMU
- `vic-switchboard`: BLE stuff
- `vic-gateway`: SDK stuff
- `vic-cloud`: Handles sending voice, jdocs, and token requests to the cloud