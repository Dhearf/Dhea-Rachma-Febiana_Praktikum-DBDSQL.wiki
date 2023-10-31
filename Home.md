# Tugas 4  SQL JOIN

### LANGKAH PRAKTIKUM 
1. Create database university, lalu running 
`create database university;`
2. Gunakan `use university` agar bisa menjalankan syntax pada bagian database university
### Screenshoot
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/be7b694b-b912-479c-974e-a1b57c48cafd)
### Penjelasan
Membuat database university. Menggunakan use university; untuk mengubah skema database aktif menjadi database university. Setelah perintah ini dijalankan, semua operasi database akan dilakukan dalam konteks database university.

3. Lalu create beberapa table dari sampel university.
### Screenshoot
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/053cb49d-58dd-491a-a253-2634e347e1db)
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/76c155c7-c300-46cc-a243-a0bbad85114e)
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/83618197-c303-4af3-a6cc-879a66d4ee9b)
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/a2d2dd35-0c31-4e9f-afb2-97403b899dcd)
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/aec6ab47-7446-44af-8a77-b39313ee2358)
### Penjelasan
Pertama, ada tabel `classroom` yang isinya tentang ruang kelas. Ada nama gedung (`building`), nomor ruangan (`room_number`), dan kapasitas ruangan (`capacity`). Kunci utamanya adalah gabungan dari `building` dan `room_number`.

Kedua, ada tabel `department` yang berisi info tentang departemen. Ada nama departemen (`dept_name`), gedung (`building`), dan anggaran (`budget`). Kunci utamanya adalah `dept_name`.

Ketiga, ada tabel `course` yang berisi info tentang kursus. Ada ID kursus (`course_id`), judul kursus (`title`), nama departemen (`dept_name`), dan kredit kursus (`credits`). Kunci utamanya adalah `course_id`. Oh ya, ada juga kunci asing yaitu `dept_name` yang merujuk ke tabel `department`.

Keempat, ada tabel `instructor` yang berisi info tentang instruktur. Ada ID (`ID`), nama (`name`), nama departemen (`dept_name`), dan gaji (`salary`). Kunci utamanya adalah `ID`. Ada juga kunci asing yaitu `dept_name` yang merujuk ke tabel `department`.

Dan seterusnya untuk tabel lainnya seperti: `section`, `teaches`, `student`, `takes`, `advisor`, `time_slot`, dan `prereq`. Semua tabel ini saling terhubung melalui kunci asing untuk membentuk struktur database universitas yang lengkap.

4. Lakukan insert data ke dalam tabel-tabel yang telah dibuat. `insert into .. values .. ( );`
### Screenshoot
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/a58bec35-3c2e-44cd-b407-34d7903915ea)
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/49eed748-0636-4949-bee2-e65f4177be4c)
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/70065535-638d-4e6a-8e53-9589100eeb5e)
dan seterusnya..
### Penjelasan
Perintah INSERT INTO .. VALUES .. (); dalam SQL digunakan untuk memasukkan data baru ke dalam tabel. Tabel ini menyimpan informasi tentang slot waktu dengan atribut sesuai dengan `create table` yang telah dibuat sebelumnya.

### LATIHAN
Mengacu pada data berikut https://drive.google.com/drive/folders/1PP6tSH-XIAokt00jeOhxXxTc3rQ26Ra2?usp=sharing
Silakan download dan jalankan, kemudian lakukan perintah soal berikut :
1. Tampilkan semua nama Mahasiswa beserta nama department.

`select student.name, department.dept_name
from student, department
where student.dept_name = department.dept_name;`
### Screenshoot
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/b105018b-511a-4cbe-ba0e-dea64c51de1d)
### Penjelasan
Code tersebut merupakan contoh dari operasi JOIN yang dilakukan pada dua tabel, yaitu student dan department.
- select student.name, department.dept_name: Bagian ini menunjukkan bahwa kita ingin memilih kolom name dari tabel student dan kolom dept_name dari tabel department.
- from student, department: Bagian ini menunjukkan bahwa kita melakukan operasi pada dua tabel, yaitu student dan department.
- where student.dept_name = department.dept_name: Bagian ini adalah klausa where yang digunakan untuk menentukan kondisi yang harus dipenuhi. Dalam hal ini, kita hanya mengambil baris di mana nilai dept_name di tabel student sama dengan nilai dept_name di tabel department.

2. Tampilkan semua nama student beserta nama department yang memiliki total SKS (total credit) lebih dari 100.

`select s.name as student_name, d.dept_name as department_name, SUM(c.credits) as total_credit
from student s
join department d on s.dept_name = d.dept_name
join takes t on s.ID = t.ID
join course c on t.course_id = c.course_id
group by s.name, d.dept_name
having SUM(c.credits) > 100;`
### Screenshoot
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/18e804dd-eb7e-4783-b70d-b55d90a484cc)
### Penjelasan
Code tersebut merupakan contoh dari operasi JOIN yang lebih kompleks yang melibatkan empat tabel: student, department, takes, dan course.
- select s.name as student_name, d.dept_name as department_name, SUM(c.credits) as total_credit: Bagian ini menunjukkan bahwa kita ingin memilih kolom name dari tabel student (diberi alias sebagai student_name), kolom dept_name dari tabel department (diberi alias sebagai department_name), dan jumlah total kredit dari tabel course (diberi alias sebagai total_credit).
- from student s join department d on s.dept_name = d.dept_name join takes t on s.ID = t.ID join course c on t.course_id = c.course_id: Bagian ini menunjukkan bahwa kita melakukan operasi pada empat tabel. Kita menggabungkan tabel student dan department berdasarkan kesamaan nama departemen, kemudian menggabungkan hasilnya dengan tabel takes berdasarkan kesamaan ID siswa, dan akhirnya menggabungkan hasilnya lagi dengan tabel course berdasarkan kesamaan ID kursus.
- group by s.name, d.dept_name: Bagian ini menunjukkan bahwa kita ingin mengelompokkan hasil berdasarkan nama siswa dan nama departemen.
- having SUM(c.credits) > 100: Bagian ini adalah klausa having yang digunakan untuk menentukan kondisi yang harus dipenuhi oleh setiap grup. Dalam hal ini, kita hanya mengambil grup di mana total kredit lebih dari 100.

3. Tampilkan nama student dan nama instructor yang bekerja pada department yang sama.

`select s.name as student_name, i.name as instructor_name
from student s
join department d on s.dept_name = d.dept_name
join instructor i on d.dept_name = i.dept_name;`
### Screenshoot
![image](https://github.com/Dhearf/Dhea-Rachma-Febiana_Praktikum-DBDSQL/assets/119830781/4fd33dfe-bfa4-4afd-9aee-557d930df602)
### Penjelasan
Code tersebut merupakan contoh dari operasi JOIN yang melibatkan tiga tabel: student, department, dan instructor. 
- select s.name as student_name, i.name as instructor_name: Bagian ini menunjukkan bahwa kita ingin memilih kolom name dari tabel student (diberi alias sebagai student_name) dan kolom name dari tabel instructor (diberi alias sebagai instructor_name).
- from student s join department d on s.dept_name = d.dept_name join instructor i on d.dept_name = i.dept_name: Bagian ini menunjukkan bahwa kita melakukan operasi pada tiga tabel. Kita menggabungkan tabel student dan department berdasarkan kesamaan nama departemen, kemudian menggabungkan hasilnya dengan tabel instructor juga berdasarkan kesamaan nama departemen.