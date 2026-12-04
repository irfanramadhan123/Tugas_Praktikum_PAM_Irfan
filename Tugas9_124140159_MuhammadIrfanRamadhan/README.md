# Tugas Praktikum 9 - Integrasi AI dengan Gemini

Muhammad Irfan Ramadhan (124140159)

Folder `HandsOn_P9_AI`: folder `latihan` berisi template asli, jawaban ada di folder `solusi`.

- Hands-on 1: `RealAiRepository.ask()` memanggil Gemini `generateContent` dengan `responseMimeType`. Kunci API dibaca dari `local.properties`, tidak ditulis di kode. Setiap error menjadi `Result.failure`.
- Hands-on 2: `buildPrompt()` menaruh instruksi sistem di depan dan pertanyaan pengguna di akhir.
- Hands-on 3: layar chat dengan `ChatViewModel` (StateFlow). Tombol Kirim nonaktif saat memuat, dan saat gagal muncul pesan singkat di daftar chat.
