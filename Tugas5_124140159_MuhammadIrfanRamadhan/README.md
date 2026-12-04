# Tugas 5 PAM - Navigasi Antar Layar

**Nama:** Muhammad Irfan Ramadhan  
**NIM:** 124140159  
**Kelas PAM:** RA

## Isi Folder

- `HandsOn_P5_Navigasi` - Hands-on 1 (NavHost dasar), Hands-on 2 (Passing data), Hands-on 3 (Bottom navigation). TODO di folder `latihan` sudah saya lengkapi, folder `solusi` adalah kunci dari dosen.

## Hands-on 1 - NavHost dan NavController

`NavHost` punya dua rute, `home` dan `detail`. Tombol di Home memanggil `navController.navigate("detail")`, tombol di Detail memanggil `navController.popBackStack()` untuk kembali.

## Hands-on 2 - Passing Data

Rute `detail/{itemId}` memakai `navArgument("itemId") { type = NavType.IntType }`. Tombol item memanggil `navigate("detail/${item.id}")`, lalu Detail membaca id dengan `backStackEntry.arguments?.getInt("itemId")`.

## Hands-on 3 - Bottom Navigation dan Perbaikan Bug Back Stack

Bug: `navigate(tab.route)` tanpa opsi membuat back stack menumpuk setiap pindah tab, jadi tombol Back harus ditekan berkali-kali.

Perbaikan:

```kotlin
navController.navigate(tab.route) {
    popUpTo(navController.graph.findStartDestination().id) {
        saveState = true
    }
    launchSingleTop = true
    restoreState = true
}
```

`popUpTo` membuang layar di atas Home, `launchSingleTop` mencegah tab yang sama dibuka dua kali, dan `saveState` + `restoreState` menjaga isi tab saat dibuka lagi. Sekarang Back dari tab mana pun langsung kembali ke Home.

## Tantangan - Handson 2 dengan Rute Bertipe (toRoute)

Rute string `"detail/{itemId}"` diganti dengan rute bertipe:

```kotlin
@Serializable object RuteHome
@Serializable data class RuteDetailItem(val itemId: Int)

NavHost(navController = navController, startDestination = RuteHome) {
    composable<RuteHome> { HomeListScreen(navController) }
    composable<RuteDetailItem> { backStackEntry ->
        val itemId = backStackEntry.toRoute<RuteDetailItem>().itemId
        DetailItemScreen(navController, itemId)
    }
}

// pindah layar
navController.navigate(RuteDetailItem(item.id))
```

Untuk itu ditambahkan plugin `kotlin.plugin.serialization` dan pustaka `kotlinx-serialization-core`. `navArgument` dan `getInt` tidak dipakai lagi. Id langsung dibaca sebagai `Int` lewat `toRoute`, dan salah tipe ketahuan saat compile, tidak lagi crash saat aplikasi jalan.

Item Laptop dibuka, id 2 terkirim dengan benar:

![Handson 2 toRoute](SS_Handson2_toRoute.png)
