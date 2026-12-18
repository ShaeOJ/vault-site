# ZombieOS v2 — Browser Flasher

You're about to flash a full factory image to your BitAxe. This **erases everything** currently on the device and replaces it with ZombieOS v2.

## Before you flash
- Pick the entry that matches **both your board and the role you want**:
  - **Gamma601** = single-chip BM1370 BitAxe Gamma board (5V)
  - **GT801 / GammaTurbo** = dual-chip BM1370 board (12V)
  - **Standalone** = normal single-miner firmware, connects to a pool directly
  - **Cluster Master** = owns the pool connection, distributes work to slaves over ESP-NOW
  - **Cluster Slave** = takes work from a master, never connects to a pool directly
- **Never flash a GT801 image to a Gamma601 (or vice versa)** — different voltage domains, this can damage the board.
- Connect the device via USB before clicking "Connect."

## After flashing
The device reboots on its own. Find it on your LAN (same WiFi setup flow as stock AxeOS) and open its web UI. Cluster slaves don't show a pool connection by design — they get work from the master over ESP-NOW instead.

Full downloads, checksums, and more detail: https://vault.undergroundroots.ca/zombieos.html
