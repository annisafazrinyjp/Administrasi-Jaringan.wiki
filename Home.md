NAMA : ANNISA FAZRINY JUANT PUTRI
NIM : D11161004
TEKNIK INFORMATIKA 6B
PRAKTIKUM PRA UTS SESI 5 SAMPAI 6

Network Administration Tools 1-2
1 Ubuntu Server 16-04
2 Instalasi Ubuntu Server 16-04

Dalam melakukan tugas-tugas administrasi sistem, administrator sistem mau tidak mau akan banyak berhubungan dengan tools – tools pendukung. Tanpa bantuan tool ini pekerjaan administrasi akan sulit dijalankan. Ada banyak tools-tools yang tersedia, tapi di sini kita hanya membahas Etherman, Swatch, NMap dan TCPDump.


Tujuan
                 Dengan mempelajari tools-tools yang ada di system administrasi, di harapkan kita mampu menggunakan tools jaringan yang ada dan dapat memahami perintah - perintah dasar konfigurasi jaringan.            

               1.    Etherman / Etherape
 Etherman / Etherape adalah tools untuk memonitor jaringan dengan tampilan grafis. Tools ini dilengkapi dengan kemampuan menghasilkan grafik dari lapisan jaringan, mode IP dan TCP, serta menampilkan kegiatan network (jaringan) secara grafis. Kita dapat memfilter traffic apa saja yang mau ditampilkan secara grafis.

            Cara Instalasi :
            # sudo apt-get install etherape

 Contoh :
root@ubuntu:/home/eko# etherape













2.      Swatch
Swatch yang merupakan kependekan dari "Simple Watcher" dibuat untuk melakukan monitoring aktifitas dari suatu sistem, swatch akan berjalan sesuai dengan konfigurasi, di file inilah nantinya "pattern" yang akan di monitor dan aksi yang akan di lakukan apabila sesuai di definisikan/tentukan.

 Untuk mengawasi arp attack kita kali ini maka perlu di definisikan pattern apa yang akan kita watch dan yang akan kita eksekusi dalam file konfigurasinya.

Cara Instalasi :
#sudo apt-get install swatch


3.       NMap (Network Mapper )
NMap adalah sebuah tool open source untuk eksplorasi jaringan dan audit keamanan. Dengan NMap, kita dapat mengetahui komputer-komputer ( host ) apa saja yang sedang terhubung dalam sebuah jaringan, apa aplikasi yang sedang dijalankan komputer itu, apa sistem operasi komputer yang di pakai, apa tipe firewall yang digunakan, dan karakteristik lainnya di komputer.

            Cara instalasi :
            #sudo apt-get install nmap

Contoh :

eko@ubuntu:~$ nmap -v -A google.com

Starting Nmap 5.21 ( http://nmap.org ) at 2011-10-02 00:06 PDT
NSE: Loaded 36 scripts for scanning.
Initiating Ping Scan at 00:06
Scanning google.com (74.125.71.147) [2 ports]
Completed Ping Scan at 00:06, 0.70s elapsed (1 total hosts)
Initiating Parallel DNS resolution of 1 host. at 00:06
Completed Parallel DNS resolution of 1 host. at 00:06, 1.30s elapsed
Initiating Connect Scan at 00:06
Scanning google.com (74.125.71.147) [1000 ports]
Discovered open port 587/tcp on 74.125.71.147
Discovered open port 995/tcp on 74.125.71.147
Discovered open port 143/tcp on 74.125.71.147
Discovered open port 443/tcp on 74.125.71.147
Discovered open port 80/tcp on 74.125.71.147
Discovered open port 110/tcp on 74.125.71.147
Discovered open port 993/tcp on 74.125.71.147
Discovered open port 25/tcp on 74.125.71.147
Connect Scan Timing: About 8.75% done; ETC: 00:13 (0:05:44 remaining)
Connect Scan Timing: About 9.45% done; ETC: 00:18 (0:10:32 remaining)
Connect Scan Timing: About 14.95% done; ETC: 00:17 (0:09:12 remaining)
Connect Scan Timing: About 16.10% done; ETC: 00:20 (0:11:02 remaining)
Connect Scan Timing: About 23.80% done; ETC: 00:18 (0:08:26 remaining)
Connect Scan Timing: About 28.90% done; ETC: 00:17 (0:07:45 remaining)
Increasing send delay for 74.125.71.147 from 0 to 5 due to 11 out of 36 dropped probes since last increase.

4.       TCPDump
Tools ini mengijinkan kita untuk melakukan dumping terhadap lalu lintas jaringan komputer. TCPDump juga dapat digunakan untuk menguji IPv4, ICMPv4, IPv6, ICMPv6, UDP, TCP, SNMP, AFS BGP, RIP, PIM, DVMRP, IGMP, SMB, OSPF, NFS dan banyak lagi tipe data jaringan. Selain itu, kita juga dapat menggunakan tools ini untuk melakukan track down masalah network, mendeteksi “Ping Attacks”, dan memonitor kegiatan network.

            Cara Instalasi :
            #sudo apt-get install tcpdump

Contoh :
root@ubuntu:/home/eko# tcpdump -i eth0

tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on eth0, link-type EN10MB (Ethernet), capture size 65535 bytes

3-4	Dialin Server (Proxy dan DNS Server)
 + Prinsip Kerja DNS Server
Resolvers atau Client mengirimkan queries ke dalam name server, kemudian name server ini nantinya akan memeriksa local database, bisa juga dengan menghubungi sebuah name server yang lain.
Apabila ditemukan, akan langsung diberitahukan menuju resolvers atau client tadi, sebaliknya jika tidak ditemukan akan langsung mengirimkan sebuah failure message. Host tujuan dihubungi oleh client atau revolver memakai IP Address pemberian dari name server.
Adapun Client akan menjawab melalui 2 macam cara, yakni dengan bertanya pada sistem DNS Server lokal dan melakukan interpretasi hasil, serta melihat isi dari cachenya jika pertanyaan tasi sebelumnya pernah dipertanyakan lalu jawabannya disimpan pada cache miliknya.
+ Konsep dan Prinsip Kerja DNS
Bagaimana cara kerja DNS Server ini? Cara kerja dari DNS Server adalah dengan menerjemahkan sebuah nama jaringan komputer ke dalam bentuk IP Address, bisa juga dengan memetakan nama dari jaringan komputer tadi ke dalam alamat IP.
Adapun DNS Server dan Client DNS sendiri dinamakan sebagai name servers. Client atau revolver mengirimkan sebuah permintaan menuju name servers berbent queries. Name Server sendiri nantinya memproses melalui cara pengecekan menuju local database DNS.
Kemudian jika yang dicari ternyata tak ada dalam local database, sehingga name servers tadilah yang nantinya menghubungi jaringan name servers yang lainnya. Bisa juga DNS yang bertugas mengirimkan sebuah message failure apabila permintaan pada client tak ditemukan.
Biasanya proses yang terjadi di atas dinamakan Forward Lookup Query, di mana permintaan client akan di proses melalui pemetaan host ke dalam IP Address.
+ Installasi DNS
Instalasi
root@server:~# apt-get install bind9
Konfigurasi
Pindah ke direktori /etc/bind
root@server:~# cd /etc/bind
Sunting file konfigurasi named.conf.local (file konfigurasi yang berisi konfigurasi nama domain , tipe dns server dan lokasi forward zone dan reverse zone).
root@server: /etc/bind # nano named.conf.local
Lalu tambahkan beberapa baris berikut kedalam file
zone "10.168.192.in-addr.arpa" IN {

        type master;

        file "/etc/bind/db.reverse";

        };

zone "ketikbagi.id" IN {

        type master;

        file "/etc/bind/db.forward";

        };

Buat file forward zone atau dapat juga menyalin file konfigurasi db.local.
root@server: /etc/bind# cp db.local db.forward
Sunting isi file db.forward dan sesuaikan seperti berikut.
root@server: /etc/bind# nano db.forward

;

; BIND data file for local loopback interface

;

$TTL    604800

@       IN      SOA     ketikbagi.id.     root.ketikbagi.id. (

                              2         ; Serial

                         604800         ; Refresh

                          86400         ; Retry

                        2419200         ; Expire

                         604800 )       ; Negative Cache TTL

;

@       IN      NS      ketikbagi.id.

@       IN      A         192.168.10.1

www  IN      A       192.168.10.1

ftp      IN      A       192.168.10.1

mail    IN      A       192.168.10.1
Buat file Reverse zone ,atau dapat juga dengan menyalin file konfigurasi db.127
root@server: /etc/bind# cp db.127 db.reverse
Sunting file db.reverse dan sesuaikan seperti berikut.
root@server: /etc/bind# nano db.reverse

;

; BIND reverse data file for local loopback interface

;

$TTL    604800

@       IN      SOA     ketikbagi.id. root.ketikbagi.id. (

                              1         ; Serial

                         604800         ; Refresh

                          86400         ; Retry

                        2419200         ; Expire

                         604800 )       ; Negative Cache TTL

;

@       IN      NS      ketikbagi.id.

1       IN      PTR     menit.net.

File Konfigurasi resolv.conf
root@server:/etc/bind# nano /etc/resolv.conf

search ketikbagi.id

nameserver 192.168.10.1

nameserver 192.168.43.1
Restart layanan Bind9
root@server:/etc/bind# service bind9 restart


Pengujian
Dari sisi server. Gunakan perintah dig atau nslookup.

Dari sisi client. Gunakan perintah nslookup dan ping untuk cek koneksi dengan DNS server.
+ Testing DNS Server
Ada 4 cara untuk menguji DNS Server. Misal, kita akan menguji server www.batan.go.id. Pengujiannya adalah :
dig www.batan.go.id any
nslookup www.batan.go.id
host www.batan.go.id
ping www.batan.go.id
Di bawah ini akan diberikan contoh hasil pengujian yang berhasil. Sebagai contoh adalah host www.detik.com

Pengujian dengan DIG :
[root@serpong4] /etc/namedb # dig www.detik.com any

; <<>> DiG 9.3.2-P2 <<>> www.detik.com any
;; global options:  printcmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 16852  ;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 2, ADDITIONAL: 3    ;; QUESTION SECTION:  ;www.detik.com.   IN ANY    ;; ANSWER SECTION:  www.detik.com.  79752 IN CNAME  detik.com.    ;; AUTHORITY SECTION:  detik.com.  79628 IN NS ns1.duniadetik.com.  detik.com.  79628 IN NS ns1.detik.net.id.    ;; ADDITIONAL SECTION:  ns1.detik.net.id. 79789 IN A 203.190.240.131  ns1.detik.net.id. 79789 IN AAAA 2402:a000:0:3::131  ns1.duniadetik.com. 81530 IN A 202.158.66.17    ;; Query time: 0 msec  ;; SERVER: 202.46.1.2#53(202.46.1.2)  ;; WHEN: Thu Dec 24 14:32:38 2009  ;; MSG SIZE  rcvd: 164  [root@serpong4] /etc/namedb # 

Pengujian dengan NSLOOKUP :
[root@serpong4] ~ # nslookup www.detik.com
Server:        202.46.1.2
Address:    202.46.1.2#53

Non-authoritative answer:
www.detik.com    canonical name = detik.com.
Name:    detik.com
Address: 203.190.241.201
Name:    detik.com
Address: 202.158.66.92
Name:    detik.com
Address: 203.190.241.43

[root@serpong4] ~ #
Pengujian dengan HOST :
[root@serpong4] ~ # host www.detik.com
www.detik.com is an alias for detik.com.
detik.com has address 203.190.241.43
detik.com has address 203.190.241.201
detik.com has address 202.158.66.92
www.detik.com is an alias for detik.com.
www.detik.com is an alias for detik.com.
detik.com mail is handled by 10 mail3.agrakom.com.
[root@serpong4] ~ #
Pengujian dengan PING :
[root@serpong4] ~ # ping www.detik.com
PING detik.com (203.190.241.201): 56 data bytes
64 bytes from 203.190.241.201: icmp_seq=0 ttl=60 time=1.775 ms
64 bytes from 203.190.241.201: icmp_seq=1 ttl=60 time=0.980 ms
64 bytes from 203.190.241.201: icmp_seq=2 ttl=60 time=1.339 ms
64 bytes from 203.190.241.201: icmp_seq=3 ttl=60 time=1.363 ms
^C
--- detik.com ping statistics ---
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max/stddev = 0.980/1.364/1.775/0.282 ms
[root@serpong4] ~ # 

Untuk pembanding, akan ditampilkan hasil pengujian yang tidak sukses. Dalam kesempatan ini akan diuji host www.batan.go.id.

Pengujian dengan DIG :
[root@serpong4] ~ # dig www.batan.go.id any

; <<>> DiG 9.3.2-P2 <<>> www.batan.go.id any
;; global options: printcmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 12984 ;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 0 ;; QUESTION SECTION: ;www.batan.go.id. IN ANY ;; Query time: 0 msec ;; SERVER: 202.46.1.2#53(202.46.1.2) ;; WHEN: Thu Dec 24 13:50:53 2009 ;; MSG SIZE rcvd: 33 [root@serpong4] ~ # 

Pengujian dengan NSLOOKUP :
[root@serpong4] ~ # nslookup www.batan.go.id
Server: 202.46.1.2
Address: 202.46.1.2#53

** server can't find www.batan.go.id: SERVFAIL

[root@serpong4] ~ #

Pengujian dengan HOST :
[root@serpong4] ~ # host www.batan.go.id
Host www.batan.go.id not found: 2(SERVFAIL)
[root@serpong4] ~ #

Pengujian dengan PING :
[root@serpong4] ~ # ping www.batan.go.id
ping: cannot resolve www.batan.go.id: No address associated with name
[root@serpong4] ~ #
+ Testing Proxy Server
Cara Test Proxy Server
Untuk memeriksa apakah proxy server sudah benar-benar melakukan cache, dan juga menampilkannya di browser, kita memerlukan test.

Requirement
Buka dua atau lebih web browser (misal Firefox + Internet Explorer). Setting kedua browser tersebut untuk menggunakan proxy server yang sama. Untuk tutorial bagaimana mensetting browser, silahkan lihat disini.

Cara Test
Masukkan URL http://www.lagado.com/tools/cache-test di salah satu browser dulu dan tekan enter. Berikutnya akan muncul halaman Cache Test. Perhatikan pada page serial number. Perhatikan angkanya.

Biarkan halaman ini tetap terbuka. Selanjutnya kita masukkan URL yang sama ke browser kedua, semisal IE. Setelah halaman cache test terbuka, perhatikan lagi page serial numbernya.

Jika page serial number di browser pertama dan kedua sama, maka SELAMAT! proxy server anda sukses melakukan cache :)

+ 5-6	Telnet Server, FTP Server, SSH Server dan SFTP
+Konsep remote connection.
Istilah remote akses dan remote desktop tentu bukanlah hal baru di dunia jaringan, hampir semua instansi perkantoran yang sudah mengimplementasikan atau  teknologi jaringan pasti setidaknya sudah memanfaatkan teknologi remote desktop dan remote akses untuk mengadministrasi dan mengelola jaringan dengan lebih praktis dan lebih baik dari jarak jauh.

Seperti misalnya di kantor yang memiliki komputer server yang letaknya di gedung khusus secara terpisah, server pada umumnya tidak dilengkapi dengan monitor maupun keyboard, untuk mengendalikan server tersebut biasanya admin jaringan menggunakan teknologi remote desktop dan remote akses, caranya cukup mengaktifkan aplikasi remote desktop di komputer server atau komputer target, maka komputer target tersebut bisa dikendalikan dari jarak jauh menggunakan komputer client atau komputer lainnya yang terhubung ke jaringan, baik jaringan local maupun jaringan internet.


+Contoh-contoh remote connection.
Ada banyak sekali aplikasi remote desktop baik disediakan oleh sistem operasi, seperti msalnya windows ataupun disediakan oleh aplikasi pihak ke 3.
berikut adalah beberapa contoh aplikasi remote desktop yang banyak digunakan saat ini:

Windows Remote desktop, merupakan aplikasi yang sudah disediakan oleh sistem operasi windows
Team Viewer, sebuah aplikasi remote desktop yang disediakan oleh pihak ke 3 (bukan bawaan sistem operasi) yang dapat digunakan untuk mengontrol komputer lain dari jarak jauh, aplikasi ini lengkap dengan fitur chatng dan video call, dan banyak digunakan oleh pengembang software untuk berkolaborasi dalam mengembangkan sebuah software di tempat yang berbeda. Team viewer kini tersedia untuk versi desktop dan juga versi mobile, sehingga komputer bisa dikendalikan melalui perangkat HP.
Unified Remote Desktop, ini adalah aplikasi remote desktop yang dapat diintegrasikan dengan perangkat mobile, artinya sebuah komputer bisa dikendalikan melalui perangkat mobile seperti smartphone,tablet maupun hp, Untuk mengendalikan komputer menggunakan perangkat hp, maka aplikasi ini harus diinstal di komputer target, dan hp untuk mengendalikannya harus juga diinstal yang versi mobile, aplikasi ini banyak digunakan untuk media persentasi.
+Instalasi dan konfigurasi Telnet
1. Yang paling utama dari yang pertama adalah terhubung dengan internet.

2. Jika sudah, sekarang kita Install Telnet dengan perintah

2

Tunggu proses Install hingga selesai.
1

3. Kemudian cek installasi telnet apakah sudah terinstall atau belum dengan perintah

3

4. Selanjutnya, buka file xinetd.d/telnet dengan perintah

0

5

Setelah terbuka, edit “disable = yes” menjadi “disable = no”.
Tekan I untuk mode INSERT (edit) dan tekan Esc untuk mode Command
6

Jika sudah, tekan :wq untuk menyimpan perubahan.
5. Selanjutnya Start Xinetd dengan perintah:

7

Xinetd (extended internet services daemon) adalah program yang menggantikan peran program inetd pada versi Linux terdahulu. Program Xinetd digunakan untuk mendengarkan ada tidaknya koneksi pada socket internet tertentu dan meminta suatu program untuk melayan permintaan.
6. Kemudian kita buat Xinetd dan Telnet hidup secara otomatis. Jadi ketika Sistem kita restart maka kita tidak perlu menghidupkannya kembali karena keduanya akan hidup mengikuti Sistem Operasi. Gunakan perintah:

8

7. Selanjutnya, buka Firewall Configuration yang berada di direktori /etc/sysconfig dengan perintah:

9

Inilah isi file iptables.
10

8. Tambahkan:

Untuk apa menambahkan itu? Untuk membuka port 23 agar Firewall mengizinkan telnet berkomunikasi melewati port 23.
Tekan I untuk mode INSERT (edit) dan tekan Esc untuk mode Command
11

Jika sudah, tekan :wq untuk menyimpan perubahan.
9. Restart file Firewall dengan perintah:

12

10. Sekarang buat user untuk login melalui telnet dengan perintah:

13

11. Konfigurasi Telnet Server di CentOS 6.6 telah selesai, sekarang kita konfigurasi Telnet Client di Windows 7. Pertama yang kita lakukan adalah membuka ” Open Network and Sharing Center”

14

12. Klik Change adapter Settings.

15

13. Double Klik Local Area Network.

16

14. Klik Properties.

17

15. Double Klik Internet Protocol Version 4 (TCP/IPv4).

18

16. Atur IP address, Subnet mask, Default gateway dan DNSnya. Buat agar terhubung dengan Server atau jadikan satu jaringan dengan server. Jika sudah Klik OK.
19

17. Selanjutnya kita ke Control Panel.

20

18. Klik Programs

21

19. Klik Turn Windows features on or off.

22

20. Ceklist 3 features yang ada di kotak merah. Jika telah di ceklist, klik OK.

23

24

21. Sekarang kita Test.

Buka PuTTY. Jika belum memiliki aplikasi PuTTY dapat di Download di PuTTY
Masukan IP Server. Ingat! Kita menggunakan Telnet. Klik Open.
25

Login dengan User yang telah dibuat sebelumnya.
26

Instalasi dan Konfigurasi Telnet telah selesai.
KESIMPULAN
Telnet adalah protokol yang digunakan untuk berkomunikasi dalam jaringan, setelah kita melakukan Instalasi, Konfigurasi dan Simulasi Keamanan Telnet kita dapat melihat bahwa Telnet merupakan Protokol yang tidak aman untuk berkomunikasi di jaringan. Kenapa? Karena data yang melewati protokol Telnet tidak terenkripsi atau tidak di samarkan, sehingga memudahkan hacker untuk mengambil data yang melewati protokol Telnet.

+Testing Telnet.
Anda dapat melakukan ini dengan mengeksekusi Command Prompt (Start -> Run -> cmd)

Setelah Anda mendapatkan command prompt Anda dapat menguji port dengan menulis ini pada command prompt

telnet localhost PORTNUMBER
+Konsep FTP Server
Pada FTP terdapat sebuah model FTP, model FTP adalah standar yang mampu mendeskripsikan sebuah operasi sederhana. Model FTP memiliki tugas mendefinisikan perintah yang berpartisipasi dalam sebuah perpindahan file dari kedua kanal komunikasi yang terbentuk serta komponen-komponen FTP yang mengatur kedua kanal dan definisi terminologi yang digunakan untuk komponen-komponen tersebut.

Sesuai namanya yaitu file transfer protocol (FTP) yang berarti segala prosesnya masuk dalam protokol client dan server. Client FTP disebut sebagai user, dimana para pengguna FTP melakukan perintah dan proses dari mesin yang disebut client.
Proses ini berupa serangkaian operasi pada perangkat lunak FTP. Sedangkan pengertian File transfer protocol server atau FTP server adalah tempat dimana FTP client terhubung dan melakukan proses yang berlangsung.
+Instalasi dan Konfigurasi FTP server
1. Buka terminal root, lalu ketikkan perintah
    apt-get install proftpd
2. Sekarang coba akses alamat ftp://ip.address.server/pada browser client. Jika muncul permintaan login seperti di bawah ini, berarti instalasi sudah berhasil.
3. Cek isi direktori /home, disitu akan terdapat user ftp.
4. Bukalah file /etc/proftpd/profpd.conf menggunakan teks editor. Perintahnya nano /etc/proftpd/proftpd.conf . Kemudian temukan baris # DefaultRoot dan hilangkan tanda pagar didepannya dan simpan file konfigurasi. 
5. Kemudian restart service ftp dengan perintah /etc/init.d/proftpd restart
6. Untuk membuat anonymous ( jadi kalo kita mau akses ngga perlu login ) ftp server, edit kembali file /etc/proftpd/proftpd.conf. Cari sintak – sintak seperti gambar dibawah ini dan hilangkan semua tanda pagar di depan setiap sintak mulai baris “Anonymous~ftp>” sampai baris <Anonymous>.
7. Simpan file konfigurasi dan restart service proftpd. Akses kembali FTP server pada browser client dan lihat hasilnya, apakah harus login atau tidak.

8. Agar user ftp mengizinkan hak aksesnya. Kita harus melakukan chmod terlebih dahulu dengan perintah chmod 777 ftp.
9. Saat login anonymous diaktifkan,sebenernya setiap pengguna yang mengakses ftp juga tetap menggunakan user. Hanya saja, tidak nampak. User yang kita gunakan saat melakukan akses anonymous adalah ftp. Sedangkan direktori “/home/ftp” merupakan home directory dari user ftp. Jadi jika kita ingin mengganti direktori yang diakses saat login ftp, kita hanya perlu mengarahkan home directory user ke direktori yang diinginkan. Contoh : mengganti home directory user ftp dari direktori /home/ftp ke direktori /var/www . Usermod –d /var/www/ ftp. Kemudian akses ftp server melalui browser.
10. Install filezilla pada client. Cobalah melakukan koneksi ke server ftp. Buka filezilla lalu cobalah mengupload file  (misalnya kita upload folder IP Calculator)

11. Setelah itu akses kembali melalui browser client (ini adalah folder yang diupload melalui filezilla tadi)
+Testing FTP server
FTP Server
 A. Instalasi FTP Server
FTP (File Transport Protocol) menggunakan protokol TCP untuk mengirimkan data/file. Dengan FTP kita dapat melakukan :
Melihat daftar file pada direktori di komputer server.
Mengganti nama ataupun menghapus file di komputer server.
Mentranfer file ke komputer server dari komputer client (Upload).
Mentranfer file dari komputer server ke komputer client (Download).

Paket software yang akan diinstalasi adalah Proftpd.
Paket software ini ada di disc DVD 1, jadi masukan disc tersebut kedalam DVD ROM. Lakukan instalasi dengan cara mengetikan perintah seperti berikut.

# apt-get  install  proftpd   Enter

Jawab pertanyaan dengan menekan tombol huruf "y" di keyboard untuk melanjutkan proses instalasi proftpd.
+ Konsep SSH dan SFTP.
SSH adalah aplikasi pengganti remote login seperti telnet, rsh, dan rlogin, yang jauh lebih aman. Dikembangkan pertamakali oleh OpenBSD project dan kemudian versi rilis p (port) di-manage oleh team porting ke sistem operasi lainnya, termasuk sistem operasi Linux. Fungsi utama aplikasi ini adalah untuk mengakses mesin secara remote. Bentuk akses remote yang bisa diperoleh adalah akses pada mode teks maupun mode grafis/X apabila konfigurasinya mengijinkan. scp yang merupakan anggota keluarga ssh adalah aplikasi pengganti rcp yang aman, keluarga lainnya adalah sftp yang dapat digunakan sebagai pengganti ftp.

Dengan SSH, semua percakapan antara server dan klien di-enkripsi. Artinya, apabila percakapan tersebut disadap, penyadap tidak mungkin memahami isinya. Bayangkan seandainya Anda sedang melakukan maintenance server dari jauh, tentunya dengan account yang punya hak khusus, tanpa setahu Anda, account dan password tersebut disadap orang lain, kemudian server Anda diobrak-abrik setelahnya.

Lebih jauh lagi, SSH memungkinkan kita mengamankan koneksi dari pembajakan (Anda sedang terhubung sebagai root ke server, tiba-tiba di tengah jalan ada sabotase, yang tanpa perlu tahu username maupun password Anda bisa langsung melanjutkan sesi Anda yang sedang aktif, dan tentu saja dengan hak sebagai root).

Implementasi SSH yang banyak dipakai saat ini adalah OpenSSH http://www.openssh.org/. Aplikasi ini telah di-port ke berbagai distro Linux. Tinggal diinstall saja tanpa Anda harus compile dari source.

Bila memungkinkan, anda dianjurkan untuk menggunakan protocol versi 2 (dua) dari SSH. Karena SSH2 menyediakan mekanisme enkripsi yang lebih baik sehingga setiap sesi remote login anda lebih terjaga kerahasiannya.
+Instalasi dan konfigursi SSH dan SFTP.
Langkah-langkahnya sebagai berikut:

1. install dulu paket ssh, caranya:
         sudo apt-get install ssh

ket: sebenarnya dengan satu perintah ini ssh sudah jalan, tapi kita coba konfigurasinya

2. buka file sshd_config
         sudo nano /etc/ssh/sshd_config

3. cari tulisan
         Port 22

ganti dengan:
         Port 4114

ket: ini dimaksudkan agar port ssh kita tidak gampang ditebak orang, anda bisa menggunakan port sesuai kebutuhan anda. port 4114 adalah permisalan saja.

4. Kemudian juga cari tulisan:
         PermitRootLogin yes

ganti dengan:
         PermitRootLogin no

Ket: ini agar orang lain tidak bisa connect langsung ke akses root, jadi harus lewat user biasa dulu.

5. Simpan dengan menekan
         ctrl+x tekan y kemudian enter

6. restart SSH
          sudo /etc/init.d/ssh restart

tes hasil konfigurasi:
1. coba buka program putty dengan meremote komputer server make port biasa (22), maka     proses remote akan gagal.
2. coba buka program putty dengan dengan langsung masuk ke rootnya. maka proses juga akan gagal.

Note: konfigurasi diatas hanyalah sebatas agar meremote komputer server bisa sedikit lebih aman.



Secara umum, apa yang dapat secure shell lindungi:
>>  IP spoofing, dimana suatu host mengirim paket dan berpura-pura sebagai host yang dipercaya (trusted host). Dengan host authentication, Secure shell dapat mencegah atau meminimasi terjadinya kejahatan ini.
>>    IP Source routing
>>   DNS Spoofing
>>  Penangkapan password yang dikirim dalam cleartext
>>  Serangan pada koneksi.
            Kerugian penggunaan Secure shell adalah lebih lambat daripada telnet karena harus dienkrip terlebih dahulu. Enkripsi membutuhkan kerja CPU dan memori yang besar. Namun, SSH2 telah menyempurnakan banyak hal sehingga boleh dikatakan, perbedaannya kini sangatlah kecil.

   B. SFTP

SFTP (Secure File Transfer Protocol) adalah proses transfer file menggunakan protokol SSH. Pada sistem operasi windows sangat banyak sekali software yang bisa digunakan untuk proses SFTP, yang paling populer adalah WinSCP dan CoreFTP. Pada tutorial ini saya akan menjelaskan bagai mana cara menginstal aplikasi FTPcube sebagai aplikasi SFTP di linux pada sistem operasi Ubuntu.
Sebenarnya ubuntu sudah memiliki semua librari yang dibutuhkan untuk menginstal FTPcube namun nama librarinya yang berbeda. Sehingga kita membutuhkan dua librari yang harus diinstal terlebih dahulu yaitu wxPython = python-pythoncard dan paramiko = python-paramiko. Berikut ini langkah-langkahnya
·           Download dulu aplikasi FTPcube disini
·           ketik perintah

          sudo apt-get install python-pythoncard 

·           ketik perintah

         sudo apt-get install python-paramiko

·           masuk ke direktori tempat anda mendownload aplikasi FTPcube kemudian ketik

          tar xvzf ftpcube-0.5.1.tar.gz 

·           kemudian masuk kedirektori ftpcube ketik

          cd ftpcube-0.5.1/

·           install ftpcube dengan mengetik

          sudo python setup.py install 

·           setelah proses instalasi selesai untuk memulai memakai aplikasi pada terminal   ketik

            ftpcube 
+SFTP install dan konfogurasi 
 ketik perintah

          sudo apt-get install python-pythoncard 

·           ketik perintah

         sudo apt-get install python-paramiko

·           masuk ke direktori tempat anda mendownload aplikasi FTPcube kemudian ketik

          tar xvzf ftpcube-0.5.1.tar.gz 

·           kemudian masuk kedirektori ftpcube ketik

          cd ftpcube-0.5.1/

·           install ftpcube dengan mengetik

          sudo python setup.py install 

·           setelah proses instalasi selesai untuk memulai memakai aplikasi pada terminal   ketik

            ftpcube 

+ Testing SSH dan SFTP.
testing SFTP :+1: 
      Mencoba service sftp
Perintah-perintah  berikut ini akan berhubungan dengan service sftp. Jika anda duduk di kiri, ketiklah perintah berikut ini. Jika anda duduk sebelah kanan, sesuaikan dengan perintah sejenis.
# hostname                 -- catat nama hostnya
# su –l userkiri           -- mengganti user
$ pwd                      -- home dir. userkiri
$ whoami 
# sftp pckanan 
  userkiri@pckanan's password: *******
  Last login: Wed May  5 08:46:13 2004
sftp> whoami
sftp> finger           -- ada berapa orang yang login ?  
sftp> hostname         -- skr anda ada dimana ?
sftp> pwd              -- dimana home direktory anda ?
sftp> exit 
$ hostname         -- kembali ke pc asal  
 + testing SSH :

tes hasil konfigurasi:
1. coba buka program putty dengan meremote komputer server make port biasa (22), maka     proses remote akan gagal.
2. coba buka program putty dengan dengan langsung masuk ke rootnya. maka proses juga akan gagal.

Note: konfigurasi diatas hanyalah sebatas agar meremote komputer server bisa sedikit lebih aman.

