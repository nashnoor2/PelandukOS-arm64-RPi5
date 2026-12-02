# PelandukOS 3.7.2 Melaka — Raspberry Pi 5 Image

Ready-to-boot persistent **PelandukOS 3.7.2 Melaka (`arm64`)** disk image for **Raspberry Pi 5**, built from `PelandukOS-3.7.2-Melaka-arm64.iso`.

---

## 1. Download

Download `PelandukOS-3.7.2-Melaka-rpi5-arm64.img.zst` from the [Releases page](https://github.com/nashnoor2/PelandukOS-arm64-RPi5/releases/tag/v3.7.2-rpi5).

Optional checksum verification:

```bash
# macOS
shasum -a 256 -c PelandukOS-3.7.2-Melaka-rpi5-arm64.img.zst.sha256

# Linux
sha256sum -c PelandukOS-3.7.2-Melaka-rpi5-arm64.img.zst.sha256
```

---

## 2. Flash to SD Card, USB, or NVMe

1. Open **Raspberry Pi Imager**.
2. Select **Raspberry Pi 5** under **Device**.
3. Under **Operating System**, select **Use custom** and choose `PelandukOS-3.7.2-Melaka-rpi5-arm64.img.zst` (Raspberry Pi Imager reads `.img.zst` directly — or decompress first with `zstd -d PelandukOS-3.7.2-Melaka-rpi5-arm64.img.zst` if using `dd` or another tool).
4. Select your storage drive and click **Next**.
5. **Skip OS customization** (user account and boot settings are already configured) and write the image.

---

## 3. First Boot & Default Login

1. Safely eject the drive, insert it into your Raspberry Pi 5, and power on.
2. On first boot, the root partition (`PELANDUKROOT`) automatically expands to use the full capacity of your drive.
3. The desktop boots automatically into the default account:
   - **Username:** `pelanduk`
   - **Password:** `pelanduk` (has `sudo` access)

Change the default password after booting:

```bash
passwd
```

---

## 4. Keeping the System Updated

```bash
sudo apt update && sudo apt upgrade
```
