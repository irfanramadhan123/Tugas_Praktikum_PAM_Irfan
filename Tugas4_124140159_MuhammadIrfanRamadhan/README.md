# Tugas 4 PAM - State dan MVVM

**Nama:** Muhammad Irfan Ramadhan  
**NIM:** 124140159  
**Kelas PAM:** RA

## Isi Folder

- `HandsOn_P4_State` - Hands-on 1 (Counter), Hands-on 2 (Form State Hoisting), Hands-on 3 (Todo App ViewModel). Folder `latihan` berisi template, jawaban ada di folder `solusi`.
- `ProfileAppMVVM` - Tugas praktikum Profile App dengan MVVM, edit profil, dan dark mode

## Hands-on 1 - Counter dengan State

State `count` memakai `remember { mutableStateOf(0) }`. Tombol kurang memakai `enabled = count > 0`, jadi angka tidak bisa turun ke minus.

## Hands-on 2 - Form dengan State Hoisting

`LabeledTextField` tidak punya `remember` di dalamnya. State `name` dan `email` disimpan di layar form, lalu ditampilkan di teks "Hello, name! Email: email".

## Hands-on 3 - Todo App dengan ViewModel

`TodoViewModel` menyimpan `TodoUiState` di `MutableStateFlow` yang private dan membukanya sebagai `StateFlow`. Layar hanya membaca state dengan `collectAsState()` dan memanggil `onInputChange`, `addTodo`, dan `toggleTodo`. Mencentang todo memakai `map` dan `copy(done = !done)`.

## Tugas Praktikum - Profile App dengan MVVM

1. `ProfileViewModel` menyimpan `ProfileUiState` di StateFlow.
2. Edit profil: TextField nama dan bio hanya meneruskan ketikan ke ViewModel (state hoisting), tombol Save menyimpan perubahan.
3. Dark mode: Switch mengubah `isDarkMode` yang disimpan di ViewModel.

Light mode:

![Light Mode](SS_ProfileApp_light.png)

Dark mode:

![Dark Mode](SS_ProfileApp_dark.png)

Edit profil:

![Edit Profile](SS_ProfileApp_edit.png)
