# Galaxy Book Go scripts: moved

The Galaxy Book Go scripts, systemd units and the initramfs hook live in
[xbill9/kernel_vibe_coding, `arm/galaxy-book-go/`](https://github.com/xbill9/kernel_vibe_coding/tree/main/arm/galaxy-book-go)
since 2026-11-27:

- [`scripts/`](https://github.com/xbill9/kernel_vibe_coding/tree/main/arm/galaxy-book-go/scripts): `gbgo-dtb-patch`, `gbgo-dtb-audio.py`, `09_galaxy-book-go`, `gbgo-boot-verify`, `gbgo-usbc-power` and the rest
- [`system/`](https://github.com/xbill9/kernel_vibe_coding/tree/main/arm/galaxy-book-go/system): systemd units, udev rule, logind, wireplumber and zram settings
- [`initramfs/`](https://github.com/xbill9/kernel_vibe_coding/tree/main/arm/galaxy-book-go/initramfs): `gbgo-firmware` hook

The copies that were here are in this repo's git history up to commit `2459aef`.
