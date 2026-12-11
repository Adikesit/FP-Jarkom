| Name | NRP | Kelas |
| --- | --- | --- |
| Muhammad Adinata Parikesit | 5025251041 | B |

> [!IMPORTANT]
> IP Prefix yang digunakan pada Praktikum Final ini adalah `192.191` (`192.191.0.0/22`), mengikuti alokasi prefix IP yang diberikan sebelumnya.

#### Put your GNS3 Project files & RouterOS Backup/Export (`.backup` / `.rsc`) here!

[Link Drive](https://drive.google.com/drive/folders/1DiVsyOv9PdHueOCUuxO1wXdm_MdhEt2D?usp=sharing)

---

## Topologi & Pemetaan Port

### Pemetaan Node

| Node | Peran | Implementasi Riil (Bagian B) | Di GNS3 (Bagian A) |
| --- | --- | --- | --- |
| **R1, R2, R3** | Router MikroTik, masing-masing melayani satu ruang | MikroTik RouterBOARD | `MikroTik-CHR` |
| **SW-Backbone** | Switch jaringan backbone | Switch Mercusys | `Switch` |
| **RhodesIsland** | Client Uji | PC LP | `netics-pc` |
| **Laterano** | Client Uji | PC LP | `netics-pc` |
| **Ursus** | Client Uji | PC LP | `netics-pc` |
| **SRV-Yan** | Server DNS (`named`) & HTTP (`nginx`), alamat tetap via DHCP static lease | Laptop kelompok (VM Ubuntu bridged) | `netics-pc` |
| **NAT1 / WAN ITS** | Uplink ke internet | Kabel ethernet WAN ITS (LP2) | `NAT1` |
| **Laptop** | Pengelolaan MikroTik melalui jaringan backbone | Laptop dari kelompok | - |

### Pemetaan Port

| Link | Ujung 1 | Ujung 2 |
| --- | --- | --- |
| **LAN RhodesIsland** | R1 `ether1` | PC RhodesIsland (`eth0`) |
| **Link R1–R2** | R1 `ether2` | R2 `ether2` |
| **Link R1–R3** | R1 `ether3` | R3 `ether3` |
| **Link R2–R3** | R2 `ether3` | R3 `ether2` |
| **LAN Ursus** | R2 `ether4` | PC Ursus (`eth0`) |
| **LAN SRV-Yan** | R3 `ether1` | SRV-Yan (`eth0`) |
| **LAN Laterano** | R3 `ether4` | PC Laterano (`eth0`) |
| **Backbone** | R1 `ether5`, R2 `ether5`, R3 `ether5` | SW-Backbone (`e0`, `e1`, `e2` / port bebas) |
| **NAT / WAN ITS** | R1 `ether4` | `NAT1` (`nat0`) / WAN ITS |

---

## BAGIAN A (Simulasi GNS3)

### 1. Simulasi dan Setup Topologi di GNS3

Topologi dibangun di GNS3 menggunakan `MikroTik-CHR` sebagai **R1–R3**, `netics-pc` sebagai client (**RhodesIsland**, **Ursus**, **Laterano**) dan **SRV-Yan**, `Switch` sebagai **SW-Backbone**, serta `NAT1` terhubung ke `R1 ether4`.

![Topologi GNS3](<!-- masukkan screenshot topologi GNS3 -->)

---

### 2. Perhitungan VLSM dan Tabel Alokasi Subnet

Blok induk: **`192.191.0.0/22`** (rentang `192.191.0.0` – `192.191.3.255`, total 1024 alamat).

#### a. Kebutuhan Alamat & Penentuan Prefix

1. **RhodesIsland (LAN):** 220 client + 1 gateway = **221 alamat**
   - $2^8 - 2 = 254 \ge 221 \implies n = 8$, prefix **`/24`**, subnet mask `255.255.255.0`
2. **Ursus (LAN):** 150 client + 1 gateway = **151 alamat**
   - $2^8 - 2 = 254 \ge 151 \implies n = 8$, prefix **`/24`**, subnet mask `255.255.255.0`
3. **Laterano (LAN):** 75 client + 1 gateway = **76 alamat**
   - $2^7 - 2 = 126 \ge 76 \implies n = 7$, prefix **`/25`**, subnet mask `255.255.255.128`
4. **Yan / SRV-Yan (LAN):** 20 client + 1 gateway = **21 alamat**
   - $2^5 - 2 = 30 \ge 21 \implies n = 5$, prefix **`/27`**, subnet mask `255.255.255.224`
5. **Backbone:** Minimal $2^{(n+1)}$ interface dengan $n = 3$ (jumlah MikroTik) $\implies 2^{(3+1)} = \mathbf{16\text{ interface}}$
   - $2^4 - 2 = 14 < 16$ (tidak cukup), sehingga dipilih $h = 5$: $2^5 - 2 = 30 \ge 16 \implies$ prefix **`/27`**, subnet mask `255.255.255.224`
6. **Link R1–R2 (Point-to-Point):** **2 alamat**
   - $2^2 - 2 = 2 \ge 2 \implies n = 2$, prefix **`/30`**, subnet mask `255.255.255.252`
7. **Link R1–R3 (Point-to-Point):** **2 alamat**
   - $2^2 - 2 = 2 \ge 2 \implies n = 2$, prefix **`/30`**, subnet mask `255.255.255.252`
8. **Link R2–R3 (Point-to-Point):** **2 alamat**
   - $2^2 - 2 = 2 \ge 2 \implies n = 2$, prefix **`/30`**, subnet mask `255.255.255.252`

#### b. Tabel Alokasi Subnet (diurutkan dari kebutuhan terbesar ke terkecil)

| No | Segmen | Kebutuhan Host | Prefix | Network Address | Broadcast Address | Pool DHCP |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **RhodesIsland** | 220 | `/24` | `192.191.0.0` | `192.191.0.255` | `192.191.0.21 - 192.191.0.254` |
| 2 | **Ursus** | 150 | `/24` | `192.191.1.0` | `192.191.1.255` | `192.191.1.21 - 192.191.1.254` |
| 3 | **Laterano** | 75 | `/25` | `192.191.2.0` | `192.191.2.127` | `192.191.2.21 - 192.191.2.126` |
| 4 | **Yan** | 20 | `/27` | `192.191.2.128` | `192.191.2.159` | `192.191.2.135 - 192.191.2.158` |
| 5 | **Backbone** | $\ge 2^{(3+1)} = 16$ | `/27` | `192.191.2.160` | `192.191.2.191` | `-` |
| 6 | **Link R1–R2** | 2 | `/30` | `192.191.2.192` | `192.191.2.195` | `-` |
| 7 | **Link R1–R3** | 2 | `/30` | `192.191.2.196` | `192.191.2.199` | `-` |
| 8 | **Link R2–R3** | 2 | `/30` | `192.191.2.200` | `192.191.2.203` | `-` |

> **Catatan Pool DHCP:**
> - **RhodesIsland, Ursus, Laterano:** menyisakan 20 alamat awal (`.1` untuk gateway, `.2–.20` dicadangkan untuk static).
> - **Yan:** gateway `192.191.2.129`, alamat tetap **SRV-Yan (static lease)** di **`192.191.2.130`** (di luar pool `192.191.2.135 - 192.191.2.158`, menyediakan 24 IP dinamis sehingga mencukupi kebutuhan $\ge 20$ host).

---

### 3. Konfigurasi Alamat Interface Router & Verifikasi Ping Backbone

#### Alokasi IP Interface Setiap Router

- **R1:**
  - `ether1` (LAN RhodesIsland): `192.191.0.1/24`
  - `ether2` (Link R1–R2): `192.191.2.193/30`
  - `ether3` (Link R1–R3): `192.191.2.197/30`
  - `ether4` (NAT1 / WAN ITS): DHCP Client
  - `ether5` (Backbone): `192.191.2.161/27`
- **R2:**
  - `ether2` (Link R1–R2): `192.191.2.194/30`
  - `ether3` (Link R2–R3): `192.191.2.201/30`
  - `ether4` (LAN Ursus): `192.191.1.1/24`
  - `ether5` (Backbone): `192.191.2.162/27`
- **R3:**
  - `ether1` (LAN Yan / SRV-Yan): `192.191.2.129/27`
  - `ether2` (Link R2–R3): `192.191.2.202/30`
  - `ether3` (Link R1–R3): `192.191.2.198/30`
  - `ether4` (LAN Laterano): `192.191.2.1/25`
  - `ether5` (Backbone): `192.191.2.163/27`

```rsc
# R1
/system identity set name=R1
/ip address
add address=192.191.0.1/24 interface=ether1 comment="LAN RhodesIsland"
add address=192.191.2.193/30 interface=ether2 comment="Link R1-R2"
add address=192.191.2.197/30 interface=ether3 comment="Link R1-R3"
add address=192.191.2.161/27 interface=ether5 comment="Backbone"

# R2
/system identity set name=R2
/ip address
add address=192.191.2.194/30 interface=ether2 comment="Link R1-R2"
add address=192.191.2.201/30 interface=ether3 comment="Link R2-R3"
add address=192.191.1.1/24 interface=ether4 comment="LAN Ursus"
add address=192.191.2.162/27 interface=ether5 comment="Backbone"

# R3
/system identity set name=R3
/ip address
add address=192.191.2.129/27 interface=ether1 comment="LAN Yan"
add address=192.191.2.202/30 interface=ether2 comment="Link R2-R3"
add address=192.191.2.198/30 interface=ether3 comment="Link R1-R3"
add address=192.191.2.1/25 interface=ether4 comment="LAN Laterano"
add address=192.191.2.163/27 interface=ether5 comment="Backbone"
```

**Bukti R1, R2, dan R3 saling ping melalui jaringan Backbone (`192.191.2.161` – `192.191.2.163`):**

![Ping Backbone R1-R2-R3](<!-- masukkan screenshot ping antar router lewat backbone -->)

---

### 4. Konfigurasi DHCP Server & Static Lease SRV-Yan

```rsc
# R1 - DHCP Server RhodesIsland
/ip pool add name=pool-rhodes ranges=192.191.0.21-192.191.0.254
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes disabled=no
/ip dhcp-server network add address=192.191.0.0/24 gateway=192.191.0.1 dns-server=192.191.2.130

# R2 - DHCP Server Ursus
/ip pool add name=pool-ursus ranges=192.191.1.21-192.191.1.254
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus disabled=no
/ip dhcp-server network add address=192.191.1.0/24 gateway=192.191.1.1 dns-server=192.191.2.130

# R3 - DHCP Server Laterano & Yan (dengan Static Lease SRV-Yan)
/ip pool
add name=pool-laterano ranges=192.191.2.21-192.191.2.126
add name=pool-yan ranges=192.191.2.135-192.191.2.158
/ip dhcp-server
add name=dhcp-laterano interface=ether4 address-pool=pool-laterano disabled=no
add name=dhcp-yan interface=ether1 address-pool=pool-yan disabled=no
/ip dhcp-server network
add address=192.191.2.0/25 gateway=192.191.2.1 dns-server=192.191.2.130
add address=192.191.2.128/27 gateway=192.191.2.129 dns-server=192.191.2.130
/ip dhcp-server lease
add server=dhcp-yan address=192.191.2.130 mac-address=<MAC_SRV_YAN> comment="Static Lease SRV-Yan"
```

![DHCP Server dan Static Lease SRV-Yan](<!-- masukkan screenshot DHCP leases -->)

---

### 5. Konfigurasi Dynamic Routing (OSPF)

- Tidak ada static route antar-router.
- Link antar-router (`R1-R2`, `R1-R3`, `R2-R3`) bertipe `ptp` (point-to-point).
- Interface LAN dan Backbone di-advertise sebagai `passive=yes`.
- Interface uplink (`R1 ether4`) tidak diikutkan dalam OSPF.

```rsc
# R1 - OSPF (RouterOS v7)
/routing ospf instance add name=ospf-inst router-id=1.1.1.1 originate-default=if-installed
/routing ospf area add name=backbone instance=ospf-inst area-id=0.0.0.0
/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether1,ether5 passive=yes

# R2 - OSPF (RouterOS v7)
/routing ospf instance add name=ospf-inst router-id=2.2.2.2
/routing ospf area add name=backbone instance=ospf-inst area-id=0.0.0.0
/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether4,ether5 passive=yes

# R3 - OSPF (RouterOS v7)
/routing ospf instance add name=ospf-inst router-id=3.3.3.3
/routing ospf area add name=backbone instance=ospf-inst area-id=0.0.0.0
/routing ospf interface-template
add area=backbone interfaces=ether2,ether3 type=ptp
add area=backbone interfaces=ether1,ether4,ether5 passive=yes
```

![Tabel Routing OSPF](<!-- masukkan screenshot /routing ospf neighbor dan /ip route -->)

---

### 6. Verifikasi Konektivitas Antar-Client

Pengujian `ping` antar-client (**RhodesIsland**, **Ursus**, **Laterano**, **SRV-Yan**) sebelum aturan firewall pembatasan diterapkan:

![Ping Antar Client](<!-- masukkan screenshot ping antar seluruh client -->)

---

### 7. Konfigurasi NAT (Masquerade) & Default Route OSPF pada R1

```rsc
# R1 - DHCP Client pada ether4 & Masquerade
/ip dhcp-client add interface=ether4 disabled=no
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade
```

Dengan `originate-default=if-installed` pada OSPF instance **R1**, default route `0.0.0.0/0` otomatis disebarkan ke **R2** dan **R3**.

![Verifikasi NAT dan Default Route di R1, R2, R3](<!-- masukkan screenshot default route & ping internet dari client -->)

---

### 8. Konfigurasi DNS Server (BIND9) & HTTP Server (NGINX) pada SRV-Yan

#### a. Konfigurasi BIND9 (`/etc/bind/`)

**`/etc/bind/named.conf.options`:**
```conf
options {
    directory "/var/cache/bind";
    forwarders {
        1.1.1.1;
        8.8.8.8;
    };
    dnssec-validation auto;
    listen-on-v6 { any; };
};
```

**`/etc/bind/named.conf.local`:**
```conf
zone "netics.org" {
    type master;
    file "/etc/bind/db.netics.org";
};
```

**`/etc/bind/db.netics.org`:**
```bind
$TTL    604800
@       IN      SOA     ns1.netics.org. admin.netics.org. (
                              2         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;
@       IN      NS      ns1.netics.org.
ns1     IN      A       192.191.2.130
www     IN      A       192.191.2.130
```

Validasi dan restart service:
```bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
sudo systemctl restart bind9
```

#### b. Konfigurasi NGINX (`/etc/nginx/sites-available/netics.org`)

```nginx
server {
    listen 80;
    server_name www.netics.org;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Aktifkan konfigurasi dengan symlink ke `sites-enabled`, uji `nginx -t`, lalu restart `nginx`.

![Verifikasi BIND9 dan NGINX di SRV-Yan](<!-- masukkan screenshot named-checkzone, nslookup, dan curl www.netics.org -->)

---

### 9. Distribusi Alamat DNS Server melalui DHCP

Alamat DNS server (`192.191.2.130`) telah didistribusikan pada `/ip dhcp-server network` di **R1**, **R2**, dan **R3** (lihat langkah 4). Setelah renew DHCP pada client, seluruh client dapat langsung me-resolve `www.netics.org` dan domain internet (melalui forwarder `1.1.1.1` / `8.8.8.8`).

![Verifikasi DNS pada Client](<!-- masukkan screenshot nslookup dan curl www.netics.org dari client -->)

---

### 10. Implementasi Firewall (Chain `forward`)

#### Tabel Policy Access

| No | Sumber -> Tujuan | Layanan | Action |
| --- | --- | --- | --- |
| 1 | Seluruh ruang -> SRV-Yan | DNS (UDP/TCP 53), HTTP (TCP 80), ICMP | **Accept** |
| 2 | RhodesIsland -> SRV-Yan | SSH (TCP 22) | **Accept** |
| 3 | Ruang lain -> SRV-Yan | Layanan selain di atas | **Drop** |
| 4 | Ursus -> seluruh tujuan selain SRV-Yan | Seluruh layanan | **Drop** |
| 5 | RhodesIsland dan Laterano -> Ursus | Seluruh layanan | **Accept** |

#### Konfigurasi Firewall pada R1, R2, dan R3

```rsc
# R3 - Melindungi SRV-Yan di sisi tujuan (192.191.2.130) & meneruskan Laterano -> Ursus
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="Stateful Accept"
add chain=forward connection-state=invalid action=drop comment="Drop Invalid"
add chain=forward dst-address=192.191.2.130 protocol=udp dst-port=53 action=accept comment="Rule 1: DNS UDP -> SRV-Yan"
add chain=forward dst-address=192.191.2.130 protocol=tcp dst-port=53 action=accept comment="Rule 1: DNS TCP -> SRV-Yan"
add chain=forward dst-address=192.191.2.130 protocol=tcp dst-port=80 action=accept comment="Rule 1: HTTP -> SRV-Yan"
add chain=forward dst-address=192.191.2.130 protocol=icmp action=accept comment="Rule 1: ICMP -> SRV-Yan"
add chain=forward src-address=192.191.0.0/24 dst-address=192.191.2.130 protocol=tcp dst-port=22 action=accept comment="Rule 2: RhodesIsland SSH -> SRV-Yan"
add chain=forward dst-address=192.191.2.130 action=drop log=yes log-prefix="DROP-SRV-YAN" comment="Rule 3: Drop selain rule di atas -> SRV-Yan"
add chain=forward src-address=192.191.2.0/25 dst-address=192.191.1.0/24 action=accept comment="Rule 5: Laterano -> Ursus"

# R2 - Membatasi Ursus (192.191.1.0/24) di sisi sumber & mengizinkan RhodesIsland/Laterano -> Ursus
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="Stateful Accept"
add chain=forward connection-state=invalid action=drop comment="Drop Invalid"
add chain=forward src-address=192.191.1.0/24 dst-address=192.191.2.130 protocol=udp dst-port=53 action=accept comment="Rule 1: Ursus DNS UDP -> SRV-Yan"
add chain=forward src-address=192.191.1.0/24 dst-address=192.191.2.130 protocol=tcp dst-port=53 action=accept comment="Rule 1: Ursus DNS TCP -> SRV-Yan"
add chain=forward src-address=192.191.1.0/24 dst-address=192.191.2.130 protocol=tcp dst-port=80 action=accept comment="Rule 1: Ursus HTTP -> SRV-Yan"
add chain=forward src-address=192.191.1.0/24 dst-address=192.191.2.130 protocol=icmp action=accept comment="Rule 1: Ursus ICMP -> SRV-Yan"
add chain=forward src-address=192.191.1.0/24 dst-address=192.191.2.130 action=drop log=yes log-prefix="DROP-URSUS-YAN" comment="Rule 3: Ursus -> SRV-Yan selain layanan diizinkan"
add chain=forward src-address=192.191.1.0/24 dst-address=!192.191.2.130 action=drop log=yes log-prefix="DROP-URSUS-OUT" comment="Rule 4: Ursus -> selain SRV-Yan"
add chain=forward src-address=192.191.0.0/24 dst-address=192.191.1.0/24 action=accept comment="Rule 5: RhodesIsland -> Ursus"
add chain=forward src-address=192.191.2.0/25 dst-address=192.191.1.0/24 action=accept comment="Rule 5: Laterano -> Ursus"

# R1 - Stateful & izin RhodesIsland -> Ursus / SRV-Yan
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="Stateful Accept"
add chain=forward connection-state=invalid action=drop comment="Drop Invalid"
add chain=forward src-address=192.191.0.0/24 dst-address=192.191.1.0/24 action=accept comment="Rule 5: RhodesIsland -> Ursus"
add chain=forward src-address=192.191.0.0/24 dst-address=192.191.2.130 protocol=tcp dst-port=22 action=accept comment="Rule 2: RhodesIsland SSH -> SRV-Yan"
```

#### Tabel Pengujian Firewall

| No | Dari | Pengujian | Hasil yang Diharapkan | Bukti |
| --- | --- | --- | --- | --- |
| 1 | **Ursus** | `nslookup www.netics.org` | **Berhasil** (Rule 1) | ![alt text](<!-- screenshot -->) |
| 2 | **Ursus** | `curl http://www.netics.org` | **Berhasil** (Rule 1) | ![alt text](<!-- screenshot -->) |
| 3 | **Ursus** | `ping 192.191.2.130` | **Berhasil** (Rule 1) | ![alt text](<!-- screenshot -->) |
| 4 | **Ursus** | `ssh <user>@192.191.2.130` | **Gagal / Drop** (Rule 3) | ![alt text](<!-- screenshot -->) |
| 5 | **Ursus** | `ping <IP RhodesIsland / Laterano>` | **Gagal / Drop** (Rule 4) | ![alt text](<!-- screenshot -->) |
| 6 | **RhodesIsland** | `ssh <user>@192.191.2.130` | **Berhasil** (Rule 2) | ![alt text](<!-- screenshot -->) |
| 7 | **RhodesIsland** | `ping <IP Ursus>` | **Berhasil** (Rule 5) | ![alt text](<!-- screenshot -->) |
| 8 | **Laterano** | `ping <IP Ursus>` | **Berhasil** (Rule 5) | ![alt text](<!-- screenshot -->) |
| 9 | **Laterano** | `ssh <user>@192.191.2.130` | **Gagal / Drop** (Rule 3) | ![alt text](<!-- screenshot -->) |

---

### 11. Backup Biner dan Export Teks (`.rsc`)

```rsc
# Pada masing-masing router (ganti R1 dengan R2 / R3)
/system backup save name=R1-backup
/export file=R1-config
```

![Backup dan Export RouterOS](<!-- masukkan screenshot /file print pada R1, R2, R3 -->)

---

## BAGIAN B (Sesi Praktikum Final - Implementasi Riil)

1. **Pemasangan Kabel & Reset Konfigurasi RouterBOARD:**
   - Kabel dipasang sesuai tabel Pemetaan Port menggunakan RouterBOARD **R1–R3**, **Switch Mercusys**, dan PC fisik (**RhodesIsland**, **Ursus**, **Laterano**).
   - Reset konfigurasi setiap RouterBOARD (`/system reset-configuration no-defaults=yes`) dan atur identitas (`R1`, `R2`, `R3`) via terminal.
2. **Akses Manajemen via Jaringan Backbone:**
   - Atur IP `ether5` pada masing-masing RouterBOARD (`192.191.2.161/27`, `192.191.2.162/27`, `192.191.2.163/27`).
   - Hubungkan laptop manajemen kelompok ke Switch Mercusys dengan IP static satu subnet (`192.191.2.164/27`), lalu kelola seluruh router melalui Winbox/SSH.
3. **Implementasi Bagian A pada RouterBOARD & VM SRV-Yan:**
   - Terapkan seluruh konfigurasi Bagian A (atau import file `.rsc` hasil export Bagian A setelah menyesuaikan MAC address static lease).
   - **SRV-Yan** dijalankan pada VM Ubuntu (mode **Bridged** ke port Ethernet) pada laptop kelompok yang berbeda dengan laptop manajemen, dengan `bind9` dan `nginx` terpasang.
   - Catat MAC address VM Ubuntu untuk didaftarkan pada DHCP static lease `R3` (`192.191.2.130`).
4. **Uplink WAN ITS:**
   - Hubungkan `R1 ether4` ke kabel ethernet WAN ITS di ruang LP2 dengan DHCP client dan NAT masquerade aktif.

![Dokumentasi Implementasi Riil Bagian B](<!-- masukkan screenshot/foto implementasi riil Bagian B -->)
