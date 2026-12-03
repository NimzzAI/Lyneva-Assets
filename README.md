# Lyneva Assets

Database aset (gambar, game, quotes) buat bot WhatsApp & Telegram **Lyneva** by **Nimzz**.

Repo: https://github.com/NimzzAI/Lyneva-Assets

## Struktur

```
Image/
├── image/            list link gambar per karakter/kategori (.json)
└── stc/              stiker (1.webp - 16.webp)
Games/                soal game (tebakgambar, family100, dll)
Music/
└── sad-music/        audio (opsional)
Quotes/
└── quotes-source/    quotes, pantun, puisi, fakta
Extra/                koleksi tambahan (belum dipakai bot)
```

## Format

| Folder | Isi |
|---|---|
| `Image/image/*.json` | `["url", "url"]` |
| `Image/image/ppcp.json` | `[{"cowo":"url","cewe":"url"}]` |
| `Games/*.json` | `[{"soal":"","jawaban":""}]` |
| `Games/tebakgambar, tebaklogo, tebakmakanan` | `[{"img":"","jawaban":"","deskripsi":""}]` |
| `Games/tebakanime.json` | `[{"image":"","jawaban":""}]` |
| `Games/tebaklagu.json` | `[{"soal":"link mp3","artis":"","jawaban":""}]` |
| `Games/family100.json` | `[{"soal":"","jawaban":["",""]}]` |
| `Quotes/quotes-source/quotesanime.json` | `[{"quotes","char_name","anime","episode","date"}]` |
| `Quotes/quotes-source/quotes.json` | `[{"quotes","author"}]` |
| sisanya di `quotes-source` | `["teks", "teks"]` |

## Pakai di bot

Base URL:

```
https://raw.githubusercontent.com/NimzzAI/Lyneva-Assets/main/
```

Ganti base URL di `lyneva.js` dan `x-system/telegram/lyneva.js` ke link di atas.

Branch harus `main`.

## Tambah data

Edit atau tambah file `.json` sesuai format di atas, lalu pull request.

## Thanks To

- [Fandyyy](https://github.com/NzrlAfndi)
- [Erlan](https://github.com/ERLANRAHMAT)
- [Eabdalmufid](https://github.com/eabdalmufid)
- [Rominaru](https://github.com/leuthra)