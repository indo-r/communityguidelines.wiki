Untuk pertanyaan-pertanyaan teknis pemrograman R, berikut merupakan saran-saran untuk anggota penanya dan penjawab agar sama-sama mudah mendapatkan solusi. Saran-saran ini tidak mengikat, namun akan sangat berguna jika diikuti.

**TL;DR**

- Jelaskan permasalahan (*issue*) dengan sejelas-jelasnya.
- Lengkapi dengan sampel data yang mudah disalin ke dalam program, bila diperlukan.
- Buat baris kode lebih mudah dibaca.
- Boleh gunakan tangkapan layar yang jelas.
- Don't ask to ask, just ask!
- Bagikan solusi jika sudah memecahkannya sendiri atau terjawab di luar forum agar bisa bermanfaat untuk anggota lain.
- Pertanyaan teoritis mungkin akan lebih lama terjawab.

**Komprehensif**

Mengadopsi beberapa poin dari wiki di forum [StackOverflow mengenai topik R](https://stackoverflow.com/tags/r/info) dengan menyesuaikan kebiasaan di grup ini (dan beberapa grup programming tetangga), maka ada beberapa hal yang perlu diperhatikan:

### 1. Konteks permasalahan

Pertanyaan yang sering membuat bingung: "ini kenapa ya?" + screenshot

Mohon jelaskan apa yang ingin dilakukan, hal apa yang justru terjadi, dan hasil yang diharapkan/ekspektasi. Jika sedang menggunakan package tertentu atau sedang menggunakan fungsi dari package tertentu, mohon untuk disebutkan pula. Anggota lain jangan kesal, tapi berhak untuk tidak menjawab kalau kebingungan tentang masalah sebenarnya.

### 2. Reproducibility data

Demi reproducibility dan agar memudahkan anggota lain untuk membantu permasalahan, bisa menggunakan `dput()` jika data kecil, agar data/sampel data bisa digunakan tanpa mengulang pembuatan data. Jadi, masalah bisa lebih cepat teratasi dan solusi bisa lebih cocok sesuai kasus.

**Contoh:** `dput(mydata)` lalu paste hasilnya di grup. Bisa juga menggunakan kombinasi, misal: `dput(head(mydata))` atau `dput(iris[1:4,])`.

Jika bertanya melalui aplikasi Telegram di ponsel, boleh menggunakan foto/gambar dengan catatan seperti nomor 4.

*Read more:* [*How to Make a Great Reproducible Example*](https://stackoverflow.com/questions/5963269/how-to-make-a-great-r-reproducible-example)

### 3. Penulisan kode dan fungsi

Bisa gunakan tanda backtick (`) untuk mengapit kode atau fungsi terutama jika teksnya banyak. Salah satu tujuannya agar mudah diidentifikasi dan terlihat perbedaannya. Tujuan lainnya supaya mudah di-copas. Tiga backtick (```) untuk kode yang lebih dari satu baris.

> **Hint:** karakter ada di dekat angka 1. Atau dengan blok teks, klik kanan, formatting, pilih `Monospace` (Ctrl+Shift+M), ponsel: tahan teks, pilih `Mono`.
> 
> Bisa juga menggunakan `reprex()` dari package reprex, posting skrip di [Gist Github](https://gist.github.com/), atau [Pastebin](https://pastebin.com/) dan sejenisnya, lalu bagikan tautannya, supaya bisa sama-sama telusuri. 

*Read more:* [*tidyverse/reprex*](https://github.com/tidyverse/reprex)

### 4. Tangkapan layar

Jika ingin menggunakan foto dari ponsel, mohon untuk membuatnya secara jelas dan bisa terbaca oleh anggota lain. Jika memungkinkan, hindari memotret layar monitor karena tidak jarang hasilnya membuat pusing bahkan sulit dibaca oleh anggota lain yang melihat. Apalagi sampai miring-miring diagonal, karena tidak semua anggota membaca/melihat lewat ponsel, meskipun Telegram memiliki fitur rotasi pada pratinjau gambar.

Tangkapan layar lewat PC/laptop akan lebih disenangi.

> **Hint:** tombol PrintScreen atau Snipping tool

### 5. Don't ask to ask, just ask 

Pernah dengar pertanyaan "apakah saya boleh bertanya?" atau "ada yang pernah mengalami/melakukan bla-bla-bla?"

Barangkali akan lebih efisien kalau kita **langsung jelaskan** saja apa yang ingin diketahui atau ingin diselesaikan, ketimbang harus cek ombak dulu. Pengalaman masing-masing anggota bisa jadi berbeda-beda, tapi solusinya mungkin saja mirip.

*Read more:* [*dontasktoask.com*](https://dontasktoask.com/)

### 6. [Solved]

Akan lebih bernilai manfaat jika bisa membagikan/menjelaskan solusi atas permasalahan atau pertanyaan yang belum sempat terjawab di grup, namun sudah memiliki solusi tentang bagaimana cara mengatasinya. Ini akan berguna sebagai dokumentasi untuk anggota lain yang memiliki masalah serupa di kemudian hari. Tinggal cari di history chat.

### 7. Pertanyaan teoritis

Untuk pertanyaan non-teknikal seperti teori statistika, sains data, metode analisis yang spesifik, dll. bisa jadi akan lebih lama direspon (syukur kalau justru lebih cepat dan menghasilkan diskusi) karena tidak semua anggota grup bergelut di bidang yang sama atau menguasai hal yang sama. Mohon bersabar dan tanyakan ulang di lain kesempatan kalau perlu. Siapa tahu tidak terjawab gara-gara ketimbun (terlewat).

Terima kasih.