**Unofficial test image with Wi-Fi for the TP-Link RE700X (EU v1.0).**

Official OpenWrt images for the RE700X still have Wi-Fi disabled, until an
ath11k memory fix is accepted upstream
([patch on linux-wireless](https://lore.kernel.org/all/20260930165052.4998-1-eduard.hart@etik.com/)).
This image is official OpenWrt `main` (`c943fbc8`, 2026-12-17) plus two
patches, see `upstream-pr-23982/wifi-on-main/` in this repo:

- ath11k: smaller DP rings on low-memory systems (mac80211 patch 957), so both
  radios fit in 256 MB of RAM
- both radios enabled (2.4 GHz IPQ5018, 5 GHz QCN6122), WLAN 2.4G/5G LEDs

Includes LuCI (German and English).

**Tested on hardware:** sysupgrade over an older image and again over itself,
boots from both flash slots, both radios up with the correct board files,
WLAN LEDs work, settings kept. Long-term use under load is still being tested.

**Which file:**
| File | Use |
|---|---|
| `re700x-prtest-sysupgrade.bin` | you already run OpenWrt: LuCI → System → Backup / Flash Firmware, or `sysupgrade` |
| `re700x-prtest-factory-webflash.bin` | from the stock TP-Link firmware: its web UI → Firmware Upgrade |
| `re700x-prtest-recovery-initramfs.itb` | recovery via UART/TFTP only |

The Ethernet port is a DHCP client: after a fresh install the device gets
its address from your router. Wi-Fi is enabled but has no SSID set; configure
it in LuCI. This is a test build, not an official OpenWrt release; use at
your own risk. The stock bootloader has no button/TFTP recovery.
