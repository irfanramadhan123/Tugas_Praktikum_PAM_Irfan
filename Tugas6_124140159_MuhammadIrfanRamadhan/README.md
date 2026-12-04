# Tugas 6 PAM - Networking REST API dengan Ktor

**Nama:** Muhammad Irfan Ramadhan  
**NIM:** 124140159  
**Kelas PAM:** RA

## Isi Folder

- `HandsOn_P6_Networking` - Hands-on 1 (Ktor client), Hands-on 2 (Repository dan UiState), Hands-on 3 (Loading, daftar, Coba Lagi). TODO di folder `latihan` sudah saya lengkapi, folder `solusi` adalah kunci dari dosen.

## Hands-on 1 - Ktor Client

`HttpClient` dipasang `ContentNegotiation` dengan `ignoreUnknownKeys = true`, karena API mengirim banyak kunci yang tidak ada di `RemoteUser`. `fetchUsers()` memanggil `GET https://jsonplaceholder.typicode.com/users` lalu `body()` menjadi `List<RemoteUser>`.

## Hands-on 2 - Repository dan UiState

`load()` selalu mulai dari `Loading`, lalu berakhir di `Success` atau `Error`. `CancellationException` dilempar ulang supaya pembatalan coroutine tidak dianggap error.

## Hands-on 3 - Loading, Daftar, dan Coba Lagi

Satu `when` dengan tiga cabang: `CircularProgressIndicator` saat Loading, `LazyColumn` nama dan email saat Success, serta pesan error dan tombol Coba Lagi saat Error. `load()` dipanggil sekali lewat `LaunchedEffect(Unit)`.

## Uji Mode Pesawat

Saat mode pesawat menyala, layar menampilkan keadaan Error dengan tombol Coba Lagi. Setelah mode pesawat dimatikan dan Coba Lagi ditekan, daftar user tampil kembali.
