# Google Gemini NotebookLM Quiz

[English](README.en.md) | **Bahasa Indonesia**

[![Lisensi: CC BY-NC 4.0](https://img.shields.io/badge/Lisensi-CC%20BY--NC%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc/4.0/)

**Ubah catatanmu jadi kuis yang langsung bisa dikerjakan.**

Membaca ulang catatan terasa produktif, tetapi baru menguji diri yang menunjukkan bagian mana yang belum kamu pahami. Tempel atau lampirkan materimu, dan skill ini menyusun kuis pilihan ganda interaktif bergaya NotebookLM: ada skor, dan setiap pilihan dijelaskan kenapa benar atau salah.

**[Baca dokumentasi lengkap dan coba demonya →](https://mqsth.github.io/google_gemini_notebook-llm_quiz/)**

## Yang kamu dapat

- **Soal hanya dari materimu.** Semua fakta berasal dari lampiran, tanpa tambahan dari luar, jadi yang diuji memang yang kamu pelajari.
- **Salah pun tetap belajar.** Tiap soal punya 5 pilihan dengan satu jawaban benar, dan setiap pilihan disertai penjelasan. Posisi jawaban benar diacak.
- **Sesuai kebutuhanmu.** Atur nama mata kuliah, jumlah soal (sesuai materi, 5, 10, 15, atau angka lain), dan panjang pembahasan (singkat, sedang, atau lengkap).
- **Banyak format materi.** Teks yang ditempel, `.md`, `.txt`, dan `.json`. Kalau JSON-mu sudah berisi soal dan kunci, soal itu dipakai apa adanya. Kalau kuncinya tampak salah, kamu diberi tahu, bukan diubah diam-diam.
- **Tampil di chat atau jadi file.** Kuis bisa langsung dikerjakan di chat, atau disimpan sebagai file `.html` mandiri.

## Cara pakai

1. Pasang skill ini di Claude: unggah folder `google_gemini_notebook-llm_quiz/` sebagai skill lewat pengaturan Skills.
2. Lampirkan atau tempel materimu, lalu minta kuis, latihan soal, atau tes. Menyebut `google_gemini_notebook-llm_quiz` juga memicu skill ini.
3. Jawab tiga pertanyaan singkat: nama mata kuliah, jumlah soal, dan panjang pembahasan. Boleh dilewati, nanti dipakai nilai bawaan.
4. Kerjakan kuisnya.

## Pertanyaan yang sering muncul

**Apakah kuisnya pasti benar?**
Tidak. Kuis dibuat oleh AI dari materimu, jadi bisa saja ada kekeliruan. Cocokkan dengan sumber aslimu.

**Materi apa yang bisa dipakai?**
Materi berupa teks: teks tempel, `.md`, `.txt`, atau `.json`. Format lain, misalnya gambar, belum termasuk yang didukung.

**Ini produk Google?**
Bukan. Skill ini dibuat untuk Claude dan hanya meniru gaya kuis NotebookLM. Proyek ini tidak berafiliasi dengan Google, NotebookLM, maupun Anthropic.

**Boleh dipakai untuk jualan?**
Tidak. Lisensinya nonkomersial. Untuk belajar, mengajar, dan dibagikan ulang dengan atribusi, silakan.

## Isi repo

| Path | Fungsi |
| --- | --- |
| `google_gemini_notebook-llm_quiz/SKILL.md` | Instruksi skill |
| `google_gemini_notebook-llm_quiz/assets/template.html` | Template tampilan kuis |
| `docs/` | Dokumentasi dan demo ([GitHub Pages](https://mqsth.github.io/google_gemini_notebook-llm_quiz/)) |
| `CONTRIBUTING.md` | Panduan kontribusi |
| `NOTICE.md` | Atribusi dan catatan pihak ketiga |
| `LICENCE.md` | Teks lisensi |

## Lisensi

Dilisensikan di bawah [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): boleh dibagikan dan diadaptasi untuk tujuan nonkomersial dengan mencantumkan atribusi. Detailnya ada di [LICENCE.md](LICENCE.md) dan [NOTICE.md](NOTICE.md).

© 2026 Muhammad Rayyis Muqsith ([@muqsith.ai](https://instagram.com/muqsith.ai))
