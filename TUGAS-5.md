# FUNGSI SKALAR DAN FUNGSI AGREGASI

## 1. Fungsi Skalar
## a. String Function
### Concat
```select CONCAT_WS(' ', ID,' ' , NAME) as NIM_dan_NAMA from STUDENT; ```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/0ced1318-4a3d-4fb5-866d-d37e31b08a07)

Fungsi CONCAT_WS untuk menggabungkan dua kolom, yaitu ID dan NAME, dengan spasi sebagai pemisah. Hasil gabungan kolom tersebut diberi nama NIM_dan_NAMA.

### SUBSTR_INDEX
```select SUBSTRING_INDEX(DEPT_NAME, ' ',1) as KATA_PERTAMA_JURUSAN from department;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/160dfc60-493f-4573-af6e-f5f436e1eb30)

Fungsi SUBSTRING_INDEX digunakan untuk mengambil kata pertama dari nilai kolom DEPT_NAME pada tabel department. Dan akan terbentuk kolom baru bernama KATA_PERTAMA_JURUSAN yang berisi kata pertama dari nama departemen.

### SUBSTR
```select SUBSTR(dept_name, 1, 3) as karakter from DEPARTMENT;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/a71a82c6-f0cd-4233-92bb-86d14d9d8169)

Fungsi ini akan menampilkan string berdasarkan string yang diinginkan. Fungsi SUBSTR() digunakan untuk mengembalikan substring dari string tertentu, dimulai dari posisi yang ditentukan dan memiliki panjang yang ditentukan, Yaitu digunakan untuk memilih tiga karakter pertama dari nama departemen yang disimpan di tabel DEPARTMENT.  Dan akan terbentuk kolom baru bernama karakter yang berisi tiga karakter pertama dari nama departemen.


### LENGTH
```select length(DEPT_NAME) as JUM_KARAKTER from DEPARTMENT;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/1cbbc970-c1bf-48fc-8809-891cac00507e)

Fungsi LENGTH() digunakan untuk menghitung banyak nya karakter pada tiap
data di suatu kolom. Fungsi length(DEPT_NAME) menghitung jumlah karakter dalam kolom DEPT_NAME untuk setiap baris di tabel DEPARTMENT. Hasilnya akan ditampilkan dalam kolom baru bernama JUM_KARAKTER. 

### REPLACE
```select NAME, replace (NAME, 'Arias', 'Ajun') as NAMA_BARU from INSTRUCTOR;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/53ab1ca1-41b5-4f14-984a-71d639a3f02c)

Fungsi replace() akan menggantikan sebuah text dengan text
yang diinginkan. Fungsi replace (NAME, 'Arias', 'Ajun') mengganti setiap kemunculan ‘Arias’ dalam kolom NAME dengan ‘Ajun’ untuk setiap baris di tabel INSTRUCTOR. Hasilnya akan ditampilkan dalam kolom baru bernama NAMA_BARU.


## Numeric Function (Math)
### ABS
```select ABS(TOT_CRED) from STUDENT;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/bfa1f81f-ca1b-4bed-820c-5762bad1a138)

Fungsi abs singkatan dari absolute. Sesuai namanya, fungsi ini akan mengembalikan nilai absolut dari nilai input. Fungsi ABS(TOT_CRED) menghitung nilai absolut dari kolom TOT_CRED untuk setiap baris di tabel STUDENT. Yaitu dengan memberikan nilai absolut dari total kredit untuk setiap siswa dalam tabel STUDENT.

### CEILING
```select CEILING(TOT_CRED) from STUDENT;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/a16b0ffe-fc13-45f4-ad7a-46fe6c02de95)

Fungsi CEILING digunakan untuk mengembalikan nilai integer terbesar dari nilai input tersebut. Fungsi CEILING(TOT_CRED) menghitung nilai pembulatan ke atas dari kolom TOT_CRED untuk setiap baris di tabel STUDENT. Yaitu dengan memberikan nilai pembulatan ke atas dari total kredit untuk setiap siswa dalam tabel STUDENT.

### FLOOR
```select FLOOR (TOT_CRED) from STUDENT; ```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/80e2472e-f7b6-424b-8dc9-03adff341602)

Fungsi FLOOR akan mengembalikan nilai integer terkecil yang terdekat dari nilai input. Yaitu dengan mengambil nilai dari kolom TOT_CRED dalam tabel STUDENT, membulatkan setiap nilai ke bawah ke angka bulat terdekat, dan mengembalikan hasilnya. Jika TOT_CRED adalah kolom dengan nilai desimal, fungsi FLOOR() akan menghilangkan semua angka setelah titik desimal. Namun karena TOT_CRED sudah berisi angka bulat, nilai tersebut tidak akan berubah.

### ROUND
```select ROUND(TOT_CRED) from STUDENT; ```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/9c20be39-442f-49d6-9bf4-bd2d92f665e4)

Fungsi ROUND akan mengembalikan nilai pembulatan dari suatu nilai desimal.
Dengan mengambil nilai dari kolom TOT_CRED dalam tabel STUDENT, membulatkan setiap nilai ke angka bulat terdekat, dan mengembalikan hasilnya. Misalkan, jika nilai TOT_CRED adalah 3.7, maka ROUND(TOT_CRED) akan menghasilkan 4.

### SQRT
```select SQRT (TOT_CRED) from STUDENT; ```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/87e3269c-42e0-48a2-b195-2d9a64ae61fe)

Fungsi SQRT akan mengembalikan nilai akar kuadrat dari nilai input. Dengan mengambil nilai dari kolom TOT_CRED dalam tabel STUDENT, menghitung akar kuadrat dari setiap nilai, dan mengembalikan hasilnya. Misalkan, jika nilai TOT_CRED adalah 9, maka SQRT(TOT_CRED) akan menghasilkan 3.

## Date function
### CURDATE
```select CURDATE() as TANGGAL_SEKARANG;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/cc567ff0-0564-455e-8fc6-96dc91c58502)

Fungsi CURDATE() mengembalikan tanggal saat ini. Digunakan untuk mengambil tanggal saat ini dari sistem database dan menampilkan hasilnya dalam kolom yang diberi label “TANGGAL_SEKARANG”.

### CURTIME
```select CURTIME() as WAKTU_SEKARANG; ```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/406cf34a-254d-4ed5-8ccb-e1e80d694411)

Fungsi CURTIME() mengembalikan waktu saat ini. Digunakan untuk mengambil waktu saat ini dari sistem database dan menampilkan hasilnya dalam kolom yang diberi label “WAKTU_SEKARANG”.

### TIMESTAMP
```select TIMESTAMP("2023-11-07") as WAKTU_SAAT_INI; ```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/4d16f0e8-e485-40a8-80e7-d77f930999bb)

Fungsi TIMESTAMP() mengembalikan nilai datetime berdasarkan tanggal atau
nilai datetime. Digunakan untuk mengubah string “2023-11-07” menjadi format timestamp dan menampilkan hasilnya dalam kolom yang diberi label “WAKTU_SAAT_INI”.

## 2. Fungsi Agregasi
### SUM dan AVG

```select SUM(TOT_CRED) from STUDENT; ```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/009c6d34-0efa-4089-ae8c-24667aff54a1)

Fungsi SUM digunakan menjumlahkan sekelompok nilai dalam satu kolom. Digunakan untuk menghitung total dari kolom TOT_CRED di tabel STUDENT. Hasilnya akan menjadi total kredit semua siswa jika TOT_CRED merujuk pada jumlah kredit yang dimiliki oleh setiap siswa.

```select AVG(TOT_CRED) from STUDENT;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/e7c8b925-37f6-4f9a-bf14-acbecb1fbd9d)

Fungsi AVG digunakan untuk menghitung rata-rata nilai data dari suatu kolom yang bertipe data numeric. Yaitu disini untuk menghitung rata-rata (AVG) dari kolom TOT_CRED pada tabel STUDENT.  Dengan mengambil semua nilai dalam kolom TOT_CRED, menjumlahkannya, dan kemudian membagi total tersebut dengan jumlah baris data dalam kolom tersebut. Hasilnya adalah rata-rata kredit total (TOT_CRED) dari semua siswa dalam tabel STUDENT.

Dan berikut contoh dari penghitungan SUM dan AVG yang digabungkan : 
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/fcc47e38-fe33-4bfe-b422-c4a7302fe96f)

### COUNT

```select COUNT(BUDGET) from DEPARTMENT; ```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/9dfab1e0-8ca9-4ea8-a3e5-fd1a0e05ae24)

Fungsi COUNT digunakan untuk menghitung banyak nya baris di suatu kolom. Disini yaitu untuk menghitung jumlah (COUNT) dari kolom BUDGET pada tabel DEPARTMENT.

### klausa group by dan klausa Having
```select AVG(BUDGET) as RATA2_BUDGET, DEPT_NAME as NAMA_DEPARTMEN from department  group by DEPT_NAME having AVG(BUDGET)> 2;```

![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/7cdc05f8-586f-4796-9fde-641e0e728fb2)

Fungsi ini menghitung rata-rata (AVG) dari kolom BUDGET dan memilih nama departemen (DEPT_NAME) dari tabel DEPARTMENT. Hasil perhitungan rata-rata ini diberi alias RATA2_BUDGET dan nama departemen diberi alias NAMA_DEPARTMEN. Lalu akan dikelompokkan berdasarkan DEPT_NAME dengan kata kunci GROUP BY, yang berarti akan ada satu baris output untuk setiap DEPT_NAME unik dalam tabel. Terakhir, klausa HAVING digunakan untuk memfilter hasil sehingga hanya departemen dengan rata-rata BUDGET lebih dari 2 yang ditampilkan. 