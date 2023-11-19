# UNION and SUBQUERY
## SOAL UNION
1. Lakukan perintah Insert seperti yang ada pada Perintah 6.7 untuk menambahkan data pada table Mahasiswa
```
INSERT INTO AKADEMIK.MAHASISWA
VALUES('155150404', 1,212,'JESSY',2016,'1999-2-10','BANDUNG','F'),
('155150405', 2 ,219,'BAMBANG',2014,'1996-9-27','MAKASSAR','M');
```
2. Lakukan perintah DDL seperti yang ada pada Perintah 6.8 untuk membuat sebuah table baru Mahasiswa_Pindahan
```
CREATE TABLE AKADEMIK.MAHASISWA_PINDAHAN(
NIM VARCHAR(15) NOT NULL PRIMARY KEY,
ID_SELEKSI_MASUK SMALLINT,
FOREIGN KEY (ID_SELEKSI_MASUK) REFERENCES
AKADEMIK.SELEKSI_MASUK(ID_SELEKSI_MASUK),
ID_PROGRAM_STUDI SMALLINT,
FOREIGN KEY (ID_PROGRAM_STUDI) REFERENCES
AKADEMIK.PROGRAM_STUDI(ID_PROGRAM_STUDI),
NAMA VARCHAR(45),
ANGKATAN SMALLINT,
TGL_LAHIR DATE,
KOTA_LAHIR VARCHAR(60),
JENIS_KELAMIN CHAR(1) CHECK (JENIS_KELAMIN IN ('M','F'))
);

```
3. Lakukan perintah Insert seperti yang ada pada Perintah 6.9 untuk menambahkan data pada table Mahasiswa_Pindahan
```
INSERT INTO AKADEMIK.MAHASISWA_PINDAHAN
VALUES ('155150500', 1 ,211,'BUDI', 2015,'1997-3-3','BANYUWANGI','M'),
('155150501', 2,212,'ANDI',2015,'1997-2-21','JAKARTA','M'),
('155150502', 2 ,211,'DIMAS', 2015,'1998-4-11','SURABAYA','M'),
('155150503', 2 ,211,'DIDIN',2015,'1997-2-26','BANDUNG','M');
```
4. Tampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa yang memiliki Kota Lahir dengan inisial B dan dari Mahasiswa_Pindahan yang memiliki Nama dengan inisial D. Urutkan berdasarkan NIM.

5. Tampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa Angkatan 2015 dan dari Mahasiswa_Pindahan tetapi kecuali Mahasiswa_Pindahan yang memiliki Kota Lahir dengan inisial M urutkan berdasarkan NIM.

## JAWABAN
1. Insert seperti yang ada pada Perintah 6.7 untuk menambahkan data pada table Mahasiswa
```
insert into Modul7.MAHASISWA
VALUES('155150404', 1,212,'JESSY',2016,'1999-2-10','BANDUNG','W'),
('155150405', 2 ,219,'BAMBANG',2014,'1996-9-27','MAKASSAR','P');
```
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/e253de5d-a378-4226-afb3-f8ed96ab63b8)
Perintah INSERT digunakan untuk memasukkan data ke dalam tabel. Memasukkan data ke dalam tabel MAHASISWA yang berada dalam skema Modul7. Values yang dimasukkan mencakup informasi seperti ID mahasiswa, tahun masuk, tanggal lahir, tempat lahir, dan jenis kelamin. 

2. perintah DDL untuk membuat sebuah table baru Mahasiswa_Pindahan
```
CREATE TABLE Modul7.MAHASISWA_PINDAHAN(
NIM VARCHAR(15) NOT NULL PRIMARY KEY,
ID_SELEKSI_MASUK SMALLINT,
FOREIGN KEY (ID_SELEKSI_MASUK) REFERENCES
Modul7.SELEKSI_MASUK(ID_SELEKSI_MASUK),
ID_PROGRAM_STUDI SMALLINT,
FOREIGN KEY (ID_PROGRAM_STUDI) REFERENCES
Modul7.PROGRAM_STUDI(ID_PROGRAM_STUDI),
NAMA VARCHAR(45),
ANGKATAN SMALLINT,
TGL_LAHIR DATE,
KOTA_LAHIR VARCHAR(60),
JENIS_KELAMIN CHAR(1) CHECK (JENIS_KELAMIN IN ('W','P'))
);
```
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/a4f9d584-a3be-415e-9930-c1bdf04a0c7d)
Membuat tabel baru bernama MAHASISWA_PINDAHAN dalam skema Modul7 dengan nilai : 
- CREATE TABLE Modul7.MAHASISWA_PINDAHAN: Perintah ini digunakan untuk membuat tabel baru dengan nama MAHASISWA_PINDAHAN dalam skema Modul7.
- NIM VARCHAR(15) NOT NULL PRIMARY KEY: Mendefinisikan kolom NIM dengan tipe data VARCHAR(15). NOT NULL berarti kolom ini harus memiliki nilai dan tidak boleh kosong. PRIMARY KEY berarti kolom ini adalah kunci utama tabel, yang unik untuk setiap baris dan digunakan untuk mengidentifikasi baris tersebut.
- ID_SELEKSI_MASUK SMALLINT, FOREIGN KEY (ID_SELEKSI_MASUK) REFERENCES Modul7.SELEKSI_MASUK(ID_SELEKSI_MASUK): Mendefinisikan kolom ID_SELEKSI_MASUK dengan tipe data SMALLINT dan sebagai kunci asing yang merujuk pada kolom ID_SELEKSI_MASUK di tabel SELEKSI_MASUK dalam skema Modul7.
- ID_PROGRAM_STUDI SMALLINT, FOREIGN KEY (ID_PROGRAM_STUDI) REFERENCES Modul7.PROGRAM_STUDI(ID_PROGRAM_STUDI): Mendefinisikan kolom ID_PROGRAM_STUDI dengan tipe data SMALLINT dan sebagai kunci asing yang merujuk pada kolom ID_PROGRAM_STUDI di tabel PROGRAM_STUDI dalam skema Modul7.
- NAMA VARCHAR(45): Mendefinisikan kolom NAMA dengan tipe data VARCHAR(45).
- ANGKATAN SMALLINT: Mendefinisikan kolom ANGKATAN dengan tipe data SMALLINT.
- TGL_LAHIR DATE: Mendefinisikan kolom TGL_LAHIR dengan tipe data DATE.
- KOTA_LAHIR VARCHAR(60): Mendefinisikan kolom KOTA_LAHIR dengan tipe data VARCHAR(60).
- JENIS_KELAMIN CHAR(1) CHECK (JENIS_KELAMIN IN ('W','P')): Mendefinisikan kolom JENIS_KELAMIN dengan tipe data CHAR(1). CHECK (JENIS_KELAMIN IN ('W','P')) adalah batasan yang memastikan bahwa nilai dalam kolom ini harus ‘W’ atau ‘P’.

3. Insert untuk menambahkan data pada table Mahasiswa_Pindahan
```
INSERT INTO Modul7.MAHASISWA_PINDAHAN
VALUES ('155150500', 1 ,211,'BUDI', 2015,'1997-3-3','BANYUWANGI','P'),
('155150501', 2,212,'ANDI',2015,'1997-2-21','JAKARTA','P'),
('155150502', 2 ,211,'DIMAS', 2015,'1998-4-11','SURABAYA','P'),
('155150503', 2 ,211,'DIDIN',2015,'1997-2-26','BANDUNG','P');
```
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/32ef29d0-5d90-4038-a1c9-d33c31b0bd33)
Menggunakan perintah INSERT untuk memasukkan data ke dalam tabel MAHASISWA_PINDAHAN dalam skema Modul7 dengan memasukkan empat baris data yang akan dimasukkan ke dalam tabel. Setiap nilai dalam tanda kurung sesuai dengan kolom tabel MAHASISWA_PINDAHAN dalam urutan yang telah ditentukan.

4. Tampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa yang memiliki Kota Lahir dengan inisial B dan dari Mahasiswa_Pindahan yang memiliki Nama dengan inisial D. Urutkan berdasarkan NIM.
```
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM Mahasiswa
WHERE KOTA_LAHIR LIKE 'B%' 
UNION
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
from mahasiswa_pindahan
where NAMA like 'D%'
order by NIM;

```
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/810c3f77-7390-431f-bf8e-b4c3cf22ca4a)
Melakukan perintah untuk mengambil data dari dua tabel, yaitu MAHASISWA dan MAHASISWA_PINDAHAN, lalu hasilnya digabungkan. Perintah sql ini menggunakan UNION untuk menggabungkan hasil dari kedua query tersebut menjadi satu set hasil. Dan akan menghasilkan daftar mahasiswa dari kedua tabel yang kota lahirnya dimulai dengan ‘B’ atau namanya dimulai dengan ‘D’, diurutkan berdasarkan NIM. 

5. Tampilkan NIM, NAMA, JENIS_KELAMIN, KOTA LAHIR dan ANGKATAN dari Mahasiswa Angkatan 2015 dan dari Mahasiswa_Pindahan tetapi kecuali Mahasiswa_Pindahan yang memiliki Kota Lahir dengan inisial M urutkan berdasarkan NIM.
```
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM Mahasiswa
WHERE ANGKATAN = 2015
UNION
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM Mahasiswa_Pindahan
WHERE ANGKATAN = 2015 AND NOT (KOTA_LAHIR LIKE 'M%')
ORDER BY NIM;
```
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/8ea49246-6d8e-4605-bf1b-84c222c72ee2)
Melakukan perintah untuk mengambil data dari dua tabel, yaitu MAHASISWA dan MAHASISWA_PINDAHAN. Pada tabel mahasiswa hanya baris dimana angkatan 2015 yang dipilih. Lalu pada tabel mahasiswa_pindahan KOTA_LAHIR tidak dimulai dengan 'M' yang dipilih. Perintah sql ini menggunakan UNION untuk menggabungkan hasil dari kedua query tersebut menjadi satu set hasil. Jadi, kode ini mengambil data mahasiswa dan mahasiswa pindahan yang angkatannya 2015, tetapi untuk mahasiswa pindahan, mereka yang kota lahirnya dimulai dengan ‘M’ tidak termasuk. Kemudian, menggabungkan hasilnya dan mengurutkannya berdasarkan NIM.

## SOAL SUBQUERY
1. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan Mahasiswa Pindahan dengan nama BUDI
2. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan seluruh Mahasiswa Pindahan

## JAWABAN
1. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan Mahasiswa Pindahan dengan nama BUDI
```
SELECT Mahasiswa.NIM, Mahasiswa.NAMA, Mahasiswa.ANGKATAN
FROM Mahasiswa
JOIN Mahasiswa_Pindahan ON Mahasiswa.KOTA_LAHIR = Mahasiswa_Pindahan.KOTA_LAHIR
WHERE Mahasiswa_Pindahan.NAMA = 'BUDI';
```
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/32bb29bd-be8c-4394-954b-58e289949106)
Perintah sql tersebut adalah untuk mencari data mahasiswa yang memiliki nama 'BUDI' pada tabel Mahasiswa_Pindahan dan menampilkan NIM, NAMA, dan ANGKATAN dari tabel Mahasiswa dengan menggunakan JOIN dan WHERE. Dengan penjelasan  perintah seperti ini : 
- SELECT Mahasiswa.NIM, Mahasiswa.NAMA, Mahasiswa.ANGKATAN: Memilih kolom NIM, NAMA, dan ANGKATAN dari tabel Mahasiswa.
- FROM Mahasiswa: Menunjukkan bahwa data diambil dari tabel Mahasiswa.
- JOIN Mahasiswa_Pindahan ON Mahasiswa.KOTA_LAHIR = - Mahasiswa_Pindahan.KOTA_LAHIR: Menggabungkan tabel Mahasiswa dengan tabel Mahasiswa_Pindahan berdasarkan kolom KOTA_LAHIR.
- WHERE Mahasiswa_Pindahan.NAMA = 'BUDI'; Menyaring hasil query untuk hanya menampilkan data yang memiliki nilai 'BUDI' pada kolom NAMA dari tabel Mahasiswa_Pindahan.

2. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan seluruh Mahasiswa Pindahan
```
SELECT Mahasiswa.NIM, Mahasiswa.NAMA, Mahasiswa.ANGKATAN
FROM Mahasiswa
WHERE Mahasiswa.KOTA_LAHIR IN (SELECT DISTINCT KOTA_LAHIR FROM Mahasiswa_Pindahan);
```
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/80a2e1c6-3f9e-4cf0-9651-8578a2ed3ace)
Perintah sql tersebut adalah untuk mencari dan menampilkan data mahasiswa dari tabel Mahasiswa yang berasal dari kota kelahiran yang sama dengan mahasiswa pindahan dengan menggunakan subquery. Dengan penjelasan  perintah seperti ini : 
- SELECT Mahasiswa.NIM, Mahasiswa.NAMA, Mahasiswa.ANGKATAN: Memilih kolom NIM, NAMA, dan ANGKATAN dari tabel Mahasiswa.
- FROM Mahasiswa: Menunjukkan bahwa data diambil dari tabel Mahasiswa.
- WHERE Mahasiswa.KOTA_LAHIR IN (SELECT DISTINCT KOTA_LAHIR FROM Mahasiswa_Pindahan): Menggunakan kondisi WHERE untuk menyaring data, hanya menampilkan data mahasiswa yang berasal dari kota tempat mahasiswa pindahan juga berasal.
- (SELECT DISTINCT KOTA_LAHIR FROM Mahasiswa_Pindahan): Subquery yang menghasilkan daftar kota kelahiran unik dari tabel Mahasiswa_Pindahan.
- Mahasiswa.KOTA_LAHIR IN: Mengindikasikan bahwa hanya data yang memiliki nilai KOTA_LAHIR yang terdapat dalam hasil subquery yang akan ditampilkan