# tsm4-Firmware-Dump

Firmware partition dumps and CDN download links for the **Telstra Smart Modem 4** (Sagemcom F5988TA "Mongoose").

> **Looking for the root exploit?** See [Telstra-smart-modem-4-root-shell-access](https://github.com/maxinethevaccine/Telstra-smart-modem-4-root-shell-access)

## Device Info

| Field | Value |
|-------|-------|
| Model | Sagemcom F5988TA |
| Marketing Name | Telstra Smart Modem 4 |
| SoC | Qualcomm SDX75 (5G) |
| WiFi | QCN9224 (WiFi 7, 802.11be) |
| OS | OpenWrt 22.03.5 |
| Kernel | Linux 5.15.149 aarch64 |
| Storage | 7.5GB eMMC (mmcblk0, 69+ partitions) |
| Root FS | SquashFS v4 (xz, NOT encrypted) via dm-linear |
| Overlay | ext4 on dm-crypt (aes-xts-plain64) |
| Boot | A/B slot scheme (slot _a / slot _b) with `abctl` |

## Firmware Download Links

Telstra's CDN only keeps the latest firmware — older versions are removed when a new one ships.

### Gateway Firmware (F5988TA)

| Version | MR | CDN URL | Size |
|---------|-----|---------|------|
| **1.0.51A** | MR5 | `http://fwstore.ipv4.bdms.telstra.net/sagem_mongoose/sgpe1tl0107aa-1.0.51_MR5.0/sgpe1tl0107aa-1.0.51a-22.03.5-F5988TA-full-update.enc.sec.sig.bin` | 197 MB |

### WiFi Booster Firmware (WE7202242-TA)

| Model | Version | CDN URL | Size |
|-------|---------|---------|------|
| WE7202242-TA | 3.00.07 | `http://fwstore.bdms.telstra.net/booster3/WE7202242-TA_3.00.07_07.bin` | 29 MB |
| WE7202242-TA | **3.00.09** | `http://fwstore.bdms.telstra.net/booster3/WE7202242-TA_3.00.09_09.bin` | 30 MB |

### CDN URL Pattern

```
http://fwstore.ipv4.bdms.telstra.net/sagem_mongoose/<basecode>-<version>_MR<n>.0/<basecode>-<version>a-22.03.5-F5988TA-full-update.enc.sec.sig.bin
```

The CDN is on Akamai and publicly accessible (no authentication required). `basecode` = `sgpe1tl0107aa` for 1.0.51A.

## Firmware Format: GSDF

The firmware uses a nested container format:

```
GSDF 10 (outer envelope)
├── RSA signature (Sagemcom GTW Devices Sign Firmware CA)
├── AES encrypted payload (EGSDF10 header)
│   └── Decrypted via TrustZone: key-mgmt get_key -> scos-duk decrypt -> egsdf-gui-decrypt
│       └── SquashFS image
│           └── ZIP (Android OTA format)
│               └── system.img (another GSDF)
│                   └── SquashFS rootfs (at byte offset 19556352)
```

Decryption requires the modem's own TrustZone (Qualcomm QSEE) — keys are hardware-bound and cannot be extracted.

The upgrade path: `recovery --update_package=<zip>` writes to the inactive A/B slot, then `abctl` toggles the active slot.

**Note:** `egsdf-gui-decrypt -o` — the `-o` flag is the byte **offset** into the GSDF file, NOT an output path. It decrypts in-place. Return code 64 = success (header size), 0 or 255 = failure.

## Version Comparison: 1.0.42A (MR4) vs 1.0.51A (MR5)

Mostly WiFi/mesh updates. Security stack unchanged.

| Area | Changes |
|------|---------|
| WiFi/Mesh | Airties agent updated, WiFi Doctor cloud URLs changed, mesh steering improvements |
| 5G/Cellular | eSIM profile handling, cellular interface updates |
| TR-069 | Minor CWMP parameter additions, no security fixes |
| Security | `ssl_cn_verification` still `false`, same TLS config, no certificate pinning added |
| DumaOS | Container package updated |
| OpenWrt | Same base (22.03.5), kernel 5.15.149 unchanged |

## Partition Dumps (1.0.42A)

| File | Size | Description |
|------|------|-------------|
| `rootfs.squashfs` | 81M | Root filesystem (squashfs v4, xz compressed) |
| `boot.img` | 10M | Linux kernel + initramfs |
| `modem_p55.img.part_*` | 300M (split) | 5G/WiFi cellular firmware (reassemble with `cat`) |
| `xbl_p10.img` | 3.5M | Qualcomm XBL bootloader |
| `tz_p12.img` | 4M | TrustZone firmware |
| `qhee_p34.img` | 2M | Qualcomm Hypervisor (QHEE) |
| `abl_p36.img` | 1M | Android Boot Loader |
| `uefi_p38.img` | 5M | UEFI firmware |
| `keymaster_p49.img` | 512K | Keymaster (hardware crypto) |

**Not included** (contain device-specific serial, MAC, WiFi keys, password hashes):
- `overlay.tar.gz` / `persistent_p64.img`
- `system_p57.img` (redundant — rootfs sits at sector offset 38192)

### Reassemble Split Images

```sh
cd firmware
cat modem_p55.img.part_* > modem_p55.img
sha256sum -c SHA256SUMS
```

## Partition Map (eMMC GPT)

```
mmcblk0p10  xbl       (XBL bootloader)
mmcblk0p12  tz        (TrustZone)
mmcblk0p34  qhee      (Hypervisor)
mmcblk0p36  abl       (Android Boot Loader)
mmcblk0p38  uefi      (UEFI)
mmcblk0p49  keymaster (Crypto)
mmcblk0p55  modem     (5G/WiFi)
mmcblk0p57  system    (rootfs via dm-linear @ sector 38192)
mmcblk0p59  systemrw  (overlay via dm-crypt aes-xts-plain64)
mmcblk0p64  persist   (persistent config)
```

Full partition map with sizes and A/B slots: [docs/partition_map.txt](docs/partition_map.txt)

## Related

- **Root exploit:** [Telstra-smart-modem-4-root-shell-access](https://github.com/maxinethevaccine/Telstra-smart-modem-4-root-shell-access) — CWE-295 exploit to get a root shell on the TSM4

## Disclaimer

This project is for **educational and security research purposes only**. Use it only on devices you own. The authors are not responsible for any misuse or damage.

## License

GPL-3.0 — see [LICENSE](LICENSE)
