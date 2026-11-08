# বাস্তবায়ন পরিকল্পনা: Obsidian Signal UI ও Soyealink SRT875-এর সম্পূর্ণ ফিচার সংযোজন

## লক্ষ্য ও উদ্দেশ্য

নেটিভ Android অ্যাপ (`E:\Develop\Software\Router\SRT875_App`) আপগ্রেড করে নিচের সুবিধাগুলো বাস্তবায়ন করা:

1. **নতুন প্রিমিয়াম অ্যাপের নাম ও ব্র্যান্ডিং:** সাধারণ `SRT875 Manager` নামটি পরিবর্তন করা।
2. **সম্পূর্ণ “Obsidian Signal” মিনিমালিস্ট Dark UI:** `e:\Develop\Software\Router\SRT875 DESIGN`-এর ডিজাইন অনুসরণ করা। এতে থাকবে `#101012` / `#131313` গভীর matte obsidian ব্যাকগ্রাউন্ড, `#18181B` / `#201F1F` উঁচু স্তরের কার্ড, `#30D158` / `#4EDEA3` signal green accent, পরিষ্কার Typography, ব্যবহারবান্ধব pill button এবং অপ্রয়োজনীয় ভিজ্যুয়াল উপাদানহীন নকশা।
3. **রাউটারের ওয়েবসাইটের সব ফিচার:** `e:\Develop\Software\Router\images`-এর Screenshot এবং সরাসরি Router Firmware (`192.168.8.1`) থেকে যাচাই করা সব ফিচার অ্যাপে যুক্ত করা। মূল ৪টি Tab মিনিমাল রাখা হবে, আর প্রতিটি Advanced Setting থাকবে সুন্দর Bottom Sheet ও Sub-card-এর মধ্যে।

---

## যেসব বিষয়ে সিদ্ধান্ত নেওয়া প্রয়োজন

> [!IMPORTANT]
> **১. অ্যাপের নাম নির্বাচন করুন:**
>
> ফোনের Home Screen ও অ্যাপের Header-এ কোন নামটি ব্যবহার করবেন?
> - **Option A (প্রস্তাবিত):** **Pocket 5G** — পরিচ্ছন্ন, আধুনিক; Apple/Nothing OS-এর মতো অনুভূতি।
> - **Option B:** **Obsidian MiFi** — Obsidian Signal Dark Theme-এর সঙ্গে সামঞ্জস্যপূর্ণ।
> - **Option C:** **Pulse 5G** — ছোট, আকর্ষণীয় ও High-tech।
> - **Option D:** **STC Pocket Control** — নির্দিষ্ট Carrier-কেন্দ্রিক নাম।
> - **Option E:** আপনার পছন্দের অন্য কোনো নাম।

> [!NOTE]
> **২. মাসিক Data Plan-এর সীমা (Dashboard Progress Bar-এর জন্য):**
>
> Dashboard-এর প্রধান অংশে `152.7 GB Used this month • 500 GB plan` দেখানোর জন্য ডিফল্ট মাসিক Data Limit কত রাখা হবে? যেমন **500 GB**, **1000 GB / Unlimited**। এই সীমা কি Settings থেকে পরিবর্তন করা যাবে?
>
> **প্রস্তাবনা:** ডিফল্ট 500 GB রাখা হবে এবং Settings থেকে পরিবর্তন করা যাবে।

> [!QUESTION]
> **৩. Advanced Security Feature কোথায় রাখা হবে?**
>
> Settings Tab-কে Screenshot-এর মতো পরিষ্কার রাখতে Advanced Networking Tool—যেমন RF Parameters, Network Mode 4G/5G Lock, Power/Reverse Charge, Fast Boot, DHCP & Static IP, Port Forwarding, Ping/Traceroute Diagnosis এবং Device Info/IMEI—কোথায় রাখা হবে?
>
> - **প্রস্তাবিত:** আগের ৪টি Tab-ই রাখা হবে—Dashboard, Devices, SMS, Settings। Advanced Module-গুলো Settings-এর ভেতর থেকে সুন্দর Bottom Sheet-এর মাধ্যমে খোলা যাবে।
> - বিকল্পভাবে, আলাদা পঞ্চম **Tools** Tab যোগ করা যেতে পারে।

---

## রাউটারের ওয়েবসাইটের সম্পূর্ণ ফিচার তালিকা
### ৭টি Category ও ২৮টি Module

Router Firmware-এর প্রতিটি Page (`config.xml`, `router_web_dump/js/*.js`) এবং `e:\Develop\Software\Router\images`-এর Screenshot বিশ্লেষণ করে নিচের ফিচারগুলো তালিকাভুক্ত করা হয়েছে।

| # | Web Category | Page / Feature | Screenshot Reference | Router API Endpoint ও Keys | অ্যাপে বাস্তবায়নের স্থান |
|---|---|---|---|---|---|
| 1 | **Home** | Internet Status (Mode, WAN IP, Subnet, Gateway, DNS, Uptime) | `home/status.png` | `/action/get_mgdb_params` (`rt_wwan_conn_info`, `device_uptime`, `mnet_operator_name`, `mnet_sysmode`) | যুক্ত হবে: Dashboard ও Network Details Sheet |
| 2 | **Home** | Wi-Fi Quick Status ও QR Code (2.4GHz ও 5GHz SSID, Password, QR) | `home/status.png` | `wifi_state_0..1`, `wifi_ssid_0..1`, `xmg_wifi_psk_0..1` | যুক্ত হবে: Settings-এর Wi-Fi Card ও QR Modal |
| 3 | **Home** | Connected Clients Table (Hostname, MAC, IP, Band, Uptime) | `home/status 2.png` | `/action/router_get_hosts_info` | যুক্ত হবে: Dashboard Preview ও Devices Tab |
| 4 | **SMS** | SMS Inbox / Outbox / Drafts / SIM | `sms/sms.png` | `/action/sms_get_sms_count`, `/action/sms_get_sms_list` (`smsbox`: 1=Inbox, 2=Outbox, 3=SIM, 4=Draft) | যুক্ত হবে: Box Switcher-সহ SMS Tab |
| 5 | **SMS** | OTP Extractor, Code Copy, SMS Send ও Delete | `sms/sms.png` | `/action/sms_send_sms_info`, `/action/sms_del_sms_info`, `/action/sms_read_sms_info` | যুক্ত হবে: এক ট্যাপে OTP Copy ও Delete-সহ SMS Tab |
| 6 | **Mobile Network** | Mobile Connection (Mobile Data ON/OFF ও Data Roaming ON/OFF) | `mobile network/mobile connection.png` | `/action/dialup_set_dataswitch` (`dialup_dataswitch`), `/action/dialup_set_roamswitch` (`dialup_roamswitch`) | যুক্ত হবে: Dashboard Toggle ও Settings |
| 7 | **Mobile Network** | Profile Management (APN) — Carrier APN দেখা/যোগ/সম্পাদনা, Auth, IPv4v6 | `mobile network/profile management.png` | `dialup_profile_default`, `/action/dialup_set_profile`, `/action/dialup_add_profile` | যুক্ত হবে: Settings → Cellular & APN Sheet |
| 8 | **Mobile Network** | Network Setting (4G/5G Mode Lock): `4G Only`, `5G/4G Auto`, `SA`, `NSA` | `mobile network/Network Setting.png` | `/action/mnet_set_prefer_net_mode` (`mnet_acqorder`: `"4g only"`, `"sa nsa"`, `"sa"`, `"nsa"`) | যুক্ত হবে: Dashboard/Settings Quick Selector |
| 9 | **Mobile Network** | RF Parameters (Signal Engineering): CA Info `B3+B1+B20`, RSRP, RSSI, RSRQ, SINR, Band, PCI | `mobile network/RF Parameters.png` | `/action/mnet_get_ca_list` এবং `mnet_rsrp`, `mnet_rssi`, `mnet_rsrq`, `mnet_sinr`, `mnet_wnw_band`, `mnet_wnw_pci` | যুক্ত হবে: Dashboard-এর Network Pill বা Settings-এ Tap করলে |
| 10 | **Mobile Network** | SIM PIN Management (SIM PIN চালু/বন্ধ/পরিবর্তন) | `mobile network/` | `/action/mnet_sim_pin_protect_set`, `/action/mnet_sim_pin_modify` | যুক্ত হবে: Settings → SIM Security |
| 11 | **Internet** | DHCP Server Config (Gateway IP `192.168.8.1`, Range `100-200`, Lease `86400s`) | `internet/DHCP.png` | `/action/router_set_dhcp_params` (`rt_dhcp_v4_gw`, `rt_dhcp_v4_start`, `rt_dhcp_v4_end`, `rt_dhcp_lease_time`) | যুক্ত হবে: Settings → LAN & DHCP Sheet |
| 12 | **Internet** | Static DHCP (IP-MAC Binding): ডিভাইসের জন্য নির্দিষ্ট IP সংরক্ষণ | `internet/Static DHCP.png` | `/action/router_set_ip_mac_bind_params` (`rt_obj_opt_type`: `add`/`modify`/`del`) | যুক্ত হবে: Devices Tab / LAN Settings |
| 13 | **Wi-Fi** | Wi-Fi Basic Settings: 2.4GHz ও 5GHz চালু/বন্ধ, SSID, Security Mode, Password, Visibility | `wifi/wifi basic settings.png` | `/action/wifi_set_basic_params` (`wifi_state_0..1`, `wifi_ssid_0..1`, `wifi_psk_0..1`, `wifi_broadcast_ssid_0..1`) | যুক্ত হবে: Settings Tab-এর Dual-Band Card |
| 14 | **Wi-Fi** | Wi-Fi Sleep Time: `30`, `60`, `120` মিনিট পর Auto-sleep অথবা `Disable` | `wifi/wifi advanced settings.png` | `/action/device_set_autosleep` (`device_as_switch`, `device_as_timer`) | যুক্ত হবে: Settings → Wi-Fi Advanced |
| 15 | **Wi-Fi** | Wi-Fi Advanced (2.4G ও 5G): 802.11 Mode `ax`, Channel, Bandwidth `80MHz`, Max Clients `16` | `wifi/wifi advanced settings 2.png` | `/action/wifi_set_advanced_params` (`wifi_80211_mode_*`, `wifi_channel_*`, `wifi_bandwidth_*`, `wifi_max_client_*`) | যুক্ত হবে: Settings → Wi-Fi Advanced |
| 16 | **Wi-Fi** | WPS (চালু/বন্ধ, PBC Push-Button Connect, PIN Connect, AP PIN) | `wifi/wps.png` | `/action/wifi_set_wps_status`, `/action/wifi_wps_connect`, `/action/wifi_set_wps_ap_pin_status` | যুক্ত হবে: Settings → WPS Quick Connect |
| 17 | **Wi-Fi** | Wi-Fi MAC Filter: Disable / Blacklist / Whitelist | `wifi/wifi Mac Filter.png` | `/action/wifi_set_macfilter_params` (`wifi_macfilter_mode`, `wifi_macfilter_deny_list`, `wifi_macfilter_accept_list`) | যুক্ত হবে: Devices Tab-এর 1-Tap Block ও Mode Switch |
| 18 | **Wi-Fi** | PMF (Protected Management Frames) | `wifi/` | `/action/wifi_set_basic_params` (`wifi_pmf_0..2`) | যুক্ত হবে: Settings → Wi-Fi Advanced |
| 19 | **Security** | Router MAC Filter: Hostname-সহ Firewall-level MAC Blacklist/Whitelist | `Security/mac filter.png` | `/action/router_set_macfilter_params` (`rt_macfilter_type`, `rt_macfilter_black_0..63`) | যুক্ত হবে: Devices Block Manager-এর সঙ্গে Sync করে |
| 20 | **Security** | IP Filter: LAN/WAN IP ও Port Firewall Rules | `Security/ip filter.png` | `/action/router_set_ipfilter_params` (`rt_ipfilter_type`, `rt_obj_opt_type`) | যুক্ত হবে: Settings → Security & Firewall Sheet |
| 21 | **Security** | Port Forwarding: WAN Port থেকে LAN IP:Port-এ TCP/UDP Rules | `Security/port forwarding.png` | `/action/router_set_portfwd_params` (`rt_obj_opt_type`: `add`/`del`/`modify`) | যুক্ত হবে: Settings → Security & Firewall Sheet |
| 22 | **Security** | DMZ ও WAN Ping: DMZ Host IP এবং WAN Ping চালু/বন্ধ | `Security/WAN Ping.png` | `/action/router_set_dmz_params`, `/action/router_set_wan_ping_params` | যুক্ত হবে: Settings → Security & Firewall Sheet |
| 23 | **Security** | Network Diagnosis (Ping, Traceroute, NSLookup) | `Security/` | `/action/exec_diag_ping`, `/action/exec_diag_tracert`, `/action/exec_diag_nslookup` | যুক্ত হবে: Settings → Diagnostic Tools Sheet |
| 24 | **Management** | Device Information ও Live CPU/RAM (IMEI, IMSI, MAC, Serial, SW/HW Version, CPU %, RAM MB, Uptime) | `management/device info.png` | `/action/get_device_state` এবং `device_imei`, `mnet_sim_imsi`, `ftm_device_mac`, `device_sn`, `device_software_version` | যুক্ত হবে: Settings → Device Info Card; এক ট্যাপে Copy |
| 25 | **Management** | Statistics ও Clear History (Upload GB, Download GB, Total GB, Reset) | `management/statistics.png` | `statistics_tx_bytes`, `statistics_rx_bytes`, `statistics_total_bytes`, `/action/statistics_clear_dsflow` | যুক্ত হবে: Dashboard Hero ও Settings Data Card |
| 26 | **Management** | System Admin (Admin Username ও Admin Password পরিবর্তন) | `management/syatem admin.png` | `/action/modify_username`, `/action/modify_password` (HMAC-MD5 hashed) | যুক্ত হবে: Settings → Router Access Card |
| 27 | **Management** | Power Settings (Reverse Charge) ও Fast Boot (USB-C Power Bank OTG ও দ্রুত Startup) | `management/power settings.png`, `fast boot.png` | `/action/device_set_otg` (`device_otg_switch`), `/action/pseudo_shutdown_set` (`device_pseudo_enable`) | যুক্ত হবে: Settings → Power & Boot Card |
| 28 | **Management** | Reboot, Factory Reset, SNTP Time, Firmware Check ও Operation Log | `management/Reboot & Reset.png`, `SNTP.png` | `/action/reboot`, `/action/reset`, `/action/ntp_set_ntp_timezone`, `/action/fota_detect_version`, `/action/get_user_log_ctx` | যুক্ত হবে: Dashboard/Settings Reboot ও Maintenance Sheet |

---

## Visual Architecture — “Obsidian Signal” Design System

```mermaid
flowchart TD
    subgraph BottomNav["Obsidian Signal Bottom Bar (#131313)"]
        T1["1. Dashboard"]
        T2["2. Devices"]
        T3["3. SMS"]
        T4["4. Settings"]
    end

    T1 --> D1["Top Status Bar: ROUTER SRT875 • [Battery 47%] • [• stc 4G+/5G]"]
    T1 --> D2["Hero Data Gauge: 179.09 GB Used • Progress Bar • Down/Up Split"]
    T1 --> D3["Connected Devices Preview Card (Safe-Lock & Quick Block)"]
    T1 --> D4["Tactile Controls: Cellular Data Switch • Network Mode Pill (4G/5G) • Restart Router"]
    D1 -. "Tap Signal Pill" .-> S_RF["Bottom Sheet: Live RF Parameters (CA Band B1+B3+B20, RSRP, SINR, RSRQ, PCI) & WAN IP"]

    T2 --> V1["Segmented Pill Toggle: [ Active (2) | Blocked (1) ]"]
    T2 --> V2["Micro Telemetry Cards: Wi-Fi Band & Security State (WPA2/WPA3)"]
    T2 --> V3["Device Cards: Hostname, Assigned IP, Hardware MAC, Lock/Block Pill"]
    T2 --> V4["Global MAC Filter Mode Switch (Blacklist / Whitelist / Off) + Manual Add MAC"]

    T3 --> M1["Search Bar + SIM Capacity Badge (79/100) + Box Filter (All / OTP / Outbox / Draft)"]
    T3 --> M2["Message Feed Cards with Automatic OTP Code Box & 1-Tap 'Copy Code'"]
    T3 --> M3["Swipe/Tap to Delete SMS + '+ New SMS' Composer Sheet"]

    T4 --> S1["Card 1: Dual-Band Wi-Fi (2.4GHz & 5GHz Enable, Edit SSID/Pass, Eye/Copy, Hide SSID, Sleep Timer, WPS)"]
    T4 --> S2["Card 2: Mobile Network (4G Only / 5G Auto Switch, Data Roaming, APN Profiles)"]
    T4 --> S3["Card 3: Hardware & Power (Reverse USB-C Charging Toggle, Fast Boot Toggle, CPU/RAM/IMEI Info)"]
    T4 --> S4["Card 4: Security, LAN & Diagnostics (DHCP, Static IP, Port Forwarding, Ping/Traceroute)"]
    T4 --> S5["Card 5: Router Access & Maintenance (Gateway IP, Change Admin Password, Reset Data Counter, Reboot, Factory Reset)"]
```

---

## প্রস্তাবিত পরিবর্তনসমূহ

### ১. Design System Resources (`res/values` ও `res/drawable`)

`DESIGN.md`-এ দেওয়া Color Palette, Typography ও Shape হুবহু বাস্তবায়ন করতে হবে।

**Color Palette:**

- `background` / `surface`: `#101012` / `#131313`
- `surface_low`: `#18181B` / `#1C1B1B`
- `surface_container`: `#201F1F`
- `surface_high`: `#2A2A2A`
- `surface_highest`: `#353534`
- `border`: `#26262B`
- `text_primary`: `#F4F4F5`
- `text_secondary`: `#8E8E93`
- `accent` / `secondary`: `#30D158` / `#4EDEA3`
- `danger`: `#FF453A` / `#FFB4AB`

**যেসব ফাইল পরিবর্তন করতে হবে:**

- `[MODIFY] colors.xml` — `app/src/main/res/values/colors.xml`
- `[MODIFY] themes.xml` — `app/src/main/res/values/themes.xml`
- `[MODIFY] strings.xml` — `app/src/main/res/values/strings.xml`

`res/drawable/`-এ Custom Drawable Shape যোগ করতে হবে: Pill Background, Squircle Icon Container, iOS-style Switch Track/Thumb, Segmented Tab Selector এবং সূক্ষ্ম 1dp Card Border।

### ২. সম্পূর্ণ Router API Layer (`com.soyealink.srt875.api`)

সব ২৮টি Router Module সমর্থন করার জন্য `RouterApiClient.kt` ও `RouterModels.kt` সম্প্রসারণ করতে হবে।

**[MODIFY] `RouterModels.kt`**

নিচের Model যোগ করতে হবে:

- `CaListResponse` (`mnet_ca_list`)
- `RfSignalInfo`
- `WifiConfig` — 2.4GHz ও 5GHz-এর State, SSID, Decrypted `xmg_wifi_psk_0..1`, Broadcast, Sleep Timer ও Max Clients
- `DhcpConfig`
- `StaticLeaseItem`
- `PortForwardRule`
- `DeviceDetailedInfo`
- `OperationLogItem`

**[MODIFY] `RouterApiClient.kt`**

নিচের Method যোগ করতে হবে:

- **Network ও RF:**
  - `getRfAndCaParameters()`
  - `setNetworkMode(mode: String)` — `"4g only"`, `"sa nsa"`, `"sa"`, `"nsa"`
  - `setDataRoaming(enable: Boolean)`

- **সম্পূর্ণ Wi-Fi Control:**
  - `getWifiConfig()`
  - `saveWifiBasicConfig(index, enabled, ssid, security, password, visible)`
  - `setWifiSleepTimer(minutesOrDisable: String)`
  - `setWifiAdvanced(...)`
  - `triggerWpsPbc()`

- **SMS Control:**
  - `getSmsList(box: Int, start: Int, end: Int)`
  - `deleteSms(indices: List<Int>, box: Int)`
  - `markSmsRead(index: Int, box: Int)`

- **Power ও System:**
  - `setReverseChargeOtg(enable: Boolean)`
  - `setFastBoot(enable: Boolean)`
  - `changeAdminPassword(oldPass: String, newPass: String)`
  - `factoryReset()`
  - `checkFirmwareUpdate()`

- **LAN, Firewall ও Diagnostics:**
  - `getDhcpSettings()`
  - `saveDhcpSettings(...)`
  - `runDiagnosticPing(domain: String)`

### ৩. Screen 1: মিনিমালিস্ট Dashboard (`DashboardFragment`)

` srt875_minimal_router_manager/screen.png`-এর ডিজাইন Pixel-for-pixel অনুসরণ করতে হবে।

**যেসব ফাইল পরিবর্তন করতে হবে:**

- `[MODIFY] fragment_dashboard.xml`
- `[MODIFY] DashboardFragment.kt`

**Dashboard-এর উপাদান:**

- **Top Header:** বাম পাশে `ROUTER SRT875`; ডান পাশে Interactive Battery Pill (`47%`) ও Network Pill (`• stc 4G+` / `5G`)।
- Network Pill-এ Tap করলে একটি সুন্দর Bottom Sheet খুলবে। সেখানে Live RF Parameters—CA Info `15MHz(B3)+20MHz(B1)+10MHz(B20)`, RSRP, RSSI, RSRQ, SINR, Band, PCI, WAN IP, DNS—এবং দ্রুত `4G Only / 5G Auto` Mode Switcher থাকবে।
- **প্রধান Data Metric:** বড় ও পরিষ্কার `179.1 GB` সংখ্যা; নিচে `Used this month • 500 GB plan`। Tap করলে Download/Upload-এর বিভাজন দেখা যাবে। নিচে থাকবে সরু 3dp Progress Bar।
- **Connected Devices Card:** Live Device Count `(2)`, Device Squircle Icon (Phone/Laptop), `This device • 192.168.8.x` ও `Safe` Pill। অন্য Device-এর পাশে `Block` Pill এবং Devices Tab-এ যাওয়ার `View All →` Link থাকবে।
- **নিচের Tactile Controls:**
  - **Cellular Data Card:** Live State Label (`Active • 4G+ / 5G`) ও iOS-style Green Toggle Switch।
  - **Restart Router:** সম্পূর্ণ প্রস্থের Tactile Outline Button।

### ৪. Screen 2: Devices ও Access Control (`DevicesFragment`)

`devices_access_control/screen.png`-এর ডিজাইন অনুসরণ করতে হবে।

**যেসব ফাইল পরিবর্তন করতে হবে:**

- `[MODIFY] fragment_devices.xml`
- `[MODIFY] item_client.xml`
- `[MODIFY] item_blocked_client.xml`
- `[MODIFY] DevicesFragment.kt`

**Devices Screen-এর উপাদান:**

- **Segmented Pill Bar:** `[ Active (2) | Blocked (1) ]` — Active ও Blocked List-এর মধ্যে Smooth Switching।
- **Micro Telemetry Row:** দুটি Dark Card-এ Active Wi-Fi Band/Clients এবং Security State (`WPA2/WPA3`) দেখাবে।
- **সমৃদ্ধ Device Card:** Squircle Device Icon, Online Dot-সহ Hostname, Connection Subtitle, `SAFE` Lock Pill (বর্তমান Phone/Laptop-এর জন্য) অথবা `Block` Pill।
- Card-এর ভেতরের Dark Box-এ বাম পাশে **Assigned IP** (`192.168.8.131`) এবং ডান পাশে **Hardware MAC** (`94:E6:F7:73:9D:35`) থাকবে।
- **MAC Address Filtering Card ও Manual Add:** Hardware Blacklist/Whitelist Mode-এর Global Toggle Switch এবং `+ Add Client via MAC` Button।

### ৫. Screen 3: SMS Messages ও OTP Extractor (`SmsFragment`)

`sms_messages/screen.png`-এর ডিজাইন অনুসরণ করতে হবে।

**যেসব ফাইল পরিবর্তন করতে হবে:**

- `[MODIFY] fragment_sms.xml`
- `[MODIFY] item_sms.xml`
- `[MODIFY] SmsFragment.kt`
- `[MODIFY] SmsAdapter.kt`

**SMS Screen-এর উপাদান:**

- **Header ও Search Row:** `Sms Messages` Title, `63 UNREAD` Pill, Search Input (`Search sender, code, text...`) এবং SIM Storage Pill (`79/100`)।
- **Filter Pill:** `All`, `OTP & Codes`, `Outbox`, `Drafts`।
- **Automatic OTP Detection Card:** Regex ব্যবহার করে Incoming Message থেকে স্বয়ংক্রিয়ভাবে ৪–৮ সংখ্যার Verification Code শনাক্ত করতে হবে। এরপর আলাদা Dark Box-এ `CODE 482910` এবং এক ট্যাপে Code Copy করার `Copy Code` Button দেখাতে হবে।
- **Delete ও Compose:** যেকোনো Message Card-এ Long-press অথবা Delete Icon ব্যবহার করে Router SIM থেকে SMS Delete করা যাবে। নিচে সম্পূর্ণ প্রস্থের `+ New SMS` Button থাকবে।

### ৬. Screen 4: Settings, Wi-Fi ও Advanced Router Controls (`SettingsFragment`)

`settings_wi_fi/screen.png`-এর ডিজাইন অনুসরণ করতে হবে। পাশাপাশি Router-এর বাকি সব Feature-এর জন্য Expandable Sheet যোগ করতে হবে।

**যেসব ফাইল পরিবর্তন করতে হবে:**

- `[MODIFY] fragment_settings.xml`
- `[MODIFY] SettingsFragment.kt`

**Card 1: Wi-Fi Networks (`Dual Band`)**

- **2.4 GHz Network (`STC-2.5G`):** Enable/Disable Switch, SSID/Password Edit করার Pencil Icon, Mask করা Password Row (`••••••••`), Live Show/Hide Eye Icon (Router থেকে আসল Password `xmg_wifi_psk_1` ব্যবহার করে দেখাবে) এবং এক ট্যাপে Copy করার Icon।
- **5.0 GHz Network (`STC-5G`):** Enable/Disable Switch, SSID/Password Edit করার Pencil Icon, Show/Hide Eye Icon (`xmg_wifi_psk_0`) ও Copy Icon।
- **Hide Network (SSID Broadcast):** Toggle Switch।
- **Wi-Fi Sleep Timer ও Advanced / WPS:** Button চাপলে Bottom Sheet খুলবে। সেখান থেকে Sleep Time `30m/60m/Disable`, Channel, Bandwidth `80MHz`, Max Clients `16` নির্ধারণ এবং **WPS Push-Button Connect** চালু করা যাবে।

**Card 2: Mobile Network ও Band Control**

- **Network Mode Selector:** `4G Only` ও `5G/4G Auto`-এর মধ্যে দ্রুত পরিবর্তন (`/action/mnet_set_prefer_net_mode`)।
- **Data Roaming:** Toggle Switch।
- **RF Signal / APN Profile:** দেখার ব্যবস্থা।

**Card 3: Power, Boot ও Device Hardware**

- **Reverse Charge (USB-C Power Bank):** Toggle Switch (`device_otg_switch`)।
- **Fast Boot:** Toggle Switch (`device_pseudo_enable`)।
- **Device Information ও Performance:** CPU %, RAM MB/Total, IMEI, IMSI, Serial Number ও MAC দেখাবে; প্রতিটির জন্য এক ট্যাপে Copy করার সুবিধা থাকবে।

**Card 4: Router Access ও Security**

- Gateway IP (`192.168.8.1`) ও Copy Option।
- Username (`admin`)।
- **Change Router Admin Password** Dialog।
- **App Login Credentials** Dialog।
- **LAN DHCP / Firewall / Ping Diagnosis** Tool।

**Card 5: Data Management ও Maintenance**

- Monthly Data Cycle Progress Bar।
- `Reset Monthly Data Counter` Button (`/action/statistics_clear_dsflow`)।
- `Restart Router` Button।
- `Factory Reset` Option — দুই ধাপে Confirmation নিতে হবে।

### ৭. Documentation Update (`build.md`)

**[MODIFY] `build.md`**

সম্পূর্ণ ২৮টি Module-এর API Reference Documentation-এ যুক্ত করতে হবে। বিশেষ করে নতুনভাবে পাওয়া নিচের Key ও Endpoint-গুলো অন্তর্ভুক্ত করতে হবে, যাতে `build.md` সম্পূর্ণ স্বয়ংসম্পূর্ণ থাকে:

- `xmg_wifi_psk_0..1` — Plaintext Wi-Fi Password Key
- `/action/mnet_get_ca_list`
- `/action/mnet_set_prefer_net_mode`
- `/action/device_set_autosleep`
- `/action/device_set_otg`
- `/action/pseudo_shutdown_set`

---

## Verification Plan

### Automated Build ও API Verification

1. `E:\Develop\Software\Router\SRT875_App` Directory-তে নিচের Command চালিয়ে Updated APK Compile করতে হবে এবং Kotlin/XML Compilation Error নেই তা যাচাই করতে হবে:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\build_apk.ps1
   ```

2. Live Router (`192.168.8.1`)-এ Read-only API Call চালিয়ে সব Data Model সঠিকভাবে Deserialize হচ্ছে কি না যাচাই করতে হবে।

### ফোনে Manual Verification

1. `E:\Develop\Software\Router\SRT875_App\bin\` থেকে নতুন APK Install করতে হবে।
2. চারটি Tab-ই Obsidian Signal Dark Design-এর সঙ্গে মিলছে কি না যাচাই করতে হবে।
3. নিচের Feature-গুলো পরীক্ষা করতে হবে:
   - এক ট্যাপে Wi-Fi Password দেখা ও Copy করা।
   - SMS থেকে OTP Copy করা।
   - 4G/5G Mode পরিবর্তন।
   - Reverse Charge Toggle।
   - Device Block/Unblock।
