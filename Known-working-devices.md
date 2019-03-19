# Known working devices

## Internal cards

| Vendor   | Model|Driver|
|----------|------|------|
| Qualcomm | Atheros AR9287|ath9k|
| Qualcomm | Atheros AR9565|ath9k|
| Qualcomm | QCA6174       |ath10k|
## Wireless Adapters

| Vendor   | Model         | Interface | 802.11 Std | Bands | Bandwidth | Tested OS   | Driver/Firmware | P2P | TDLS |
|----------|---------------|-----------|------------|-------|-----------|-------------|-----------------|----|------|
| TP-LINK  | TL-WN722N     | USB       | 802.11n    | 2.4G  | 150Mbps   | Linux 4.4+  | ath9k_htc (nl80211) + firmware-atheros | GO, client | |
| Intel    | 7260 (rev 63) | PCI       | 802.11ac   | 2.4G, 5G | 867Mbps   | Linux 4.4+  | iwlmvm/iwlwifi (nl80211) + firmware-iwlwifi | GO, client, device | |
| Alfa     | AWUS036NHA    | USB       | 802.11n    | 2.4G  | 150Mbps   | Linux 4.9   |   ath9k_htc (nl80211) + firmware-atheros | GO, client, device | |

## Phones

| Vendor   | Model         | OS           | Source       | Sink | Multi-modes |
|----------|---------------|--------------|--------------|------|-------------|
| HTC      | HTC 10        | Android 6, 7 | ✓ (built-in) | ✓ (WiFi-Display and Miracast Player app from Google Play) | ✓ |
| Motorola | Moto X (2013) | Android 5.1  | ✓ (built-in) | ✓ (WiFi-Display and Miracast Player app from Google Play) | ✓ |
| Samsung  | Galaxy IV     | Android 5.0.5  | ✓ (built-in) | ✓ (WiFi-Display and Miracast Player app from Google Play) | ✓ |
* Multi-modes means the wireless adapter can do Internet surfing and miracast projecting simultaneously.

## TVs

| Vendor   | Model         | OS           | Source | Sink | 
|----------|---------------|--------------|--------|------|
| Xiaomi   | Mi TV (?)     | Android (?)  |        |  ✓   |

## OS

| Vendor   | Model         | OS           | Source | Sink |
|----------|---------------|--------------|--------|------| 
|Microsoft | 10            |Windows       |✓ (built-in)|✓ (built-in Connect app) | 
|*Nix      |               |Ubuntu/Arch/Fedora|✓ miraclecast| miraclecast |
|arm       |[[raspberry pi 3]]|archarm           |✓ miraclecast| miraclecast | 
