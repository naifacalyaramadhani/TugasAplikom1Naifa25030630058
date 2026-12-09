* PENGENALAN SOFTWARE MATEMATIKA
** Nama  : Naifa Calya Ramadhani
** NIM   : 25030630058
** Kelas : Matematika E

* 1. GeoGebra
** Nama Pembuat   : Markus Hohenwarter (bersama tim internasional & GeoGebra GmbH)
** Alamat Software: geogebra.org
** Kegunaan Utama  : Pendidikan/Pembelajaran Matematika Geometri Interaktif, Kalkulus, dan Statistika Dasar

** Deskripsi & Penjelasan:
// GeoGebra menghubungkan aljabar, geometri, lembar kerja (spreadsheet), dan grafik secara dinamis.
// Perubahan pada persamaan aljabar langsung memperbarui tampilan geometrisnya secara real-time.

** Sejarah Singkat:
// Dikembangkan pertama kali oleh Markus Hohenwarter pada tahun 2001 sebagai proyek tesis magister
// di University of Salzburg, Austria, untuk membantu proses belajar-mengajar matematika.

** Analisis 5W1H & Catatan Komentar:
// - What : Software matematika interaktif untuk semua jenjang pendidikan.
// - Who  : Markus Hohenwarter (pencipta awal) dan didukung oleh komunitas pendidik global.
// - When : Mulai dikembangkan tahun 2001.
// - Where: Berawal dari Austria, kini digunakan secara global.
// - Why  : Diciptakan karena keterbatasan media visual dinamis yang memadukan aljabar dan geometri secara instan untuk pembelajaran di kelas.
// - How  : Pengguna menginput persamaan atau menggeser titik geometri pada kanvas visual untuk melihat perubahan variabelnya secara langsung.
// - Komentar: GeoGebra merupakan pilihan terbaik bagi guru dan siswa karena antarmukanya intuitif, gratis, serta didukung oleh jutaan lembar kerja interaktif yang dibagikan oleh komunitas pengajar di seluruh dunia.

** Contoh Komputasi Serupa di EMT (Visualisasi Grafik Fungsi):
>plot2d("x^2 - 4", -3, 3);

* 2. MATLAB
** Nama Pembuat   : Cleve Moler (pendiri MathWorks)
** Alamat Software: mathworks.com
** Kegunaan Utama  : Analisis Numerik, Pemrosesan Sinyal, dan Komputasi Teknik

** Deskripsi & Penjelasan:
// Perangkat lunak berbasis matriks yang digunakan untuk kalkulasi numerik, visualisasi data,
// manipulasi matriks, dan pemodelan sistem matematika atau teknik.

** Sejarah Singkat:
// Diciptakan akhir 1970-an oleh Cleve Moler di University of New Mexico untuk memudahkan mahasiswanya
// mengakses perpustakaan LINPACK dan EISPACK tanpa harus menggunakan Fortran.
// Pada tahun 1984, MathWorks resmi didirikan untuk mengkomersialkannya.

** Analisis 5W1H & Catatan Komentar:
// - What : Platform komputasi numerik dan bahasa pemrograman berorientasi matriks.
// - Who  : Cleve Moler bersama Jack Little dan Steve Bangert (MathWorks).
// - When : Versi awal rilis akhir 1970-an; MathWorks berdiri 1984.
// - Where: University of New Mexico (awal) dan Massachusetts, AS (MathWorks).
// - Why  : Mempermudah perhitungan aljabar linier numerik tanpa penulisan kode tingkat rendah yang rumit.
// - How  : Menggunakan bahasa matriks MATLAB untuk menyelesaikan pemodelan matematika, simulasi, dan analisis data skala besar.
// - Komentar: Merupakan standar industri dan riset sains/teknik. Meskipun berlisensi komersial dan cukup mahal, keandalan performanya untuk komputasi numerik belum tertandingi.

** Contoh Komputasi Serupa di EMT (Operasi Matriks Numerik):
>A = [1, 2; 3, 4]; B = [5, 6; 7, 8];
>A . B // Perkalian matriks di EMT menggunakan tanda titik (.)

* 3. Wolfram Mathematica
** Nama Pembuat   : Stephen Wolfram (Wolfram Research)
** Alamat Software: wolfram.com/mathematica
** Kegunaan Utama  : Computer Algebra System (CAS) / Matematika Simbolik

** Deskripsi & Penjelasan:
// Perangkat lunak komputasi simbolik komprehensif untuk kalkulus simbolik, aljabar,
// manipulasi rumus, manipulasi ekspresi analitis, serta visualisasi 2D/3D.

** Sejarah Singkat:
// Diluncurkan pertama kali pada 23 Juni 1988 oleh Stephen Wolfram. Sistem ini membangun fondasi
// pemrograman berbasis simbol yang menjadi cikal bakal mesin pencari pengetahuan Wolfram|Alpha.

** Analisis 5W1H & Catatan Komentar:
// - What : Software CAS tingkat lanjut untuk komputasi simbolik dan analitis.
// - Who  : Stephen Wolfram bersama tim Wolfram Research.
// - When : Rilis pertama tahun 1988.
// - Where: Illinois, Amerika Serikat.
// - Why  : Menyediakan alur kerja komputasi yang seragam dari manipulasi rumus murni hingga kalkulasi numerik dan grafik kompleks.
// - How  : Menggunakan Wolfram Language yang mampu memproses manipulasi simbolik (seperti integrasi, diferensiasi, dan ekspansi aljabar) secara presisi.
// - Komentar: Mathematica sangat ampuh untuk membuktikan rumus atau menyelesaikan masalah kalkulus rumit secara eksak (tanpa pembulatan numerik). Sangat ideal untuk riset akademik tingkat lanjut.

** Contoh Komputasi Serupa di EMT (Integrasi Simbolik dengan Maxima terintegrasi):
>&integrate(x^2 + 2*x, x)

* 4. SageMath
** Nama Pembuat   : William Stein (dan komunitas open-source)
** Alamat Software: sagemath.org
** Kegunaan Utama  : Computer Algebra System (CAS), Aljabar, Kombinatorika, dan Analisis Numerik

** Deskripsi & Penjelasan:
// Perangkat lunak open-source yang menggabungkan kekuatan puluhan pustaka matematika terbuka
// (seperti NumPy, SciPy, Maxima, PARI/GP) ke dalam satu antarmuka berbasis bahasa Python.

** Sejarah Singkat:
// Diciptakan oleh William Stein pada tahun 2005 di University of Washington dengan tujuan menyediakan
// alternatif open source berkinerja tinggi untuk Magma, Maple, Mathematica, dan MATLAB.

** Analisis 5W1H & Catatan Komentar:
// - What : Perangkat lunak CAS berbasis Python untuk komputasi matematika murni dan terapan.
// - Who  : William Stein bersama ribuan kontributor open-source dunia.
// - When : Rilis pertama 24 Februari 2005.
// - Where: University of Washington, AS.
// - Why  : Diciptakan sebagai solusi bebas biaya untuk riset matematika agar universitas dan peneliti tidak bergantung pada perangkat lunak komersial mahal.
// - How  : Memanfaatkan bahasa Python sebagai bahasa skrip utama untuk menghubungkan berbagai modul komputasi matematika mendasar.
// - Komentar: SageMath adalah pilihan tepat bagi mahasiswa atau peneliti yang menyukai pemrograman Python dan membutuhkan alternatif CAS yang tangguh serta tidak terbatas oleh lisensi berbayar.

** Contoh Komputasi Serupa di EMT (Faktorisasi Aljabar Simbolik):
>&factor(x^3 - 1)

* DAFTAR PUSTAKA
// - Hohenwarter, M., & Preiner, J. (2007). Dynamic mathematics with GeoGebra. Journal of Online Mathematics and its Applications, 7(1), 1-14.
// - Moler, C. (2004). Numerical computing with MATLAB. Society for Industrial and Applied Mathematics (SIAM).
// - Stein, W. A., et al. (2024). SageMath Development Team: Sage Mathematics Software (Version 10.3). The Sage Development Team. https://www.sagemath.org
// - Wolfram, S. (2003). The Mathematica book (5th ed.). Wolfram Media.
// - Wikipedia contributors. (2025). GeoGebra. Wikipedia, The Free Encyclopedia. https://en.wikipedia.org/wiki/GeoGebra
// - Wikipedia contributors. (2025). MATLAB. Wikipedia, The Free Encyclopedia. https://en.wikipedia.org/wiki/MATLAB
// - Wikipedia contributors. (2025). Wolfram Mathematica. Wikipedia, The Free Encyclopedia. https://en.wikipedia.org/wiki/Wolfram_Mathematica
// - Wikipedia contributors. (2025). SageMath. Wikipedia, The Free Encyclopedia. https://en.wikipedia.org/wiki/SageMath