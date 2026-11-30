| Name           | NRP        | Kelas     |
| ---            | ---        | ----------|
|  |  |  |

> [!IMPORTANT]
> Remember to use the IP prefix allocation provided earlier for this pre-lab assignment (pra-praktikan) and for future ones.
> Access it on [Linktree](https://linktr.ee/jarkom)

> [!TIP]
> **Due Date : 10th December 2026, 23.00 WIB**

#### Put your GNS3 Project files here (gdrive or github upload)!

`Put file URL here`

---

## Bagian A - Perhitungan VLSM, Topologi GNS3, dan Verifikasi Link Virtual

> [!NOTE]
> Bagian ini menjadi acuan alamat untuk seluruh bagian berikutnya (B, C, D, E).
>
> *This section serves as the address reference for all following sections (B, C, D, E).*

### Problem A.1 - Perhitungan VLSM dan Tabel Alokasi

> Blok induk `[IP Prefix].0.0/23` harus dibagi untuk lima segmen: tiga LAN ruang (IF-105, Ruang Dosen, IF-106) dan dua link point-to-point antar-router (Link R1-R2, Link R2-R3).
>
> *The parent block `[IP Prefix].0.0/23` must be divided into five segments: three room LANs (IF-105, Lecturer Room, IF-106) and two point-to-point links between routers (Link R1-R2, Link R2-R3).*

#### Langkah Kerja - (a)

**Answer:**

```
put your calculation here for:
- kebutuhan alamat setiap segmen (jumlah client + 1 alamat gateway untuk LAN, 2 alamat untuk link point-to-point)
```

#### Langkah Kerja - (b)

**Answer:**

```
put your calculation here for:
- host bit (n) terkecil yang memenuhi 2^n - 2 >= kebutuhan alamat, prefix = 32 - n, beserta subnet mask
```

#### Langkah Kerja - (c)

**Answer:**

```
put your segment ordering here (from largest to smallest address requirement)
```

#### Langkah Kerja - (d)

**Answer: (fill the table and provide your VLSM calculation by hand)**

| No | Segmen | Kebutuhan Host | Prefix (/xx) | Network Address | Broadcast Address | Pool DHCP |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | IF-105 | 100 | | | | |
| 2 | Ruang Dosen | 75 | | | | |
| 3 | IF-106 | 45 | | | | |
| 4 | Link R2-R3 | 2 | | | - | - |
| 5 | Link R1-R2 | 2 | | | - | - |

```
put your handwritten VLSM calculation photo / screenshot here
```

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here for:
- alamat interface router pada setiap segmen (LAN: host pertama; link /30: router bernomor lebih kecil pakai host pertama, bernomor lebih besar pakai host kedua)
- pool DHCP (sisakan beberapa alamat awal untuk alamat tetap, sehingga static lease SRV-106 berada di luar pool)
```

### Problem A.2 - Pembuatan Topologi GNS3 dan Verifikasi Link Virtual

> Bangun topologi di GNS3 mengikuti Tabel Alokasi Acuan hasil Problem A.1.
>
> *Build the topology in GNS3 following the Reference Allocation Table from Problem A.1.*

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- three MikroTik CHR nodes (R1, R2, R3) with 5 network adapters each, named R1/R2/R3
- switch and client hosts added per the Part A figure (PC-Dosen, PC-105, PC-106, SRV-106)
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- R1 ether2 connected to R2 ether2, and R2 ether3 connected to R3 ether2
- ether1 of each router connected to its room switch
```

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip dhcp-client remove [find]
- /system identity set name=R1 (R2 and R3 accordingly)
```

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- /interface print on R1 and R2, with interface flags noted
```

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip neighbor print and /interface print on R1 right after the R1-R2 link is Suspended (~1 minute)
- /ip neighbor print and /interface print on R1 after the link is Resumed (neighbor reappears)
```

## Bagian B - Static Routing pada Chain Topology dan DHCP Lokal

### Problem B.1 - Alamat Interface, Connected Route, dan DHCP Server Lokal

> Setiap router diberi alamat interface sesuai tabel alokasi acuan, kemudian menjalankan DHCP server bagi ruangnya sendiri. SRV-106 selalu memperoleh alamat yang sama melalui static lease. Belum ada satu pun static route yang dipasang.
>
> *Each router is given an interface address according to the reference allocation table, then runs a DHCP server for its own room. SRV-106 always obtains the same address through a static lease. No static route is installed yet.*

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip address print on R1, R2, R3 (interface addresses assigned)
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip route print on R1, R2, R3 (connected route only, no static route yet)
```

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip pool, /ip dhcp-server, /ip dhcp-server network add on R1, R2, R3 (per Pool DHCP column of the allocation table)
```

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip dhcp-server lease add on R3 so SRV-106 always obtains [IP Prefix].1.20 via its MAC address
```

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here (and screenshot) for:
- ip addr flush / udhcpc on PC-Dosen, PC-105, PC-106, SRV-106
- ip -br addr; ip route on each host (recorded addresses)
```

#### Langkah Kerja - (f)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip dhcp-server lease print on R1, R2, R3
```

#### Langkah Kerja - (g)

**Answer - Prediksi dan hasil ping dari PC-Dosen:**

| No | Pengujian | Prediksi (dan alasan) | Hasil |
| --- | --- | --- | --- |
| 1 | `ping -c 3 [IP Prefix].1.69` | | |
| 2 | `ping -c 3 [IP Prefix].1.70` | | |
| 3 | `ping -c 3 [IP Prefix].1.20` | | |

### Problem B.2 - Static Route Multi-Hop, Forward dan Return Path, dan Anatomi Datagram

> Static route dipasang pada R1 dan R2. R3 belum memiliki static route. Amati di router mana reply ping terhenti, lalu lengkapi static route pada R3 dan verifikasi path serta anatomi datagram melalui capture Wireshark (filter `icmp`).
>
> *Static routes are installed on R1 and R2. R3 has no static route yet. Observe at which router the ping reply stops, then complete R3's static route and verify the path and datagram anatomy through Wireshark captures (filter `icmp`).*

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- static route added on R1 (IF-105, IF-106 via R2) and on R2 (Ruang Dosen via R1, IF-106 via R3)
```

#### Langkah Kerja - (b)

**Answer:**

```
put your prediction here: will the ping from PC-Dosen to SRV-106 succeed, and at which router does the reply stop? (R3 has no static route yet)
```

**Verifikasi:**

```
put your answer here (and screenshot) for:
- ping -c 3 [IP Prefix].1.20 from PC-Dosen
- /tool traceroute <IP PC-Dosen> from R3
```

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- static route added on R3 (Ruang Dosen via R2, IF-105 via R2)
- repeated ping test from PC-Dosen to SRV-106
```

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- traceroute -n from PC-Dosen to PC-105 and to [IP Prefix].1.20 (SRV-106)
- traceroute -n from SRV-106 to PC-Dosen (reverse direction)
```

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here for:
- Wireshark Start capture set up on link L1 (LAN Ruang Dosen), L6 (R1-R2), and L7 (R2-R3), display filter icmp
```

#### Langkah Kerja - (f)

**Answer:**

```
put your prediction here: TTL of the Echo Request at each of the three capture points, based on PC-Dosen's OS initial TTL
```

**Hasil Observasi (screenshot):**

| No | Titik Pengamatan | Time to Live | Protocol | Header Checksum |
| --- | --- | --- | --- | --- |
| 1 | L1 (LAN Ruang Dosen) | | | |
| 2 | L6 (R1-R2) | | | |
| 3 | L7 (R2-R3) | | | |

#### Langkah Kerja - (g)

**Answer:**

```
put confirmation here that the three captures were stopped (Stop capture on each link)
```

### Problem B.3 - Route Summarization dan Longest Prefix Match

> Pada R1, route menuju IF-105 dan IF-106 digantikan oleh satu summary route. Diamati apakah LAN Ruang Dosen dan link R1-R2 tetap terjangkau tanpa routing loop, kemudian diuji perilaku Longest Prefix Match dengan menambahkan host route `/32` bertipe blackhole.
>
> *On R1, the routes to IF-105 and IF-106 are replaced by a single summary route. It is observed whether the Lecturer Room LAN and the R1-R2 link remain reachable without a routing loop, then Longest Prefix Match behavior is tested by adding a `/32` blackhole host route.*

#### Langkah Kerja - (a)

**Answer:**

```
put your calculation here: longest prefix covering both IF-105 ([IP Prefix].0.0/25) and IF-106 ([IP Prefix].1.0/26), comparing network bits from the left to the first differing bit
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip route remove [find where comment~"via R2"] and /ip route add (summary route) on R1
- /ip route print on R1
```

#### Langkah Kerja - (c)

**Answer:**

```
put your prediction here: the summary route also covers Ruang Dosen LAN ([IP Prefix].0.128/25) and link R1-R2 ([IP Prefix].1.68/30), which are R1's own connected routes — which route does R1 use for destination [IP Prefix].0.130, and why does no routing loop occur?
```

**Verifikasi:**

```
put your answer here (and screenshot) for:
- /ip route print on R1
```

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- verification that PC-105 and SRV-106 remain reachable from PC-Dosen
```

#### Langkah Kerja - (e)

**Answer:**

```
put your prediction here: with a /32 blackhole route to SRV-106 added on R1, which destinations remain reachable from PC-Dosen — SRV-106 ([IP Prefix].1.20), R3 ether1 ([IP Prefix].1.1), R2 ether1 ([IP Prefix].0.1)?
```

**Verifikasi:**

```
put your answer here (and screenshot) for:
- /ip route add dst-address=[IP Prefix].1.20/32 blackhole on R1
- ping -c 3 to [IP Prefix].1.20, [IP Prefix].1.1, [IP Prefix].0.1 from PC-Dosen
```

#### Langkah Kerja - (f)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip route remove [find where comment="uji LPM"] on R1, connectivity restored
```

## Bagian C - Dynamic Routing OSPF pada Chain Topology

### Problem C.1 - Kegagalan Link pada Static Routing

> Sebelum OSPF diterapkan, jaringan static routing diuji terhadap kegagalan logis pada link R2-R3: link tetap berstatus aktif, tetapi neighbor tidak berfungsi.
>
> *Before OSPF is applied, the static routing network is tested against a logical failure on the R2-R3 link: the link remains active, but the neighbor stops functioning.*

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- ping -O [IP Prefix].1.20 from PC-Dosen running continuously, all replies received
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip address disable [find where interface=ether2] on R3
- /interface print on R1 and R2 (link still running)
- /ip route print where dst-address~"[IP Prefix]." on R1 and R2
- continuous ping result during the logical failure
```

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip address enable [find where interface=ether2] on R3
- continuous ping result after recovery
```

### Problem C.2 - OSPF pada Chain Topology

> Seluruh static route digantikan oleh OSPF. Setiap router hanya meng-advertise interface miliknya sendiri, dan routing table dibentuk secara otomatis melalui pertukaran informasi antar-router.
>
> *All static routes are replaced by OSPF. Each router only advertises its own interfaces, and the routing table is formed automatically through information exchange between routers.*

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip route remove [find where static] on R1, R2, R3
- /ip route print (connected route only)
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /routing ospf instance add (router-id=1.1.1.1 / 2.2.2.2 / 3.3.3.3) and /routing ospf area add on R1, R2, R3
- /routing ospf interface-template on R1, R2, R3 (inter-router links as type=ptp, ether1 as passive)
```

#### Langkah Kerja - (c)

**Answer:**

```
put your prediction here: number of neighbors each router will have, and the routes R1 will learn
```

**Verifikasi:**

```
put your answer here (and screenshot) for:
- /routing ospf neighbor print
- /routing ospf interface print
- /ip route print where ospf
- comparison of R1's routing table with the end of Part B
```

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip address disable [find where interface=ether2] on R3, recorded duration until the IF-106 route disappears from R1's routing table
- /ip address enable [find where interface=ether2] on R3, recorded duration until the IF-106 route reappears
```

## Bagian D - Layanan Jaringan pada Topologi Routed

```
put your GNS3 topology screenshot for Part D here (with Node NAT attached to R1 ether3)
```

### Problem D.1 - Koneksi Ke Internet (NAT)

> Node NAT ditambahkan dan dihubungkan ke ether3 R1 melalui DHCP client. Rule firewall MASQUERADE dipasang agar seluruh jaringan dapat mengakses internet, dan default route didistribusikan ke R2 dan R3 melalui OSPF.
>
> *A NAT node is added and connected to R1's ether3 via DHCP client. A MASQUERADE firewall rule is installed so the whole network can access the internet, and the default route is redistributed to R2 and R3 through OSPF.*

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- Node NAT added and connected to R1 ether3
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip dhcp-client add interface=ether3 on R1
- /ip dhcp-client print
- /ip route print where dst-address=0.0.0.0/0
```

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip firewall nat add chain=srcnat out-interface=ether3 action=masquerade on R1
- /tool fetch url="http://google.com" mode=http on R1
```

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- /routing ospf instance set [find name=ospf1] redistribute-default=as-type-1 on R1
- /ip route print where ospf and /ip route print where dst-address=0.0.0.0/0 on R2 and R3
- ping -c 3 8.8.8.8 from PC-105 / SRV-106
```

### Problem D.2 - DNS Server dan HTTP Server

> SRV-106 dijadikan DNS server authoritative untuk zona `netics.org` dan HTTP server untuk `www.netics.org`. Kedua nama, `ns1.netics.org` dan `www.netics.org`, menunjuk ke `[IP Prefix].1.20`. Layanan diuji dari SRV-106 sendiri, kemudian dari Ruang Dosen dengan menyebutkan alamat DNS server secara eksplisit.
>
> *SRV-106 is made the authoritative DNS server for the `netics.org` zone and the HTTP server for `www.netics.org`. Both names, `ns1.netics.org` and `www.netics.org`, point to `[IP Prefix].1.20`. The service is tested from SRV-106 itself, then from the Lecturer Room by explicitly specifying the DNS server address.*

**Langkah Kerja (DNS Server - SRV-106):**

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- apk add nginx bind on SRV-106
- SRV-106 address still [IP Prefix].1.20/26, gateway [IP Prefix].1.1, reaches Ruang Dosen (ping -c 3 [IP Prefix].0.129)
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /root/named.conf zone definition for netics.org
- /root/db.netics.org zone file (ns1 and www -> [IP Prefix].1.20)
```

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- named-checkconf /root/named.conf
- named-checkzone netics.org /root/db.netics.org
```

#### Langkah Kerja - (d)

**Answer:**

```
put your answer here (and screenshot) for:
- named -c /root/named.conf running in a tmux split pane
```

**Langkah Kerja (HTTP Server - SRV-106):**

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here (and screenshot) for:
- /root/index.html content (with your Github team name)
```

#### Langkah Kerja - (f)

**Answer:**

```
put your answer here (and screenshot) for:
- /root/nginx.conf content
```

#### Langkah Kerja - (g)

**Answer:**

```
put your answer here (and screenshot) for:
- nginx -c /root/nginx.conf -g "daemon off;" running (alongside named, in tmux)
```

**Langkah Kerja Pengujian:**

#### Langkah Kerja - (h)

**Answer:**

```
put your prediction here: can PC-Dosen resolve www.netics.org without specifying a DNS server?
```

**Verifikasi:**

```
put your answer here (and screenshot) for:
- nslookup www.netics.org
- nslookup www.netics.org [IP Prefix].1.20
```

#### Langkah Kerja - (i)

**Answer:**

```
put your answer here (and screenshot) for:
- curl http://[IP Prefix].1.20
```

### Problem D.3 - Distribusi DNS melalui DHCP

> Alamat DNS server didistribusikan oleh DHCP server lokal pada setiap router, sehingga seluruh host di ketiga ruang dapat mengakses `http://www.netics.org` tanpa konfigurasi manual.
>
> *The DNS server address is distributed by the local DHCP server on each router, so every host in the three rooms can access `http://www.netics.org` without manual configuration.*

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip dhcp-server network set [find] dns-server=[IP Prefix].1.20 on R1, R2, R3
- /ip dhcp-server network print
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- ip addr flush / udhcpc -q on PC-Dosen, PC-105, PC-106, SRV-106
- cat /etc/resolv.conf on each host
```

#### Langkah Kerja - (c)

**Answer - Verifikasi berlapis dari setiap host:**

| Host | `nslookup www.netics.org` | `curl http://www.netics.org` |
| --- | --- | --- |
| PC-Dosen | | |
| PC-105 | | |
| PC-106 | | |
| SRV-106 | | |

```
put your web browser access screenshot here as well
```

## Bagian E - Firewall Pembatasan Antar-Subnet

> IF-105 hanya boleh menggunakan layanan DNS dan HTTP pada SRV-106. Ruang Dosen tidak dibatasi dan merupakan satu-satunya ruang yang boleh mengelola SRV-106 melalui SSH. Policy diterapkan pada R3 (melindungi SRV-106 di sisi tujuan) dan R2 (membatasi IF-105 di sisi sumber).
>
> *IF-105 may only use the DNS and HTTP services on SRV-106. The Lecturer Room is unrestricted and is the only room allowed to manage SRV-106 via SSH. The policy is applied on R3 (protecting SRV-106 on the destination side) and R2 (restricting IF-105 on the source side).*

**Answer - Tabel Policy (acuan):**

| No | Sumber -> Tujuan | Layanan | Keputusan |
| --- | --- | --- | --- |
| 1 | Seluruh ruang -> SRV-106 | DNS (UDP/TCP 53), HTTP (TCP 80), ICMP | Izinkan |
| 2 | Ruang Dosen -> SRV-106 | SSH (TCP 22) | Izinkan |
| 3 | Ruang lain -> SRV-106 | Layanan selain di atas | Tolak |
| 4 | IF-105 -> seluruh tujuan selain SRV-106 | Seluruh layanan | Tolak |
| 5 | Ruang Dosen dan IF-106 -> IF-105 | Seluruh layanan | Izinkan |

### Problem E.1 - Policy Akses Antar-Subnet

#### Langkah Kerja - (a)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip firewall filter rules on R3 protecting SRV-106 (established/related, invalid, DNS, HTTP, ICMP, SSH from Ruang Dosen, drop+log the rest)
```

#### Langkah Kerja - (b)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip firewall filter rules on R2 restricting IF-105 (established/related, invalid, DNS, HTTP, ICMP to SRV-106 only, drop+log the rest from ether1)
```

#### Langkah Kerja - (c)

**Answer:**

```
put your answer here (and screenshot) for:
- SSH server setup on SRV-106 (ssh-keygen -A, sshd_config, passwd root, /usr/sbin/sshd -D -f /root/sshd_config)
```

#### Langkah Kerja - (d)

**Answer - Tabel Pengujian:**

| No | Dari | Pengujian | Prediksi | Hasil |
| --- | --- | --- | --- | --- |
| 1 | PC-105 | `nslookup www.netics.org` | | |
| 2 | PC-105 | `curl http://www.netics.org` | | |
| 3 | PC-105 | `ping [IP Prefix].1.20` | | |
| 4 | PC-105 | `ssh <user>@[IP Prefix].1.20` | | |
| 5 | PC-105 | `ping <IP PC-Dosen>` | | |
| 6 | PC-105 | `ping [IP Prefix].0.1` (gateway sendiri) | | |
| 7 | PC-Dosen | `ping <IP PC-105>` | | |
| 8 | PC-Dosen | `ssh <user>@[IP Prefix].1.20` | | |
| 9 | PC-106 | `ssh <user>@[IP Prefix].1.20` | | |

#### Langkah Kerja - (e)

**Answer:**

```
put your answer here (and screenshot) for:
- /ip firewall filter print stats on R2 and R3
- /log print where message~"DROP"
```

AJK
