![](https://github.com/n0tavaliduser/Images/blob/main/python1.png)

###**Apa itu bahasa pemrograman Python?**

Bahasa pemrograman Python adalah bahasa yang dikembangkan oleh Guido Van Rossum pada tahun 1985 dan berbasis bahasa C, biasanya bahasa ini digunakan untuk membuat program GUI, program Mobile, Web Framework, IoT dan Program Hacking

**Kenapa harus python?**

Bahasa pemrograman Python sangat mudah dipahami bahkan bagi pemula yang belum pernah ngoding, bahasa ini juga sangat sederhana dibandingkan bahasa pemrograman lainnya seperti C++ dan Java, sehingga membuat programmer bisa membuat sebuah program lebih cepat dan efektif

Python juga sudah digunakan oleh banyak perusahaan besar, contohnya:
1. Instagram 
2. Youtube
3. Spotify 
4. Mozilla Firefox

**Sifat bahasa Python**

Bahasa python mempunyai sifat case sensitive dimana huruf kecil dan besar akan berbeda fungsinya, contohnya adalah disaat melakukan cetak output maka harus benar persis menggunakan "print" _ex: print("cetak")_, tidak akan bisa jika menjadi "Print" atau yang lainnya.

Untuk penulisan Python merupakan bahasa interpreted dimana bahasa pemrograman dieksekusi baris perbaris berdasarkan logika pemrogramannya, tidak seperti C, C#, C++ yang merupakan bahasa compiler.

**Cara instalasi Python**

**_Linux:_**

Pada linux biasanya hampir setiap distro menyediakan python2 dan python3, sebelum menginstall sebaiknya diperiksa dahulu apakah python sudah terinstall atau belum dengan membuka terminal dan ketikan:

python2 --version

python3 --version

Jika belum terinstall maka anda bisa menginstall _development packages_ python pada linux lalu mengunjungi website resmi python [disini](https://www.python.org/) dan download file tar.gz, setelah file tersebut di download extract filenya dan masuk ke terminal:

Arahkan terminal ke directory python yang baru saja di extract lalu:

./configure

Tunggu sampai proses installasi selesai dan kembali cek apakah python sudah benar-benar terinstall atau belum dengan

python3 --version atau python --version atau python2 --version

**_Windows:_**

Pada windows bisa menginstall Python dari Microsoft Store dan setelah mendownload Python tersebut eksekusi file dan lakukan instalasi dengan ketentuan rekomendasi **Pengguna (For All Users)** setelah itu **Add Python 3.7 to PATH** agar syntax python dapat dikenali oleh Windows lalu klik Install Now

Setelah python terinstall pada windows pastikan dengan mencobanya di terminal CMD ataupun Shell dengan menggunakan "python" (tanpa tanda petik) dan mencoba menggunakan perintah print("python itu mudah")

**_MacOS:_**

Anda bisa mendownload python [disini](https://www.python.org/) dan pilih versi terbaru python yang tersedia untuk MacOS, setelah terdownload klik kanan lalu open file installer pilih saja continue samapai installer meminta untuk memasukan password laptop dan installasi akan dilakukan sampai ada tulisan _Instalasi telah berhasil_

**Cara instalasi Visual Studio Code**

**_Windows:_**

Pertama masuk ke situs resmi Visual Studio Code (VS Code) [disini](https://code.visualstudio.com/Download) sesuaikan installer sesuai system pada komputer, setelah file tersebut terdownload klik kanan > Run As Administrator > Pilih directory penginstalan > Install dan tunggu sampai selesai

**_Linux:_**

Langsung saja buka terminal dan eksekusi code dibawah:

_Penginstallan dengan official repository APT_

* sudo apt update

* sudo apt install curl gpg software-properties-common apt-transport-https

_Import GPG key Microsoft ke Linux:_

* curl -sSL https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -

_Tambahkan APT repository VS Code ke linux_

* echo "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main" | sudo tee /etc/apt/sources.list.d/vscode.list

_setelah semua selesai tinggal instal vscode ke linux:_

* sudo apt update

* sudo apt install code