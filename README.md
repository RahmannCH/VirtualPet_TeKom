<p align="center">
  <img src="docs/readme/readme-banner.svg" alt="Banner Virtual Pet DFA" width="100%" />
</p>

<h1 align="center">Virtual Pet DFA</h1>

<p align="center">
  <strong>Hiu mahasiswa yang perilakunya dikendalikan DFA.</strong><br>
  <em>Tujuh state, empat aksi, transisi deterministik untuk belajar Teori Bahasa dan Automata.</em>
</p>

<p align="center">
  <a href="https://virtual-pet-tekom.vercel.app/"><strong>Buka Live Demo</strong></a> •
  <a href="#fitur-utama">Fitur</a> •
  <a href="#cara-memakai">Cara Memakai</a> •
  <a href="#menjalankan-lokal">Menjalankan Lokal</a> •
  <a href="#status-dan-batasan">Status dan Batasan</a>
</p>

## Tentang

Virtual Pet DFA adalah aplikasi web interaktif untuk mata kuliah Teori Bahasa dan Automata. Pet-nya seekor hiu mahasiswa, dan perilakunya bukan probabilitas, melainkan Deterministic Finite Automaton. Setiap aksi pengguna adalah simbol input yang memindahkan pet ke state berikutnya mengikuti tabel transisi yang pasti.

Demo publik berjalan di [virtual-pet-tekom.vercel.app](https://virtual-pet-tekom.vercel.app/).

## Visualisasi

![Tampilan Hero State Awal](docs/readme/01-hero-state-awal.svg)

*Hero State Awal dari demo publik.*

![Tampilan Aksi Feed](docs/readme/02-aksi-feed.svg)

*Aksi Feed dari demo publik.*

![Tampilan Rantai Study](docs/readme/03-rantai-study.svg)

*Rantai Study dari demo publik.*

![Tampilan State Dead](docs/readme/04-state-dead.svg)

*State Dead dari demo publik.*

![Tampilan Mobile](docs/readme/05-mobile.svg)

*Mobile dari demo publik.*

Screenshot asli dari demo publik, diurutkan dari layar utama ke layar pendukung.

## Fitur Utama

### 1. Tujuh State Pet

- NORMAL, HAPPY, HUNGRY, TIRED, BORED, SICK, dan DEAD.
- DEAD adalah state penyerap, tidak ada transisi keluar darinya.
- Kondisi awal dipilih acak dari state selain DEAD setiap simulasi dimulai.

### 2. Empat Aksi Input

- FEED memberi makan, PLAY bermain, SLEEP istirahat, dan STUDY kegiatan akademik.
- Hasil tiap aksi bergantung state saat ini, bukan acak.

### 3. Tabel Transisi yang Bisa Diaudit

- Seluruh 28 kombinasi state dan aksi terdefinisi pada tabel di bawah.
- Rantai belajar beruntun terlihat jelas, NORMAL ke BORED ke TIRED ke SICK ke DEAD.

### 4. Reset Simulasi

- Nama pet diisi di awal, lalu tombol acak kondisi awal memulai ulang simulasi dari state baru.

## Cara Memakai

1. Buka live demo dan isi nama pet.
2. Perhatikan state awal yang terpilih acak.
3. Tekan FEED, PLAY, SLEEP, atau STUDY dan amati state berubah sesuai tabel.
4. Coba rantai STUDY beruntun untuk melihat jalur burnout sampai DEAD.
5. Gunakan tombol acak kondisi awal lagi untuk reset.

## Teknologi

| Bagian | Teknologi | Kegunaan |
|---|---|---|
| Antarmuka | HTML dan CSS | index.html dan style.css |
| Logika DFA | JavaScript | script.js, tabel transisi state |
| Aset state | PNG | happy, hungry, sick, tired, bored, dead |
| Deployment | Vercel | Domain virtual-pet-tekom.vercel.app |

## Arsitektur

Model formalnya 5-tuple M sama dengan Q, Sigma, delta, q0, dan F. Q berisi tujuh state, Sigma berisi FEED, PLAY, SLEEP, dan STUDY, q0 dipilih acak dari Q tanpa DEAD, dan F hanya berisi DEAD. Tabel transisinya:

| State | FEED | PLAY | SLEEP | STUDY |
|---|---|---|---|---|
| NORMAL | HAPPY | HUNGRY | HAPPY | BORED |
| HAPPY | HAPPY | HUNGRY | HAPPY | NORMAL |
| HUNGRY | NORMAL | TIRED | HUNGRY | SICK |
| TIRED | NORMAL | SICK | NORMAL | SICK |
| BORED | NORMAL | HAPPY | NORMAL | TIRED |
| SICK | TIRED | DEAD | NORMAL | DEAD |
| DEAD | DEAD | DEAD | DEAD | DEAD |

## Struktur Direktori

```text
VirtualPet_TeKom/
├── index.html   # Antarmuka utama
├── style.css    # Tampilan dan animasi
├── script.js    # Logika DFA dan state
├── happy.png    # Aset state
├── hungry.png
├── sick.png
├── tired.png
├── bored.png
└── dead.png
```

## Menjalankan Lokal

```bash
git clone https://github.com/RahmannCH/VirtualPet_TeKom.git
cd VirtualPet_TeKom
```

Buka `index.html` di browser modern. Tidak ada instalasi dan tidak ada environment variable.

## Status dan Batasan

- Status: project tugas Teori Bahasa dan Automata yang terdeploy sebagai demo publik.
- Transisi bersifat deterministik, yang acak hanya pilihan state awal.
- Aset PNG state tersedia di repo, peran persisnya di antarmuka mengikuti source saat ini.
- Tidak ada penyimpanan progres antar sesi yang diklaim pada README ini.

## Lisensi

MIT untuk kode, lihat file [LICENSE](LICENSE). Aset PNG mengikuti hak pemilik aslinya bila bukan buatan sendiri.
