# Google Gemini NotebookLM Quiz

[English](README.en.md) | **Bahasa Indonesia**

[![Lisensi: CC BY-NC 4.0](https://img.shields.io/badge/Lisensi-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

Skill untuk membuat **kuis pilihan ganda interaktif bergaya NotebookLM** dari materi yang kamu lampirkan atau tempel. Cukup berikan materinya, jawab beberapa pertanyaan singkat, lalu kuis siap dikerjakan lengkap dengan skor dan pembahasan.

**Dokumentasi dan penjelasan lengkap (ada demonya juga):** https://mqsth.github.io/google_gemini_notebook-llm_quiz/

## Fitur

- **Berbagai format materi:** teks yang ditempel, `.md`, `.txt` (plaintext), dan `.json`.
- **5 pilihan per soal**, tepat satu jawaban benar, dengan posisi jawaban benar diacak.
- **Penjelasan di setiap pilihan:** kenapa pilihan itu benar atau salah.
- **Bisa diatur:** nama mata kuliah, jumlah soal (sesuai materi, 5, 10, 15, atau angka lain), dan panjang pembahasan (singkat, sedang, lengkap).
- **Hanya dari materimu:** semua fakta berasal dari lampiran, tidak ada tambahan dari luar.
- **JSON berisi soal:** kalau file JSON sudah memuat soal dan kunci, dipakai apa adanya. Kalau kuncinya tampak salah, kamu diberi tahu, bukan diubah diam-diam.
- **Tampil langsung atau jadi file:** kuis bisa tampil di chat, atau disimpan sebagai file `.html` mandiri.

## Cara pakai

1. Pasang skill ini di Claude (unggah folder `google_gemini_notebook-llm_quiz/` sebagai skill lewat pengaturan Skills).
2. Lampirkan atau tempel materi, lalu minta kuis, latihan soal, atau tes. Menyebut `google_gemini_notebook-llm_quiz` juga akan memicu skill ini.
3. Jawab pertanyaan singkat: nama mata kuliah, jumlah soal, dan panjang pembahasan. Boleh dilewati, nanti dipakai nilai bawaan.
4. Kerjakan kuisnya.

## Isi repo

| Path | Fungsi |
| --- | --- |
| `google_gemini_notebook-llm_quiz/SKILL.md` | Instruksi skill |
| `google_gemini_notebook-llm_quiz/assets/template.html` | Template tampilan kuis |
| `docs/` | Halaman landing ([GitHub Pages](https://mqsth.github.io/google_gemini_notebook-llm_quiz/)) |
| `CONTRIBUTING.md` | Panduan kontribusi |
| `NOTICE.md` | Atribusi dan catatan pihak ketiga |
| `LICENCE.md` | Teks lisensi |

## Lisensi

Dilisensikan di bawah [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Boleh dibagikan dan diadaptasi untuk tujuan **nonkomersial** dengan mencantumkan atribusi. Detail lengkap ada di [LICENCE.md](LICENCE.md) dan [NOTICE.md](NOTICE.md).

© 2026 Muhammad Rayyis Muqsith ([@muqsith.ai](https://instagram.com/muqsith.ai))

## Catatan

Kuis dibuat oleh AI dari materi yang kamu berikan, jadi bisa saja mengandung kekeliruan. Periksa kembali dengan sumber aslimu. Proyek ini tidak berafiliasi dengan Google, NotebookLM, maupun Anthropic.
