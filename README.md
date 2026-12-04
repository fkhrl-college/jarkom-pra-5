| Name                 | NRP        | Kelas |
| -------------------- | ---------- | ----- |
| Ahmad Fakhrul Bawani | 5025251143 | B     |

> [!IMPORTANT]
> Remember to use the IP prefix allocation provided earlier for this pre-lab assignment (pra-praktikan) and for future ones.
> Access it on [Linktree](https://linktr.ee/jarkom)

> [!TIP]
> **Due Date : 10th December 2026, 23.00 WIB**

#### Put your GNS3 Project files here (gdrive or github upload)!

[topologi](./topologi.gns3project)

---

## Bagian A - Perhitungan VLSM, Topologi GNS3, dan Verifikasi Link Virtual

> [!NOTE]
> Bagian ini menjadi acuan alamat untuk seluruh bagian berikutnya (B, C, D, E).
>
> _This section serves as the address reference for all following sections (B, C, D, E)._

### Problem A.1 - Perhitungan VLSM dan Tabel Alokasi

> Blok induk `[IP Prefix].0.0/23` harus dibagi untuk lima segmen: tiga LAN ruang (IF-105, Ruang Dosen, IF-106) dan dua link point-to-point antar-router (Link R1-R2, Link R2-R3).
>
> _The parent block `[IP Prefix].0.0/23` must be divided into five segments: three room LANs (IF-105, Lecturer Room, IF-106) and two point-to-point links between routers (Link R1-R2, Link R2-R3)._

#### Langkah Kerja - (a)

**Answer:**

![A1.a](./docs/A1.a.jpeg)

#### Langkah Kerja - (b)

**Answer:**

![A1.b](./docs/A1.b.jpeg)

Tambahan: <br>

Untuk subnet masknya: <br>

`/25`: 255.255.255.128 <br>
`/26`: 255.255.255.192 <br>
`/30`: 255.255.255.252 <br>

#### Langkah Kerja - (c)

**Answer:**

`10.127.0.0/25`: IF-105 (100 host + 1 gateway) <br>
`10.127.0.128/25`: Ruang Dosen (75 host + 1 gateway) <br>
`10.127.1.0/26`: IF-106 (45 host + 1 gateway) <br>
`10.127.1.64/30`: Link R2-R3 <br>
`10.127.1.68/30`: Link R1-R2 <br>

#### Langkah Kerja - (d)

**Answer: (fill the table and provide your VLSM calculation by hand)**

| No  | Segmen      | Kebutuhan Host | Prefix (/xx) | Network Address | Broadcast Address | Pool DHCP                                                  |
| --- | ----------- | -------------- | ------------ | --------------- | ----------------- | ---------------------------------------------------------- |
| 1   | IF-105      | 100            | /25          | 10.127.0.0      | 10.127.0.127      | 10.127.0.10 s.d. 10.127.0.126                              |
| 2   | Ruang Dosen | 75             | /25          | 10.127.0.128    | 10.127.0.255      | 10.127.0.138 s.d. 10.127.0.254                             |
| 3   | IF-106      | 45             | /26          | 10.127.1.0      | 10.127.1.63       | 10.127.1.21 s.d. 10.127.1.62 <br> reservation: 10.127.1.20 |
| 4   | Link R2-R3  | 2              | /30          | 10.127.1.64     | -                 | -                                                          |
| 5   | Link R1-R2  | 2              | /30          | 10.127.1.68     | -                 | -                                                          |

Hitungan VLSM:

![hitungan vlsm](./docs/A1.a.jpeg)

Hitungan Pool DHCP:

![hitungan dhcp](./docs/A1.d.jpeg)

#### Langkah Kerja - (e)

**Answer:**

| Interface | IP Address      |
| --------- | --------------- |
| R1 eth1   | 10.127.0.129/25 |
| R2 eth1   | 10.127.0.1/25   |
| R3 eth1   | 10.127.1.1/26   |
| R1 eth2   | 10.127.1.69/30  |
| R2 eth2   | 10.127.1.70/30  |
| R2 eth3   | 10.127.1.65/30  |
| R3 eth2   | 10.127.1.66/30  |

Untuk Pool dhcp sama seperti tabel di langkah kerja d.

### Problem A.2 - Pembuatan Topologi GNS3 dan Verifikasi Link Virtual

> Bangun topologi di GNS3 mengikuti Tabel Alokasi Acuan hasil Problem A.1.
>
> _Build the topology in GNS3 following the Reference Allocation Table from Problem A.1._

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- three MikroTik CHR nodes (R1, R2, R3) with 5 network adapters each, named R1/R2/R3
- switch and client hosts added per the Part A figure (Kazdel, Aegir, Lungmen, SRV-Yan)
```

![A2.a](./docs/A2.a.png)

#### Langkah Kerja - (b)

**Answer:**

![A2.a](./docs/A2.b.png)

#### Langkah Kerja - (c)

**Answer:**

Lalu jalankan di masing-masing router: <br>

R1:

```bash
/ip dhcp-client remove [find]
/system identity set name=R1
```

R2:

```bash
/ip dhcp-client remove [find]
/system identity set name=R2
```

R3:

```bash
/ip dhcp-client remove [find]
/system identity set name=R3
```

![A2.c.](./docs/A2.c.png)

#### Langkah Kerja - (d)

**Answer:**

Pada semua router jalankan:

```bash
/ip interface/
print
```

Hasil: <br>

![A2.b](./docs/A2.d.png)

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip neighbor print and /interface print on R1 right after the R1-R2 link is Suspended (~1 minute)
- /ip neighbor print and /interface print on R1 after the link is Resumed (neighbor reappears)
```

Hasil sebelum:

![](./docs/A2.e.iface.png) <br>

Interface

![](./docs/A2.e.neighbor.png) <br>

Neighbor <br>

Hasil saat link R1-R2 mati: <br>

![](./docs/A2.e.iface.dead.png) <br>

Interface <br>

![](./docs/A2.e.neighbor.dead.png) <br>

Neighbor <br>

Hasil setelah direset kembali: <br>

![](./docs/A2.e.iface.reappear.png) <br>

Interface <br>

![](./docs/A2.e.neighbor.reappear.png) <br>

Neighbor <br>

## Bagian B - Static Routing pada Chain Topology dan DHCP Lokal

### Problem B.1 - Alamat Interface, Connected Route, dan DHCP Server Lokal

> Setiap router diberi alamat interface sesuai tabel alokasi acuan, kemudian menjalankan DHCP server bagi ruangnya sendiri. SRV-Yan selalu memperoleh alamat yang sama melalui static lease. Belum ada satu pun static route yang dipasang.
>
> _Each router is given an interface address according to the reference allocation table, then runs a DHCP server for its own room. SRV-Yan always obtains the same address through a static lease. No static route is installed yet._

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip address print on R1, R2, R3 (interface addresses assigned)
```

R1: <br>

```bash
/ip address
add address=10.127.0.129/25 interface=ether1 comment="LAN Ruang Dosen"
add address=10.127.1.69/30 interface=ether2 comment="link ke R2"
```

R2: <br>

```bash
/ip address
add address=10.127.0.1/25 interface=ether1 comment="LAN IF-105"
add address=10.127.1.70/30 interface=ether2 comment="link ke R1"
add address=10.127.1.65/30 interface=ether3 comment="link ke R3"
```

R3: <br>

```bash
/ip address
add address=10.127.1.1/26 interface=ether1 comment="LAN IF-106"
add address=10.127.1.66/30 interface=ether2 comment="link ke R2"
```

Lalu setiap router jalankan:

```bash
/ip address print
```

Hasilnya: <br>

![](./docs/B1.a.png)

#### Langkah Kerja - (b)

**Answer:**

![](./docs/B1.b.png)

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip pool, /ip dhcp-server, /ip dhcp-server network add on R1, R2, R3 (per Pool DHCP column of the allocation table)
```

R1:

```bash
/ip pool add name=pool-lan ranges=10.127.0.138-10.127.0.254
/ip dhcp-server add name=dhcp-lan interface=ether1 address-pool=pool-lan lease-time=1h disabled=no
/ip dhcp-server network add address=10.127.0.128/25 gateway=10.127.0.129 comment="LAN Ruang Dosen"
```

R2:

```bash
/ip pool add name=pool-lan ranges=10.127.0.10-10.127.0.126
/ip dhcp-server add name=dhcp-lan interface=ether1 address-pool=pool-lan lease-time=1h disabled=no
/ip dhcp-server network add address=10.127.0.0/25 gateway=10.127.0.1 comment="LAN IF-105"
```

R3: <br>

```bash
/ip pool add name=pool-lan ranges=10.127.1.21-10.127.1.62
/ip dhcp-server add name=dhcp-lan interface=ether1 address-pool=pool-lan lease-time=1h disabled=no
/ip dhcp-server network add address=10.127.1.0/26 gateway=10.127.1.1 comment="LAN IF-106"
```

Hasil: <br>

![](./docs/B1.c.hasil.png)

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip dhcp-server lease add on R3 so SRV-Yan always obtains [IP Prefix].1.20 via its MAC address
```

Cari tahu dulu MAC address eth0 dari SRV-Yan. Pada SRV-Yan jalankan:

```bash
ip addr show eth0 | grep link/ether
```

![](./docs/B1.d.yan-mac.png) <br>

Lalu tambahkan static lease untuk SRV-Yan selalu 10.127.1.20 pada R3 dengan format mac-address capslock:

```bash
/ip/dhcp-server/lease/add address=10.127.1.20 mac-address=02:42:AD:9D:3D:00 server=dhcp-lan comment="SRV-Yan"
```

![](./docs/B1.d.png)

#### Langkah Kerja - (e)

**Answer:**

Lakukan di semua host kecuali router:

```bash
ip addr flush dev eth0
uhcpc -i eth0
ip -br addr
ip route
```

Hasil: <br>

![](./docs/B1.e.png)

#### Langkah Kerja - (f)

**Answer:**

Untuk setiap router, jalankan:

```bash
/ip dhcp-server lease
print
```

![](./docs/B1.f.png)

#### Langkah Kerja - (g)

**Answer - Prediksi dan hasil ping dari Kazdel:**

| No  | Pengujian               | Prediksi (dan alasan)                                                                                                                                                                                                                                                                                       | Hasil                  |
| --- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| 1   | `ping -c 3 10.127.1.69` | terhubung karena kazdel directly connected ke R1 via gateway `10.127.129` dan karena `10.127.1.69` adalah milik R1 maka Kazdel bisa terhubung                                                                                                                                                               | ![](./docs/B1.g.1.png) |
| 2   | `ping -c 3 10.127.1.70` | Bisa tetapi hanya satu arah karena dari `10.127.1.69` di mana kazdel bisa connect lalu meneruskan ping ke `10.127.1.70` karena directly connected juga. Akan tetapi `10.127.1.70` tidak dapat membalas ping dikarenakan belum ada routing kembali menuju Kazdel sehingga koneksi timeout dengan sendirinya. | ![](./docs/B1.g.2.png) |
| 3   | `ping -c 3 10.127.1.20` | Tidak bisa sama sekali karena Kazdel tidak mengetahui rute menuju `10.127.1.20` akibat belum ada routing akibatnya koneksi unreachable                                                                                                                                                                      | ![](./docs/B1.g.3.png) |

### Problem B.2 - Static Route Multi-Hop, Forward dan Return Path, dan Anatomi Datagram

> Static route dipasang pada R1 dan R2. R3 belum memiliki static route. Amati di router mana reply ping terhenti, lalu lengkapi static route pada R3 dan verifikasi path serta anatomi datagram melalui capture Wireshark (filter `icmp`).
>
> _Static routes are installed on R1 and R2. R3 has no static route yet. Observe at which router the ping reply stops, then complete R3's static route and verify the path and datagram anatomy through Wireshark captures (filter `icmp`)._

#### Langkah Kerja - (a)

**Answer:**

R1:

```bash
/ip route
add dst-address=10.127.0.0/25 gateway=10.127.1.70 comment="IF-105 via R2"
add dst-address=10.127.1.0/26 gateway=10.127.1.70 comment="IF-106 via R2"
```

R2:

```bash
/ip route
add dst-address=10.127.0.128/25 gateway=10.127.1.69 comment="Ruang Dosen via R1"
add dst-address=10.127.1.0/26 gateway=10.127.1.66 comment="IF-106 via R3"
```

Hasil: <br>

![](./docs/B2.a.png)

#### Langkah Kerja - (b)

**Answer:**

```
put your prediction here: will the ping from Kazdel to SRV-Yan succeed, and at which router does the reply stop? (R3 has no static route yet)
```

Prediksi: Kazdel ping ke SRV-Yan bisa dan diterima oleh SRV-Yan dengan asumsi flow ideal, no packet loss tetapi SRV-Yan tidak akan bisa membalas pingnya dikarenakan tidak ada routing pada R3 dan aliran data berhenti di R3 saat itu juga sampai akhirnya ping Kazdel timeout dan dicatat sebagai packet loss. <br>

**Verifikasi:**

```
put your answer here (and screenshot) for:
- ping -c 3 [IP Prefix].1.20 from Kazdel
- /tool traceroute <IP Kazdel> from R3
```

Ping dari kazdel: <br>

```bash
ping -c 3 10.127.1.20
```

![](./docs/B2.b.png)

Traceroute dari R3: <br>

```bash
/tool traceroute 10.127.0.253
```

![](./docs/B2.b.r3.png)

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- static route added on R3 (Ruang Dosen via R2, IF-105 via R2)
- repeated ping test from Kazdel to SRV-Yan
```

R3:

```bash
/ip route
add dst-address=10.127.0.128/25 gateway=10.127.1.65 comment="Ruang Dosen via R2"
add dst-address=10.127.0.0/25 gateway=10.127.1.65 comment="IF-105 via R2"
```

Lalu ping:

```bash
ping -c 3 10.127.1.20
```

Hasil: <br>

![](./docs/B2.c.png)

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- traceroute -n from Kazdel to Aegir and to [IP Prefix].1.20 (SRV-Yan)
- traceroute -n from SRV-Yan to Kazdel (reverse direction)
```

Kazdel:

```bash
traceroute -n 10.127.0.125
traceroute -n 10.127.1.20
```

Hasil: <br>

![](./docs/B2.d.1.png)

SRV-Yan:

```bash
traceroute -n 10.127.0.253
```

Hasil: <br>

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here for:
- Wireshark Start capture set up on link L1 (LAN Ruang Dosen), L6 (R1-R2), and L7 (R2-R3), display filter icmp
```

![](./docs/B2.e.png)

#### Langkah Kerja - (f)

**Answer:**

```
put your prediction here: TTL of the Echo Request at each of the three capture points, based on Kazdel's OS initial TTL
```

Prediksi: nilai TTL di sekitar 60. Untuk ping terakhir di TTL=61 dan itu adalah TTL balasan dari SVR-Yan yang berarti dikurangi oleh 3 hop menuju ke kazdel lalu balasan SVR-Yan mengurangi TTL sebanyak 1, berarti awal TTL di SRV-Yan adalah 61+3 = 64, maka di Kazdel TTL=TTL SRV-Yan + 1 = 65.

**Hasil Observasi (screenshot):**

| No  | Titik Pengamatan     | Time to Live | Protocol | Header Checksum |
| --- | -------------------- | ------------ | -------- | --------------- |
| 1   | L1 (LAN Ruang Dosen) | 64           | ICMP     | 0x1ec0          |
| 2   | L6 (R1-R2)           | 63           | ICMP     | 0x8ae3          |
| 3   | L7 (R2-R3)           | 62           | ICMP     | 0x8923          |

Hasil: <br>

![](./docs/B2.f.1.png) <br>

![](./docs/B2.f.2.png) <br>

#### Langkah Kerja - (g)

**Answer:**

```
put confirmation here that the three captures were stopped (Stop capture on each link)
```

![](./docs/B2.g.png)

### Problem B.3 - Route Summarization dan Longest Prefix Match

> Pada R1, route menuju IF-105 dan IF-106 digantikan oleh satu summary route. Diamati apakah LAN Ruang Dosen dan link R1-R2 tetap terjangkau tanpa routing loop, kemudian diuji perilaku Longest Prefix Match dengan menambahkan host route `/32` bertipe blackhole.
>
> _On R1, the routes to IF-105 and IF-106 are replaced by a single summary route. It is observed whether the Lecturer Room LAN and the R1-R2 link remain reachable without a routing loop, then Longest Prefix Match behavior is tested by adding a `/32` blackhole host route._

#### Langkah Kerja - (a)

**Answer:**

```
put your calculation here: longest prefix covering both IF-105 ([IP Prefix].0.0/25) and IF-106 ([IP Prefix].1.0/26), comparing network bits from the left to the first differing bit
```

Summary route dihitung dengan Longest Common Prefix (LCP) sebagai berikut:

```txt
IF-106
10.127.1.0: 00001010.01111111.00000001.0000000

IF-105
10.127.0.0: 00001010.01111111.00000000.00000000

Dibandingkan:

00001010.01111111.00000001.0000000
00001010.01111111.00000000.00000000
                         ^
                    bit yang berbeda

Jadi prefix summary routenya adalah banyak bit sama di kiri bit pertama yang berbeda:
Hasilnya: 8 + 8 + 7 = 23 bit, berarti LCP = 23 dan prefixnya /23

Lalu IP summarization adalah bit yang sama di kiri bit pertama yang berbeda, lalu sisanya 0

00001010.01111111.00000001.0000000
00001010.01111111.00000000.00000000
                         ^
    bit yang berbeda, menjadi 0 dan sebelah kanannya juga menjadi 0 semua

Jadi IP summarizationnya:
00001010.01111111.00000000.00000000
atau 10.127.0.0/23
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip route remove [find where comment~"via R2"] and /ip route add (summary route) on R1
- /ip route print on R1
```

Jalankan pada R1:

```bash
/ip route remove [find where comment~"via R2"]
/ip route add dst-address=10.127.0.0/23 gateway=10.127.1.70 comment="IF-105 dan IF-106 via R2 (summary)"
/ip route print
```

![](./docs/B3.b.png)

#### Langkah Kerja - (c)

**Answer:**

```
put your prediction here: the summary route also covers Ruang Dosen LAN ([IP Prefix].0.128/25) and link R1-R2 ([IP Prefix].1.68/30), which are R1's own connected routes — which route does R1 use for destination [IP Prefix].0.130, and why does no routing loop occur?
```

Prediksi: <br>
Tidak ada routing loop karena adanya Longest Prefix Match yang berarti prefix lebih panjang lebih spesifik karena cakupan IP-nya dan lebih diprioritaskan daripada rute dengan prefix lebih pendek. `10.127.0.130` berada pada subnet Ruang Dosen, `10.127.0.128/25` sehingga lebih panjang prefixnya dari pada `/23` maka rute spesifik ke `10.127.0.130` yaitu Link ether1 R1 ke Ruang Dosen dipilih.

**Verifikasi:**

```
put your answer here (and screenshot) for:
- /ip route print on R1
```

![](./docs/B3.c.png)

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- verification that Aegir and SRV-Yan remain reachable from Kazdel
```

```bash
# SRV-Yan
udhcpc -i eth0

# Kazdel
udhcpc -i eth0
ping -c 3 10.127.1.20
```

![](./docs/B3.d.png)

#### Langkah Kerja - (e)

**Answer:**

```
put your prediction here: with a /32 blackhole route to SRV-Yan added on R1, which destinations remain reachable from Kazdel — SRV-Yan ([IP Prefix].1.20), R3 ether1 ([IP Prefix].1.1), R2 ether1 ([IP Prefix].0.1)?
```

```bash
# R1
/ip route add dst-address=10.127.1.20/32 blackhole comment="uji LPM" # only affect 1 host because /32, that is 10.127.1.20

# Kazdel
udhcpc -i eth0
ping -c 3 10.127.1.20 # unreachable i.e. Timeout, the packet is sent but never replied
ping -c 3 10.127.1.1 # reachable
ping -c 3 10.127.0.1 # reachable
```

Prediksi: <br>
Hanya spesifik SRV-Yan yang unreachable karena prefix `/32` hanya memengaruhi 1 host yaitu `10.127.1.20` sehingga ip lainnya tidak terpengaruh.

**Verifikasi:**

```
put your answer here (and screenshot) for:
- /ip route add dst-address=[IP Prefix].1.20/32 blackhole on R1
- ping -c 3 to [IP Prefix].1.20, [IP Prefix].1.1, [IP Prefix].0.1 from Kazdel
```

![](./docs/B3.e.png)

#### Langkah Kerja - (f)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip route remove [find where comment="uji LPM"] on R1, connectivity restored
```

```bash
# R1
/ip route remove [find where comment="uji LPM"]

# Kazdel
ping -c 3 10.127.1.20
```

![](./docs/B3.f.png)

## Bagian C - Dynamic Routing OSPF pada Chain Topology

### Problem C.1 - Kegagalan Link pada Static Routing

> Sebelum OSPF diterapkan, jaringan static routing diuji terhadap kegagalan logis pada link R2-R3: link tetap berstatus aktif, tetapi neighbor tidak berfungsi.
>
> _Before OSPF is applied, the static routing network is tested against a logical failure on the R2-R3 link: the link remains active, but the neighbor stops functioning._

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- ping -O [IP Prefix].1.20 from Kazdel running continuously, all replies received
```

Di kazdel jalankan:

```bash
ping -OD 10.127.1.20
```

![](./docs/C1.a.png)

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip address disable [find where interface=ether2] on R3
- /interface print on R1 and R2 (link still running)
- /ip route print where dst-address~"[IP Prefix]." on R1 and R2
- continuous ping result during the logical failure
```

R3:

```bash
/ip address disable [find where interface=ether2]
```

R1 & R2:

```bash
/interface print
/ip route print where dst-address~"10.127."
```

![](./docs/C1.b.png)

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip address enable [find where interface=ether2] on R3
- continuous ping result after recovery
```

![](./docs/C1.c.png)

### Problem C.2 - OSPF pada Chain Topology

> Seluruh static route digantikan oleh OSPF. Setiap router hanya meng-advertise interface miliknya sendiri, dan routing table dibentuk secara otomatis melalui pertukaran informasi antar-router.
>
> _All static routes are replaced by OSPF. Each router only advertises its own interfaces, and the routing table is formed automatically through information exchange between routers._

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip route remove [find where static] on R1, R2, R3
- /ip route print (connected route only)
```

```bash
# R1, R2, R3
/ip route
remove [find where static]
print
```

![](./docs/C2.a.png)

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /routing ospf instance add (router-id=1.1.1.1 / 2.2.2.2 / 3.3.3.3) and /routing ospf area add on R1, R2, R3
- /routing ospf interface-template on R1, R2, R3 (inter-router links as type=ptp, ether1 as passive)
```

```bash
# R1
/routing ospf
instance add name=ospf1 version=2 router-id=1.1.1.1
area add name=backbone area-id=0.0.0.0 instance=ospf1
interface-template
add area=backbone interfaces=ether2 type=ptp comment="link ke R2"
add area=backbone interfaces=ether1 passive comment="LAN"

# R2
/routing ospf
instance add name=ospf1 version=2 router-id=2.2.2.2
area add name=backbone area-id=0.0.0.0 instance=ospf1
interface-template
add area=backbone interfaces=ether2 type=ptp comment="link ke R1"
add area=backbone interfaces=ether3 type=ptp comment="link ke R3"
add area=backbone interfaces=ether1 passive comment="LAN"

# R3
/routing ospf
instance add name=ospf1 version=2 router-id=3.3.3.3
area add name=backbone area-id=0.0.0.0 instance=ospf1
interface-template
add area=backbone interfaces=ether2 type=ptp comment="link ke R2"
add area=backbone interfaces=ether1 passive comment="LAN"
```

![](./docs/C2.b.png)

#### Langkah Kerja - (c)

**Answer:**

```
put your prediction here: number of neighbors each router will have, and the routes R1 will learn
```

Prediksi: <br>
Seharusnya router memiliki neighbor yang sama seperti bagian B sebab topologi hanya 1 arah saja dari R1 ke R2 lalu ke R3. Jadi R1 memiliki 1 neighbor yaitu R2, R2 punya 2 neighbor yaitu R1 dan R3, lalu R3 punya 1 neighbor yaitu R2. Untuk rutenya sendiri seharusnya juga akan mengikuti static routing sebelum di summary yaitu pada R1 `10.127.0.0/25`, `10.127.1.0/26` dalam mode ospf dan begitu juga untuk R2 dan R3.

**Verifikasi:**

```
put your answer here (and screenshot) for:
- /routing ospf neighbor print
- /routing ospf interface print
- /ip route print where ospf
- comparison of R1's routing table with the end of Part B
```

```bash
/routing ospf
neighbor print
interface print
/ip route print where ospf
```

![](./docs/C2.c.png)

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip address disable [find where interface=ether2] on R3, recorded duration until the IF-106 route disappears from R1's routing table
- /ip address enable [find where interface=ether2] on R3, recorded duration until the IF-106 route reappears
```

Salah satu cara untuk mengetahui waktu hilangnya route IF-106 adalah dengan ping ke host IF-106 misal SRV-Yan melalui R1 dan mencatat waktu intervalnya. Jalankan script untuk menambah pencatat waktu saat ping ke SRV-Yan pada R1:

```bash
:while (true) do={ :put ([/system clock get time] . " - " . [:tostr [/ping 10.127.1.20 count=1 as-value]]); :delay 500ms }
```

Lalu jalankan disable address pada R3:

```bash
/ip address disable [find where interface=ether2]
```

![](./docs/C2.d.png) <br>

Dari pengamatan gambar di atas, dibutuhkan waktu < 500ms untuk rute pada R1 ke IF-106 hilang dan membutuhkan waktu 15 detik (detik 28 ke 43) untuk rute kembali muncul di R1

## Bagian D - Layanan Jaringan pada Topologi Routed

```
put your GNS3 topology screenshot for Part D here (with Node NAT attached to R1 ether3)
```

### Problem D.1 - Koneksi Ke Internet (NAT)

> Node NAT ditambahkan dan dihubungkan ke ether3 R1 melalui DHCP client. Rule firewall MASQUERADE dipasang agar seluruh jaringan dapat mengakses internet, dan default route didistribusikan ke R2 dan R3 melalui OSPF.
>
> _A NAT node is added and connected to R1's ether3 via DHCP client. A MASQUERADE firewall rule is installed so the whole network can access the internet, and the default route is redistributed to R2 and R3 through OSPF._

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- Node NAT added and connected to R1 ether3
```

![](./docs/D1.a.png)

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip dhcp-client add interface=ether3 on R1
- /ip dhcp-client print
- /ip route print where dst-address=0.0.0.0/0
```

Pada R1, jalankan:

```bash
/ip dhcp-client
add interface=ether3 disable=no comment="uplink ke Node NAT"
print
/ip route print where dst-address=0.0.0.0/0
```

![](./docs/D1.b.png)

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip firewall nat add chain=srcnat out-interface=ether3 action=masquerade on R1
- /tool fetch url="http://google.com" mode=http on R1
```

Pada R1, jalankan:

```bash
/ip firewall nat
add chain=srcnat out-interface=ether3 action=masquerade comment="NAT internet via ether3"

/tool fetch url="http://google.com" mode=http
```

![](./docs/D1.c.png)

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- /routing ospf instance set [find name=ospf1] redistribute-default=as-type-1 on R1
- /ip route print where ospf and /ip route print where dst-address=0.0.0.0/0 on R2 and R3
- ping -c 3 8.8.8.8 from Aegir / SRV-Yan
```

Karena topologi menggunakan mikrotik-chr router os v7, maka syntax sedikit berbeda. Pada R1, jalankan:

```bash
/routing ospf instance
set [find name=ospf1] originate-default=always
```

Pada R2, jalankan:

```bash
/ip route print where ospf
/ip route print where dst-address=0.0.0.0/0
```

Pada R3, jalankan:

```bash
/ip route print where ospf
/ip route print where dst-address=0.0.0.0/0
```

![](./docs/D1.d.png) <br>

Pada Aegir/SRV-Yan jalankan:

```bash
udhcpc -i eth0
ping -c 3 8.8.8.8
```

![](./docs/D1.d.2.png)

### Problem D.2 - DNS Server dan HTTP Server

> SRV-Yan dijadikan DNS server authoritative untuk zona `netics.org` dan HTTP server untuk `www.netics.org`. Kedua nama, `ns1.netics.org` dan `www.netics.org`, menunjuk ke `[IP Prefix].1.20`. Layanan diuji dari SRV-Yan sendiri, kemudian dari Ruang Dosen dengan menyebutkan alamat DNS server secara eksplisit.
>
> _SRV-Yan is made the authoritative DNS server for the `netics.org` zone and the HTTP server for `www.netics.org`. Both names, `ns1.netics.org` and `www.netics.org`, point to `[IP Prefix].1.20`. The service is tested from SRV-Yan itself, then from the Lecturer Room by explicitly specifying the DNS server address._

**Langkah Kerja (DNS Server - SRV-Yan):**

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- apk add nginx bind on SRV-Yan
- SRV-Yan address still [IP Prefix].1.20/26, gateway [IP Prefix].1.1, reaches Ruang Dosen (ping -c 3 [IP Prefix].0.129)
```

Pada SRV-Yan, jalankan:

```bash
udhcpc -i eth0
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
apk update
apk add nginx bind
```

```bash
ip -br addr; ip route
ping -c 3 10.127.0.129
```

![](./docs/D2.a.png)

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /root/named.conf zone definition for netics.org
- /root/db.netics.org zone file (ns1 and www -> [IP Prefix].1.20)
```

Pada SRV-Yan, jalankan:

```bash
cat <<'EOF' > /root/named.conf
options {
    directory "/root";
    pid-file "/root/named.pid";
    listen-on { any; };
    listen-on-v6 { none; };
    allow-query { any; };
    allow-transfer { none; };
    recursion no;
};

zone "netics.org" {
    type master;
    file "/root/db.netics.org";
};
EOF

cat <<'EOF' > /root/db.netics.org
$TTL 86400
@ IN SOA ns1.netics.org. admin.netics.org. (
    1
    3600
    1800
    604800
    86400 )
    IN NS ns1.netics.org.
ns1 IN A 10.127.1.20
www IN A 10.127.1.20
EOF

named-checkconf /root/named.conf
named-checkzone netics.org /root/db.netics.org
```

![](./docs/D2.b.png)

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- named-checkconf /root/named.conf
- named-checkzone netics.org /root/db.netics.org
```

![](./docs/D2.b.png)

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- named -c /root/named.conf running in a tmux split pane
```

Pada SRV-Yan, jalankan `named -c /root/named.conf` <br>

![](./docs/D2.c.png)

**Langkah Kerja (HTTP Server - SRV-Yan):**

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here (and screenshot) for:
- /root/index.html content (with your Github team name)
```

Pada SRV-Yan, jalankan:

```bash
cat <<'EOF' > /root/index.html
<!DOCTYPE html>
<html>
<head><title>www.netics.org</title></head>
<body>
  <h1>Selamat datang di www.netics.org</h1>
  <p>Dilayani oleh SRV-Yan 10.127.1.20 Team B10</p>
</body>
</html>
EOF
```

![](./docs/D2.e.png)

#### Langkah Kerja - (f)

**Answer:**

```
put your answer here (and screenshot) for:
- /root/nginx.conf content
```

Pada SRV-Yan, jalankan:

```bash
cat <<'EOF' > /root/nginx.conf
user root;
worker_processes 1;
pid /root/nginx.pid;
error_log /root/error.log;

events {
    worker_connections 1024;
}

http {
    default_type text/html;
    access_log /root/access.log;
    server {
        listen 80;
        server_name www.netics.org;
        root /root;
        index index.html;
    }
}
EOF
```

![](./docs/D2.f.png)

#### Langkah Kerja - (g)

**Answer:**

```
put your answer here (and screenshot) for:
- nginx -c /root/nginx.conf -g "daemon off;" running (alongside named, in tmux)
```

Jalankan `nginx -c /root/nginx.conf -g "daemon off;"` pada SRV-Yan

![](./docs/D2.g.png)

**Langkah Kerja Pengujian:**

#### Langkah Kerja - (h)

**Answer:**

```
put your prediction here: can Kazdel resolve www.netics.org without specifying a DNS server?
```

Prediksi: <br>
Pasti tidak bisa karena Kazdel tidak mengenal nama domain tersebut karena tidak ada konfigurasi di resolve.conf sehingga koneksi gagal. Namun apabila ada, maka ada kemungkinan bisa terkoneksi sesuai address pada /etc/resolv.conf.

**Verifikasi:**

```
put your answer here (and screenshot) for:
- nslookup www.netics.org
- nslookup www.netics.org [IP Prefix].1.20
```

![](./docs/D2.h.1.png) <br>

Dapat dilihat di sini, nama www.netics.org diresolve sebab ada nameserver pada /etc/resolv.conf.

![](./docs/D2.h.2.png) <br>

Dapat dilihat jika kita kosongkan resolv.conf maka tidak dapat teresolve.

![](./docs/D2.h.3.png) <br>

Setelah diberi eksplisit ip server bind, maka dapat teresolve.

#### Langkah Kerja - (i)

**Answer:**

```
put your answer here (and screenshot) for:
- curl http://[IP Prefix].1.20
```

![](./docs/D2.i.png)

### Problem D.3 - Distribusi DNS melalui DHCP

> Alamat DNS server didistribusikan oleh DHCP server lokal pada setiap router, sehingga seluruh host di ketiga ruang dapat mengakses `http://www.netics.org` tanpa konfigurasi manual.
>
> _The DNS server address is distributed by the local DHCP server on each router, so every host in the three rooms can access `http://www.netics.org` without manual configuration._

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip dhcp-server network set [find] dns-server=[IP Prefix].1.20 on R1, R2, R3
- /ip dhcp-server network print
```

Pada semua router, jalankan:

```bash
/ip dhcp-server network set [find] dns-server=10.127.1.20
/ip dhcp-server network print
```

![](./docs/D3.a.png)

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- ip addr flush / udhcpc -q on Kazdel, Aegir, Lungmen, SRV-Yan
- cat /etc/resolv.conf on each host
```

Untuk setiap host non router, jalankan:

```bash
ip addr flush dev eth0
udhcpc -i eth0 -q

cat /etc/resolv.conf
```

![](./docs/D3.b.png)

#### Langkah Kerja - (c)

**Answer - Verifikasi berlapis dari setiap host:**

| Host    | `nslookup www.netics.org`     | `curl http://www.netics.org`  |
| ------- | ----------------------------- | ----------------------------- |
| Kazdel  | ![](./docs/D3.c.kazdel.1.png) | ![](./docs/D3.c.kazdel.2.png) |
| Aegir   | ![](./docs/D3.c.aegir.1.png)  | ![](./docs/D3.c.aegir.2.png)  |
| Lungmen | ![](./docs/D3.lungmen.1.png)  | ![](./docs/D3.lungmen.2.png)  |
| SRV-Yan | ![](./docs/D3.yan.1.png)      | ![](./docs/D3.yan.2.png)      |

```
put your web browser access screenshot here as well
```

![](./docs/D3.c.browser.png)

## Bagian E - Firewall Pembatasan Antar-Subnet

> IF-105 hanya boleh menggunakan layanan DNS dan HTTP pada SRV-Yan. Ruang Dosen tidak dibatasi dan merupakan satu-satunya ruang yang boleh mengelola SRV-Yan melalui SSH. Policy diterapkan pada R3 (melindungi SRV-Yan di sisi tujuan) dan R2 (membatasi IF-105 di sisi sumber).
>
> _IF-105 may only use the DNS and HTTP services on SRV-Yan. The Lecturer Room is unrestricted and is the only room allowed to manage SRV-Yan via SSH. The policy is applied on R3 (protecting SRV-Yan on the destination side) and R2 (restricting IF-105 on the source side)._

**Answer - Tabel Policy (acuan):**

| No  | Sumber -> Tujuan                        | Layanan                               | Keputusan |
| --- | --------------------------------------- | ------------------------------------- | --------- |
| 1   | Seluruh ruang -> SRV-Yan                | DNS (UDP/TCP 53), HTTP (TCP 80), ICMP | Izinkan   |
| 2   | Ruang Dosen -> SRV-Yan                  | SSH (TCP 22)                          | Izinkan   |
| 3   | Ruang lain -> SRV-Yan                   | Layanan selain di atas                | Tolak     |
| 4   | IF-105 -> seluruh tujuan selain SRV-Yan | Seluruh layanan                       | Tolak     |
| 5   | Ruang Dosen dan IF-106 -> IF-105        | Seluruh layanan                       | Izinkan   |

### Problem E.1 - Policy Akses Antar-Subnet

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip firewall filter rules on R3 protecting SRV-Yan (established/related, invalid, DNS, HTTP, ICMP, SSH from Ruang Dosen, drop+log the rest)
```

Jalankan seluruh script berikut pada R3:

```bash
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="F: established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="F: invalid"
/ip firewall filter add chain=forward dst-address=10.127.1.20 protocol=udp dst-port=53 action=accept comment="F: SRV-Yan DNS udp"

/ip firewall filter add chain=forward dst-address=10.127.1.20 protocol=tcp dst-port=53,80 action=accept comment="F: SRV-Yan DNS tcp, HTTP"
/ip firewall filter add chain=forward dst-address=10.127.1.20 protocol=icmp action=accept comment="F: SRV-Yan ICMP"

/ip firewall filter add chain=forward src-address=10.127.0.128/25 dst-address=10.127.1.20 protocol=tcp dst-port=22 action=accept comment="F: SRV-Yan SSH dari Kazdel"
/ip firewall filter add chain=forward dst-address=10.127.1.20 action=drop log=yes log-prefix="DROP-SRVYAN" comment="F: SRV-Yan lainnya"
```

![](./docs/E1.a.png)

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip firewall filter rules on R2 restricting IF-105 (established/related, invalid, DNS, HTTP, ICMP to SRV-Yan only, drop+log the rest from ether1)
```

Jalankan seluruh script berikut pada R2:

```bash
/ip firewall filter
add chain=forward connection-state=established,related action=accept comment="F: established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="F: invalid"

/ip firewall filter add chain=forward in-interface=ether1 dst-address=10.127.1.20 protocol=udp dst-port=53 action=accept comment="F: Aegir DNS udp"

/ip firewall filter add chain=forward in-interface=ether1 dst-address=10.127.1.20 protocol=tcp dst-port=53,80 action=accept comment="F: Aegir DNS tcp, HTTP"

/ip firewall filter add chain=forward in-interface=ether1 dst-address=10.127.1.20 protocol=icmp action=accept comment="F: Aegir ICMP ke SRV-Yan"

/ip firewall filter add chain=forward in-interface=ether1 action=drop log=yes log-prefix="DROP-AEGIR" comment="F: Aegir lainnya"
```

![](./docs/E1.b.png)

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- SSH server setup on SRV-Yan (ssh-keygen -A, sshd_config, passwd root, /usr/sbin/sshd -D -f /root/sshd_config)
```

Pada SRV-Yan jalankan script berikut:

```bash
echo "nameserver 8.8.8.8" >> /etc/resolv.conf
apk update
apk upgrade
apk add --no-cache openssh-server

ssh-keygen -A
cp /etc/ssh/ssh_host_*_key /etc/ssh/ssh_host_*_key.pub /root/
cat > /root/sshd_config << 'EOF'
Port 22
ListenAddress 0.0.0.0
HostKey /root/ssh_host_rsa_key
HostKey /root/ssh_host_ed25519_key
PidFile /root/sshd.pid
PermitRootLogin yes
PasswordAuthentication yes
EOF
```

Lalu buat password karena tadi kita set authenticationnya true. Jalankan `passwd root` lalu ganti dengan password `root`. Setelah itu set ssh daemon untuk membaca ssh config sebelumnya:

```bash
/usr/sbin/sshd -D -f /root/sshd_config
```

![](./docs/E1.c.png)

#### Langkah Kerja - (d)

**Answer - Tabel Pengujian:**

| No  | Dari    | Pengujian                           | Prediksi                                                                                                                                                                                            | Hasil                  |
| --- | ------- | ----------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| 1   | Aegir   | `nslookup www.netics.org`           | Bisa, karena ada nameserver yang disetting oleh router dan router mengizinkan http tcp pada aegir                                                                                                   | ![](./docs/E1.d.1.png) |
| 2   | Aegir   | `curl http://www.netics.org`        | Bisa karena domain name sebelumnya bisa diresolve sehingga Aegir tahu alamat ip netics.org                                                                                                          | ![](./docs/E1.d.2.png) |
| 3   | Aegir   | `ping 10.127.1.20`                  | Bisa karena 10.127.1.20 adalah IP dari netics.org yang tadi                                                                                                                                         | ![](./docs/E1.d.3.png) |
| 4   | Aegir   | `ssh root@10.127.1.20`              | Tidak bisa karena pada R3, konfigurasi untuk ssh port 22 hanya mengizinkan subnet kazdel, bukan aegir, sehingga akan diatur oleh konfigurasi defaultnya yaitu drop dan koneksi tidak dapat dicapai. | ![](./docs/E1.d.4.png) |
| 5   | Aegir   | `ping 10.127.0.253`                 | Tidak bisa karena pada R2 packet didrop pada firewall "AEGIR Lainnya"                                                                                                                               | ![](./docs/E1.d.7.png) |
| 6   | Aegir   | `ping 10.127.0.1` (gateway sendiri) | Bisa karena tidak ada konfigurasi firewall untuk dst-address 10.127.0.1                                                                                                                             | ![](./docs/E1.d.5.png) |
| 7   | Kazdel  | `ping 10.127.0.125`                 | Bisa karena tidak ada firewall untuk dst-address 10.127.0.125                                                                                                                                       | ![](./docs/E1.d.6.png) |
| 8   | Kazdel  | `ssh root@10.127.1.20`              | Bisa karena Router R3 mengizinkan ssh untuk subnet kazdel                                                                                                                                           | ![](./docs/E1.d.8.png) |
| 9   | Lungmen | `ssh root@10.127.1.20`              | Bisa karena tidak ada firewall untuk lungmen                                                                                                                                                        | ![](./docs/E1.d.9.png) |

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip firewall filter print stats on R2 and R3
- /log print where message~"DROP"
```

Jalankan Pada R2 dan R3:

```bash
/ip firewall filter print stats
/log print where message~"DROP"

/log print where message~"DROP-AEGIR"

/log print where message~"DROP-SRVYAN"
```

![](./docs/E1.e.1.png) <br>
Status kedua router

![](./docs/E1.e.2.png) <br>

Log print pada R2

![](./docs/E1.e.3.png) <br>

Log print pada R3

AJK
