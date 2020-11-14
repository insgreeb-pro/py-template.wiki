
Untuk melakukan perubahan pada project perlu beberapa langkah berikut.


## Clone Repository ke Laptop

1. Kunjungi alamat repo, lalu click **⬇️ Code > HTTPS**
2. Masuk ke terminal dimana repo akan di _clone_ lalu jalankan perintah 
   ```shell
   git clone https://github.com/insgreeb-pro/py-template.git
   ```
3.  Yay... sekarang project akan ada pada directory `py-template`

## Update Repository

Adakalanya, code repository local laptop tertinggal dengan repository **Github**. Akibatnya perubahan pada github tidak ada di laptop kita. Agar code di repo local menjadi versi terbaru, maka dijalankan dengan perintah:
```shell
git pull origin main
```

## Membuat perubahan pada code

Setelah melakukan perubahan pada repository local, saatnya melakukan **commit** dengan perintah:
```shell
git add .
git commit -m "pesan perubahan"
```

## Upload Code ke Github

Setelah selesai melakukan satu atau beberapa commit, saatnya upload code ke **Github**, caranya dengan
```shell
git push origin main
```

> **Catatan**:\
> 1. kata `main` merupakan nama branch.
> Setelah oktober 2020, Github merubah default branch dari `master` menjadi `main`.
> 2. Selain clone, perintah dijalankan di directory `py-template` di terminal. 
