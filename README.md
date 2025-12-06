# project3_so.galuh-backup-Automation-Script

gambar : https://drive.google.com/file/d/1PvoQJQ7vPPTTLeQQzqjFfWJUBzFIb87d/view?usp=sharing
gambar : https://drive.google.com/file/d/1OVB2dICMTag7lzt566ROEFVSW55wLRmJ/view?usp=sharing

Perintah,Fungsi
```
C:\>cd c:,Mengubah direktori saat ini ke root drive C:.

C:\>cd project3_backup,Mengubah direktori saat ini ke folder project3_backup.

C:\project3_backup>type script_backup.bat,Menampilkan isi dari file script_backup.bat ke layar command prompt.

C:\project3_backup>script_backup.bat,Menjalankan file batch yang berisi urutan perintah backup otomatis di atas.

C:\project3_backup>cd Hasil_backup,Mengubah direktori saat ini ke folder Hasil_backup (folder tujuan backup) yang baru dibuat.

C:\project3_backup\Hasil_backup>dir,Menampilkan daftar file dan subdirektori di dalam folder Hasil_backup (verifikasi kedua setelah menjalankan skrip).
```
Perintah,Fungsi
echo off,"Menonaktifkan tampilan perintah saat dieksekusi, sehingga hanya outputnya saja yang terlihat."

:: PROJECT 3 - BACKUP OTOMATIS,"Teks ini adalah komentar (::). Perintah ini diabaikan oleh interpreter batch, fungsinya hanya sebagai judul atau catatan dalam skrip."

:: direktori backup,Komentar yang menjelaskan bagian skrip berikutnya.

mkdir C:\project3_backup\Hasil_backup,Perintah ini digunakan untuk membuat direktori (folder) baru di jalur yang ditentukan. Tujuannya adalah menyiapkan folder induk untuk hasil backup.

:: copy file yang ingin di backup,Komentar yang menjelaskan bagian penyalinan file.

xcopy C:\Documents\*.docx C:\project3_backup\Hasil_backup /S /i /y,Perintah penyalinan file tingkat lanjut yang digunakan untuk menyalin semua file dengan ekstensi .docx dari folder C:\Documents\ ke folder C:\project3_backup\Hasil_backup.

,* *.docx: Wildcard yang mencocokkan semua file dengan ekstensi .docx.

,* /S: Menyalin direktori dan subdirektori kecuali yang kosong.

,"* /i: Jika tujuan tidak ada, xcopy akan menganggapnya sebagai direktori dan membuatnya."

,* /y: Mencegah xcopy meminta konfirmasi penimpaan file (secara otomatis menimpa).

:: Verifikasi hasil backup,Komentar yang menjelaskan bagian verifikasi.

dir C:\project3_backup\Hasil_backup,Perintah ini digunakan untuk menampilkan daftar file dan subdirektori yang ada di dalam folder C:\project3_backup\Hasil_backup. Ini dilakukan untuk memverifikasi file yang baru disalin.

echo Backup selesai! File tersimpan di folder:,Menampilkan pesan keberhasilan ke layar.

echo C:\project3_backup\Hasil_backup,Menampilkan lokasi folder hasil backup ke layar.

echo ------------------------------------------,Menampilkan garis pemisah ke layar.

pause,Menghentikan eksekusi skrip hingga pengguna menekan tombol apa pun.
