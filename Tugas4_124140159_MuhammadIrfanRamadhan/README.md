# Tugas 4 PAM - State dan MVVM

**Nama:** Muhammad Irfan Ramadhan  
**NIM:** 124140159  
**Kelas PAM:** RA

## Isi Folder

- `HandsOn_P4_State` - Hands-on 1 (Counter), Hands-on 2 (Form State Hoisting), Hands-on 3 (Todo App ViewModel). Folder `latihan` berisi template, jawaban ada di folder `solusi`.

## Hands-on 1 - Counter dengan State

State `count` memakai `remember { mutableStateOf(0) }`. Tombol kurang memakai `enabled = count > 0`, jadi angka tidak bisa turun ke minus.

## Hands-on 2 - Form dengan State Hoisting

`LabeledTextField` tidak punya `remember` di dalamnya. State `name` dan `email` disimpan di layar form, lalu ditampilkan di teks "Hello, name! Email: email".

## Hands-on 3 - Todo App dengan ViewModel

`TodoViewModel` menyimpan `TodoUiState` di `MutableStateFlow` yang private dan membukanya sebagai `StateFlow`. Layar hanya membaca state dengan `collectAsState()` dan memanggil `onInputChange`, `addTodo`, dan `toggleTodo`. Mencentang todo memakai `map` dan `copy(done = !done)`.
