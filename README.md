# Kumpulan Game (Phaser.js) — Snake & Lumenia

Repository ini berisi dua game berbasis **Phaser.js** yang dijalankan langsung dari file HTML:

- **Snake Arcade** (`snake.html`)
- **Lumenia** (`lumine.html`)

Tidak ada proses build (tiada npm/webpack). Jalankan game cukup dengan membuka file HTML di browser.

---

## Daftar Game

### 1) Snake Arcade (`snake.html`)

Game klasik Snake:

- Makan makanan untuk menambah skor
- Collision dengan tubuh atau tembok mengakibatkan **Game Over**
- **Best Score** tersimpan di `localStorage` (key: `snakeHighScore`)
- Ada kondisi **win** ketika papan terisi penuh (tidak ada sel kosong)

Kontrol:

- **Arrow Keys** untuk arah
- **Space** untuk Pause
- Tombol **Restart**
- Tombol arah (Up/Left/Down/Right)
- Dukungan **Swipe gesture** (touch)

---

### 2) Lumenia (`lumine.html`)

Game bertema cahaya dan bayangan:

- Kamu mengendalikan “Lumenia” untuk **mengumpulkan orb**
- Orb menambah skor
- Bayangan mengejar dan mengurangi nyawa
- Ketika nyawa habis → **Game Over**
- Setelah terkena shadow ada periode **invincible** singkat

Kontrol:

- Keyboard: `← → ↑ ↓` atau `A D W S`

Catatan teknis:

- Visual dibuat dengan **graphics procedural** (tanpa asset eksternal)
- Menggunakan **Arcade Physics** Phaser

---

## Cara Menjalankan

1. Buka file langsung di browser:
   - `snake.html`
   - `lumine.html`

Gunakan browser modern (Chrome/Edge/Firefox).

---

## Teknologi

- **Phaser.js**
- HTML/CSS/JavaScript
- Font Awesome (digunakan pada `snake.html` via CDN)

---

## Struktur File

- `snake.html` — game Snake lengkap (UI + Phaser + input)
- `lumine.html` — game Lumenia lengkap (scene Phaser + spawn orb/shadow + UI)
