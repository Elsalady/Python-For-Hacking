# Laporan Analisa Socket Programming: TCP vs UDP

Nama: Elsa Lady Dia Fatma
NRP: 3124521025

## Pendahuluan
Laporan ini mendokumentasikan hasil eksperimen dasar *Socket Programming* menggunakan bahasa pemrograman Python. Tujuan dari percobaan ini adalah untuk memahami perbedaan fundamental antara protokol **TCP (Transmission Control Protocol)** dan **UDP (User Datagram Protocol)**, serta bagaimana keduanya diimplementasikan dalam arsitektur *Client-Server*. Pemahaman ini merupakan fondasi penting dalam bidang keamanan siber (*Cyber Security*) dan *Network Hacking*.

## 1. Implementasi TCP (Connection-Oriented)

TCP adalah protokol yang berorientasi pada koneksi (*connection-oriented*), yang berarti jalur komunikasi harus dibangun terlebih dahulu (handshake) sebelum data dikirim. TCP menjamin data sampai dengan urutan yang benar dan tanpa kerusakan.

### File yang dianalisa:
* **Lokasi Folder:** `tcp/`
* **Server:** `tcp/server.py`
* **Client:** `tcp/client.py`

### Analisa Kode

#### A. Server (`tcp/server.py`)
Server TCP menggunakan `socket.SOCK_STREAM`.
1.  **Binding & Listening:** Server mengikat IP `127.0.0.1` dan port `6677`, lalu mendengarkan (*listen*) koneksi masuk dengan antrian maksimal 5 klien.
2.  **Accepting Connection:** `server.accept()` memblokir eksekusi sampai ada klien yang terhubung. Saat terhubung, server mencetak IP dan Port klien.
3.  **Processing:**
    * Menerima data string dari klien (`client.recv`).
    * Mengubah string tersebut menjadi huruf kapital (`string.upper()`).
    * Mengirimkan kembali string yang sudah diubah ke klien.
4.  **Closing:** Menutup koneksi setelah satu kali pertukaran pesan.

#### B. Client (`tcp/client.py`)
1.  **Connection:** Klien membuat socket dan langsung melakukan `connect()` ke IP dan Port server.
2.  **Input & Send:** Meminta input string dari pengguna (`input()`) dan mengirimkannya ke server.
3.  **Receive:** Menunggu balasan dari server dan menampilkannya ke layar.

### Alur Eksekusi TCP
1.  Server dinyalakan -> Menunggu koneksi.
2.  Klien dinyalakan -> Melakukan *handshake* -> Terhubung ("Connection Established").
3.  Klien kirim: "halo dunia" -> Server terima, ubah jadi "HALO DUNIA" -> Kirim balik.
4.  Klien terima "HALO DUNIA".
5.  Koneksi diputus.

![server.py](tcpServer.png)

![client.py](tcpClient.png)
---

## 2. Implementasi UDP (Connectionless)

UDP adalah protokol tanpa koneksi (*connectionless*). Tidak ada *handshake* awal; pengirim cukup "melemparkan" paket data ke alamat tujuan tanpa memastikan apakah penerima siap atau apakah data benar-benar sampai.

### File yang dianalisa:
* **Server:** `udpServer.py`
* **Client:** `udpSocket.py`

### Analisa Kode

#### A. Server (`udpServer.py`)
Server UDP menggunakan `socket.SOCK_DGRAM`.
1.  **Binding:** Server mengikat IP `127.0.0.1` dan port `9997`. Berbeda dengan TCP, tidak ada perintah `.listen()` atau `.accept()`.
2.  **Receive Loop:** Menggunakan `while(True)` untuk terus menerus menerima paket.
3.  **Data Handling:**
    * `recvfrom(buffer)` menerima data dan alamat pengirim sekaligus.
    * Server mencetak pesan yang diterima dan alamat IP pengirim.
    * Server langsung membalas ke alamat pengirim menggunakan `sendto()`.

#### B. Client (`udpSocket.py`)
1.  **No Connection:** Klien **tidak** melakukan `connect()`.
2.  **Send:** Langsung mengirim data ("Halo Firda") ke target spesifik (`sendto`).
3.  **Receive:** Menunggu balasan dari server (`recvfrom`) dan menampilkannya.

### Alur Eksekusi UDP
1.  Server dinyalakan -> Diam (menunggu paket datang).
2.  Klien mengirim paket "Halo Firda" ke server.
3.  Server menerima paket, mencetak pesan, dan langsung membalas "Selamat datang di UDP Server".
4.  Klien menerima balasan tersebut.

![udpServer.py](udpServer.png)

![udpSocket.py](udpClient.png)
---

## 3. Perbandingan & Kesimpulan (Perspektif Hacking)

Berikut adalah tabel perbandingan berdasarkan percobaan di atas:

| Fitur | TCP (`SOCK_STREAM`) | UDP (`SOCK_DGRAM`) |
| :--- | :--- | :--- |
| **Koneksi** | Butuh koneksi (*Handshake*) | Tanpa koneksi (*Fire and Forget*) |
| **Keandalan** | Tinggi (Data dijamin sampai & urut) | Rendah (Paket bisa hilang/acak) |
| **Kecepatan** | Lebih lambat (overhead tinggi) | Sangat cepat (overhead rendah) |
| **Kode Python** | `connect()`, `listen()`, `accept()` | `sendto()`, `recvfrom()` |

### Implikasi dalam Keamanan (*Security Context*)

1.  **TCP (Reliability):**
    * Digunakan untuk **Reverse Shell** atau **Bind Shell** karena kita membutuhkan kepastian bahwa setiap perintah yang kita ketikkan dieksekusi oleh korban dan hasilnya dikirim kembali secara utuh. Jika menggunakan UDP, perintah terminal bisa hilang di tengah jalan.
    * Digunakan untuk transfer data/file eksfiltrasi.

2.  **UDP (Speed & Stealth):**
    * Sering digunakan untuk **DoS (Denial of Service)** attack karena penyerang bisa mengirim paket sampah sebanyak-banyaknya tanpa peduli paket itu diterima atau tidak.
    * Digunakan untuk **Scanning** jaringan yang cepat.
    * Sulit dilacak sesi koneksinya karena tidak ada status koneksi yang persisten (stateless).

## Penutup
Percobaan ini berhasil mendemonstrasikan perbedaan mendasar antara komunikasi TCP dan UDP menggunakan Python. Pemilihan protokol yang tepat sangat bergantung pada tujuan aplikasi yang dibangun, apakah memprioritaskan keutuhan data (TCP) atau kecepatan transmisi (UDP).