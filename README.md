# StudyGroup-MP-Motionlab
studygroup

# Rangkuman Minggu 1 - Version Control (Git)

## Apa itu Version Control?
Version Control adalah sistem yang mencatat setiap perubahan pada file, sehingga kita bisa melihat riwayat versi sebelumnya, Sistem ini yang mencatat dan mengelola perubahan pada file proyek agar versi sebelumnya bisa dilacak.

## Git
Git adalah salah satu sistem version control yang populer digunakan untuk kolaborasi dalam pengembangan software,
Salah satu Version Control System (VCS) yang populer, bersifat distributed dan cepat.

## GitHub
Platform berbasis web untuk menyimpan, berbagi, dan berkolaborasi menggunakan Git.

## Fitur-Fitur Penting di Git
- Menyimpan riwayat perubahan  
- Branching dan merging  
- Kolaborasi antar developer  
- Resolusi konflik

## Alur Kerja Git
1. *Working Directory* – tempat mengedit file  
2. *Staging Area* – tempat menyiapkan file untuk commit  
3. *Repository (Commit)* – tempat penyimpanan versi final

## Perintah Git Dasar
git init
git add
git commit -m "pesan"
git status
git push
git pull
git branch
git merge

## Branching dan Merging
Digunakan untuk membuat cabang pengembangan terpisah dan menggabungkannya kembali ke branch utama, Dengan membuat branch, kita bisa bekerja pada fitur baru, memperbaiki bug, atau melakukan eksperimen tanpa mengganggu kode utama.

## Resolusi Konflik
Terjadi saat dua perubahan berbeda dilakukan pada baris yang sama, harus diselesaikan secara manual. 
Proses penyelesaian konflik dilakukan secara manual agar tidak ada bagian kode yang hilang atau tertimpa oleh versi lain. Setelah konflik diselesaikan, file disimpan kembali dan dilakukan commit untuk menyelesaikan proses merge.

## Berkolaborasi di Git
Dilakukan dengan clone, pull, push, dan pull request melalui platform seperti GitHub.
Clone digunakan untuk menyalin repository online ke komputer lokal.
Pull digunakan untuk mengambil pembaruan terbaru dari repository utama.
Push digunakan untuk mengunggah hasil perubahan dari lokal ke repository online.

