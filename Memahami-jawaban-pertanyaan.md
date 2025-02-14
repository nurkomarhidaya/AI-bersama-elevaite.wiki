Kami terbiasa dapat berkomunikasi kapan saja, siang atau malam, di mana saja di dunia, menempatkan organisasi di bawah tekanan untuk bereaksi cukup cepat kepada pelanggan mereka. Kami menginginkan tanggapan pribadi atas pertanyaan kami, tanpa harus membaca dokumentasi mendalam untuk menemukan jawaban. Ini sering berarti bahwa staf pendukung kelebihan beban dengan permintaan bantuan melalui berbagai saluran, dan orang-orang dibiarkan menunggu tanggapan.

AI Percakapan menjelaskan solusi yang memungkinkan dialog antara agen AI dan manusia. Secara umum, agen AI percakapan dikenal sebagai bot. Orang-orang dapat terlibat dengan bot melalui saluran seperti antarmuka obrolan web, email, platform media sosial, dan banyak lagi.

Fitur menjawab pertanyaan Azure AI Language memberi Anda kemampuan untuk membuat solusi AI percakapan. Selanjutnya Anda akan belajar tentang menjawab pertanyaan.

---

Menjawab pertanyaan mendukung beban kerja AI bahasa alami yang memerlukan elemen percakapan otomatis. Biasanya, menjawab pertanyaan digunakan untuk membangun aplikasi bot yang menanggapi pertanyaan pelanggan. Kemampuan menjawab pertanyaan dapat segera merespons masalah, menjawab masalah secara akurat, dan berinteraksi dengan pengguna dengan cara multi-putaran yang alami. Bot dapat diimplementasikan di berbagai platform, seperti situs web atau platform media sosial.

Aplikasi menjawab pertanyaan memberikan cara yang ramah bagi orang untuk mendapatkan jawaban atas pertanyaan mereka dan memungkinkan orang untuk menangani pertanyaan pada waktu yang sesuai dengan mereka, bukan selama jam kantor.

Dalam contoh berikut, bot obrolan menggunakan bahasa alami dan memberikan opsi kepada pelanggan untuk menangani kueri mereka dengan sebaik-baiknya. Pengguna mendapatkan jawaban atas pertanyaan mereka dengan cepat, dan hanya diteruskan ke seseorang jika kueri mereka lebih rumit.

![image](https://github.com/user-attachments/assets/4ce863cf-8cb6-48c2-90fb-803d91a11e6f)

Selanjutnya, pelajari bagaimana layanan Azure AI dapat digunakan untuk membuat proyek menjawab pertanyaan.

# Mulai dengan menjawab pertanyaan kustom

Anda dapat dengan mudah membuat solusi menjawab pertanyaan di Microsoft Azure menggunakan layanan Azure AI Language. Azure AI Language menyertakan fitur jawaban pertanyaan kustom yang memungkinkan Anda membuat basis pengetahuan pasangan pertanyaan dan jawaban yang dapat dikueri menggunakan input bahasa alami.

##  Membuat basis pengetahuan jawaban pertanyaan kustom

Anda dapat menggunakan Azure AI Language Studio untuk membuat, melatih, menerbitkan, dan mengelola proyek menjawab pertanyaan.

Nota
Anda dapat menulis kode untuk membuat dan mengelola proyek menggunakan REST API atau SDK Azure AI Language. Namun, dalam sebagian besar skenario lebih mudah menggunakan Language Studio.

Untuk membuat proyek, Anda harus terlebih dahulu menyediakan sumber daya Bahasa di langganan Azure Anda.

### Tentukan pertanyaan dan jawaban

Setelah menyediakan sumber daya Bahasa, Anda dapat menggunakan fitur jawaban pertanyaan kustom Language Studio untuk membuat proyek yang terdiri dari pasangan tanya jawab. Pertanyaan dan jawaban ini dapat berupa:

* Dihasilkan dari dokumen FAQ atau halaman web yang ada.
* Dimasukkan dan diedit secara manual

Dalam banyak kasus, sebuah proyek dibuat menggunakan kombinasi dari semua teknik ini; dimulai dengan himpunan data dasar pertanyaan dan jawaban dari dokumen FAQ yang ada dan memperluas basis pengetahuan dengan entri manual tambahan.

Pertanyaan dalam proyek dapat diberi frasa alternatif untuk membantu mengkonsolidasikan pertanyaan dengan arti yang sama. Misalnya, Anda dapat menyertakan pertanyaan seperti:

> Di mana lokasi kantor pusat Anda?

Anda dapat mengantisipasi berbagai cara pertanyaan ini dapat diajukan dengan menambahkan frasa alternatif seperti:

> Di mana kantor pusat Anda berada?







