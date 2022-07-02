Instalasi Kompres PDF saat ini hanya bisa dilakukan secara manual karena belum tersedia software instalasi. Meskipun demikian, langkah-langkah instalasinya tidak terlalu sulit untuk pengguna awam.

Ada beberapa software yang perlu diinstall sebelum menginstall Kompres PDF, yaitu:

    • Python 3
    • PS2PDF (pustaka kompresi PDF)
    • Pustaka pendukung Python yang terdapat di file “requirements.txt”

Sebelum melakukan instalasi sesuai dengan sistem operasi, langkah pertama yang harus dilakukan adalah mengunduh kode sumber Kompres PDF di Github. Caranya sebagai berikut:

    1. Kunjungi atau klik tautan berikut ini: https://github.com/abdiansah/KompresPDF
    2. Cari dan tekan tombol [Code] warna hijau, pojok kanan
    3. Selanjutnya tekan tombol [Download ZIP]
    4. Arahkan ke folder yang diinginkan
    5. Setelah itu dekompres file ZIP sehingga menghasilkan folder yang bernama “KompresPDF-main”

Langkah selanjutnya adalah melalukan instalasi Python 3 sesuai dengan sistem operasi yang digunakan. Berikut informasi instalasinya:

    • Windows
      https://www.awonapa.com/2022/02/cara-install-python-3-di-windows-10.html
    • Linux
      https://www.linuxcapable.com/id/cara-menginstal-python-3-10-di-ubuntu-20-04/

Terakhir adalah menginstall pustaka PS2PDF. File binari PS2PDF hanya tersedia untuk Windows dan Linux. Untuk pengguna Mac bisa menguduh kode sumber dan melakukan kompilasi ulang. Berikut link untuk mengunduh PS2PDF:

https://ghostscript.com/releases/gsdnld.html

Setelah Python 3 dan pustaka PS2PDF telah terpasang, saatnya untuk melakukan instalasi kode sumber Kompres PDF.

Berikut langkah-langkah instalasi kode sumber Kompres PDF:

    1. Buka aplikasi konsole
    2. Buat virtual environment Python (Windows atau Linux)
       https://juragankoding.com/2021/10/berkenalan-dengan-python-pip-serta-virtualenv/
    3. Install pustaka-pustaka pendukung yang ada di file “requirements.txt”, file ini ada dalam folder “KompresPDF-main”
       https://www.codespeedy.com/how-to-install-python-packages-with-requirements-txt/
    4. Jalankan file main.py dengan cara: python3 main.py
    5. Aplikasi Kompres PDF siap digunakan

Jika ada kendala saat proses instasi, silakan buka issue di Github[1](https://github.com/abdiansah/KompresPDF/wiki/Instalasi-Kompres-PDF/_edit#sdfootnote1sym) supaya bisa dibantu oleh pembuat atau pengguna lain.