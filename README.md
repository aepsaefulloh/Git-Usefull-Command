# 📚 Git Cheatsheet: Perintah Penting (Simpel & Mudah)

> Dokumentasi ringkas perintah Git yang sering dipakai. Cocok untuk pemula atau referensi cepat.

---

## 1. Konfigurasi Awal
| Perintah | Keterangan |
|--------|------------|
| `git config --global user.name "Nama Kamu"` | Set nama kamu |
| `git config --global user.email "email@contoh.com"` | Set email kamu |
| `git config --list` | Lihat semua konfigurasi |

---

## 2. Membuat / Mengakses Repository
| Perintah | Keterangan |
|--------|------------|
| `git init` | Buat repo baru di folder ini |
| `git clone <url>` | Salin repo dari internet |

---

## 3. Menyimpan Perubahan (Commit)
| Perintah | Keterangan |
|--------|------------|
| `git status` | Lihat status file |
| `git add <nama-file>` | Tambahkan file ke staging |
| `git add .` | Tambahkan **semua** file |
| `git commit -m "pesan"` | Simpan perubahan |
| `git commit -am "pesan"` | Add + commit sekaligus (file lama) |

---

## 4. Melihat Riwayat
| Perintah | Keterangan |
|--------|------------|
| `git log` | Lihat daftar commit |
| `git log --oneline` | Commit dalam 1 baris |
| `git diff` | Perubahan belum di-add |
| `git diff --staged` | Perubahan sudah di-add |

---

## 5. Branch (Cabang)
| Perintah | Keterangan |
|--------|------------|
| `git branch` | Lihat semua branch |
| `git branch <nama>` | Buat branch baru |
| `git switch <nama>` | Pindah branch |
| `git switch -c <nama>` | Buat + pindah branch |
| `git merge <nama>` | Gabungkan branch |

---

## 6. Sinkronisasi dengan Remote (GitHub/GitLab)
| Perintah | Keterangan |
|--------|------------|
| `git remote -v` | Lihat remote |
| `git remote add origin <url>` | Hubungkan ke repo online |
| `git push origin main` | Kirim ke GitHub |
| `git push -u origin main` | Push + set default |
| `git pull` | Ambil + gabung dari remote |
| `git fetch` | Ambil tapi belum digabung |

---

## 7. Membatalkan Perubahan
| Perintah | Keterangan |
|--------|------------|
| `git restore <file>` | Batalkan perubahan (belum add) |
| `git restore --staged <file>` | Keluarkan dari staging |
| `git reset HEAD~1` | Batalkan commit (perubahan tetap) |
| `git reset --hard HEAD~1` | **Hapus** commit + perubahan |

---

## 8. Lain-lain
| Perintah | Keterangan |
|--------|------------|
| `git stash` | Simpan sementara |
| `git stash pop` | Kembalikan stash |
| `git tag v1.0` | Beri versi |
| `git push origin --tags` | Kirim tag |

---

## 💡 Tips Cepat
- Selalu `git status` sebelum commit.
- Pesan commit **jelas**: `"Fix login bug"`, bukan `"update"`.
- Gunakan branch: `git switch -c fitur-login`

---
*Dicetak pada: November 2025*  
