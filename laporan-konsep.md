# LATIHAN KONSEP P11–P12
## Card, Modal & Layout Dashboard

**1. Mengapa deretan card perlu h-100, dan apa fungsi mt-auto pada tombol card?**

Class `h-100` digunakan agar semua card memiliki tinggi yang sama dan terlihat rapi dalam satu baris. Sementara itu, `mt-auto` digunakan untuk mendorong tombol ke bagian bawah card sehingga posisi tombol sejajar.

**2. Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya.**

Empat cara menutup modal Bootstrap adalah:
1. Mengklik tombol Close (X).
2. Mengklik tombol yang memiliki atribut `data-bs-dismiss="modal"`.
3. Mengklik area backdrop atau bagian luar modal.
4. Menekan tombol Escape pada keyboard.

Dua cara terakhir dapat dicegah menggunakan:
- `data-bs-backdrop="static"` untuk mencegah modal tertutup saat backdrop diklik.
- `data-bs-keyboard="false"` untuk mencegah modal tertutup dengan tombol Escape.

**3. Jelaskan manfaat event.relatedTarget pada event show.bs.modal.**

`event.relatedTarget` digunakan untuk mendapatkan elemen atau tombol yang memicu modal. Dengan begitu, data dari atribut `data-*` pada tombol dapat diambil dan ditampilkan ke dalam modal secara dinamis. Satu modal dapat digunakan untuk menampilkan informasi dari banyak data mahasiswa.

**4. Apa perbedaan perilaku offcanvas dan offcanvas-lg di layar 375 px dan 1280 px?**

`offcanvas` membuat elemen tampil sebagai panel yang dapat dibuka dan ditutup, baik pada layar kecil maupun besar.

Sedangkan `offcanvas-lg` membuat elemen berperilaku sebagai panel offcanvas pada layar di bawah ukuran breakpoint large (992 px), seperti 375 px. Pada layar 1280 px, elemen ditampilkan sebagai bagian layout biasa yang selalu terlihat.

**5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?**

Sidebar sebaiknya hanya berisi navigasi agar pengguna mudah menemukan dan berpindah antarhalaman. Hal ini juga membuat tampilan dashboard lebih teratur dan tidak terlalu penuh.

**6. Apa perbedaan event input dan change pada kotak pencarian?**

Event `input` dijalankan setiap kali nilai input berubah, misalnya ketika pengguna mengetik atau menghapus karakter. Event `change` dijalankan ketika perubahan nilai dianggap selesai atau dikonfirmasi. Untuk pencarian real-time, event `input` lebih sesuai karena hasil dapat diperbarui setiap kali pengguna mengetik.

**7. Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing.**

- **Toast:** digunakan untuk memberikan pemberitahuan singkat yang muncul sementara. Contoh: pemberitahuan bahwa data mahasiswa berhasil ditambahkan.
- **Alert:** digunakan untuk menyampaikan informasi penting atau kesalahan yang perlu diperhatikan. Contoh: pemberitahuan bahwa NIM sudah terdaftar.
- **Modal:** digunakan untuk menampilkan informasi atau meminta tindakan pengguna. Contoh: menampilkan detail mahasiswa atau meminta konfirmasi sebelum menghapus data mahasiswa.