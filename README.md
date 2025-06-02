[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/r4ivnUYF)
# **Live Code 1**
---
## **Instruction**

1. Live Code ini dikerjakan dalam format ***.sql*** isi *notebook* harus mengikuti *format berikut* di bawah ini:
  ```sql
  /*
  P0LC1
  Nama: Fahmi
  Batch: RMT-001
  */

  --Nomor 1
  SELECT * from TBL;

  --Nomor 2
  SELECT DISTINCT(row) from TBL as t;
  ```
  * Perkenalan\
    Siswa harus menuliskan nama dan batch pada awal line dengan format di atas
  * Jawaban\
    Jawaban ditulis secara berurutan berdasarkan nomor. Setiap menjawab soal dengan query, akhiri dengan karakter `;` untuk mengakhiri suatu query lengkap dan tambahkan keterangan nomor soal sebelum jawaban dengan comment.

2. Pada graded challenge ini, data diakses dari BigQuery dengan ketentuan:

  - **Database**: `bigquery-public-data.thelook_ecommerce`, bisa langsung akses link [ini](https://console.cloud.google.com/bigquery?p=bigquery-public-data&d=thelook_ecommerce).
  - **Tabel**     : **HANYA** menggunakan tabel `orders`, ,`order_items`,`products`, dan `users`.
      - `orders` berisikan data transaksi.
      - `order_items` berisikan data item dalam satu transaksi (penghubung ke `products`). 
      - `products` berisikan data detail produk yang dibeli dalam transaksi.
      - `users` berisikan data detail demografi user.

3. Running query boleh dilakukan di SQL query IDE di Google Bigquery lalu memindahkannya ke file .sql.

4. Jika dalam durasi 20 menit kalian kesulitan dalam mengakses data, silahkan hubungi pengawas LC.

---
## **Assignment Submission**

- Simpan assignment pada sesi ini dengan nama `coda_P0LC1_<nama-student>.ipynb`, misal `coda_P0LC1_raka_ardhi.ipynb`.
- Push Assigment yang telah kalian buat ke repository Github Classroom masing-masing student.
---
## **Assignment Objectives**

*Live Code 1* ini dibuat guna mengevaluasi DQL SQL sebagai berikut:

- Mampu melakukan pengambilan data dari SQL.
- Mampu menerapkan query dasar SQL
- Mampu menerapkan GROUP BY dan ORDER BY
- Mampu menerapkan WHERE
- Mampu menerapkan JOIN
---

## **Assignment Instructions and Cases**

>Kamu adalah seorang Data Analyst di sebuah perusahaan e-commerce "The Look". Kamu diminta untuk mengambil data dari database Google BigQuery.


Jawab masing-masing pertanyaan ini dengan tabel yang dihasilkan oleh query:

1. Berikan tabel jumlah transaksi tiap harinya (date berdasarkan `created_at`) selama the Look beroperasi (urutkan dari tanggal terkecil).
2. Urutkan status pengiriman dari yang paling sering terjadi hingga jarang terjadi selama the Look beroperasi selama tahun 2023.
3. Dari negara mana saja kah pembeli di platform The Look selama semester pertama 2024?
4. Brand apa yang paling banyak dibeli oleh wanita? (berikan Top 1 nya saja) selama bulan Desember 2023?
5. Pada bulan apa terjadi peak season selama tahun 2021-2023? (Hint: berdasarkan rata-rata jumlah transaksi dalam satu bulan)
6. Siapa customer yang paling loyal di Q2 2024? (customer loyal dihitung dari jumlah transaksi paling banyak dan Q2 terhitung dari bulan April-Juni)
7. Berapa rata-rata durasi merchant handle barang (selisih hari dari `created_at` hingga `shipped_at`)  dan pengiriman barang (selisih hari dari `shipped_at` ke `delivered_at`)? **Periode waktu di semester pertama 2024**.
8. Berapa total komisi yang diperoleh the Look Commerce selama Q1 2024?
   > komisi merupakan 10% dari profit merchant setiap transaksinya (profit yang didapatkan merchant dihitung dari selisih `retail_price` dengan `cost` dari transaksi berstatus "Complete")

**INFO**: Jika dalam soal tidak diketahui acuan date berdasarkan kolom apa, maka gunakan acuan kolom `created_at`.


---
## **Assignment Rubrics**

---


|Rubric|Description|Score|
|---|---|---|
|Ketepatan Queries|Penulisan query yang tepat dan menghasilkan output yang sesuai dengan pertanyaan yang diberikan|24 pts (3 each)|
|Runs Perfectly|Tidak ada error dalam running file .sql|5 pts|
|Readability|Penulisan query dalam file .sql sesuai dengan ketentuan|5 pts|

Total Points : 34
