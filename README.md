# Skill Claude: Tulis Bab Skripsi (Teknik Informatika)

Skill Claude untuk menulis dan merevisi proposal serta laporan tugas akhir sesuai pedoman penulisan tugas akhir **Program Studi Teknik Informatika**. Kalau pedoman prodimu punya aturan yang berbeda, lampirkan atau sebutkan di chat, nanti Claude mengikuti pedomanmu.

Yang dikerjakan skill ini:

- Menyusun Bab I–V, Ringkasan, dan Abstrak sesuai struktur pedoman TA Teknik Informatika.
- Menulis argumen yang dalam: tinjauan pustaka berupa sintesis, setiap keputusan desain diberi alasan, dan klaim disesuaikan dengan kekuatan buktinya.
- Menghindari gaya tulisan AI yang generik serta kesalahan bahasa yang sering dicoret dosen.
- Memparafrase dengan benar, bukan sekadar mengganti sinonim, dengan target similarity Turnitin di bawah 20%.
- Tidak mengarang angka atau sumber. Bagian yang kosong ditandai `[PERLU DIISI]`.

## Cara pasang

### Cara 1: Minta Claude yang pasangkan (paling gampang)

Buka chat baru di [claude.ai](https://claude.ai) atau aplikasi Claude, lalu kirim pesan ini:

```
Tolong pasangkan skill dari repo GitHub ini:
https://github.com/ranggahalimperdana/skill-penulisan-skirpsi-claude

Ambil folder tulis-bab-skripsi (isinya SKILL.md), lalu siapkan sebagai skill supaya bisa saya simpan ke akun saya.
```

Claude akan membaca repo ini lalu menampilkan kartu skill yang bisa langsung kamu simpan. Kalau Claude malah mengirim file `.skill` atau `.zip`, lanjut ke langkah 3 di Cara 2.

### Cara 2: Upload manual

1. Download file [`tulis-bab-skripsi.zip`](tulis-bab-skripsi.zip) dari repo ini (klik filenya, lalu klik tombol download).
2. Jangan di-extract. Biarkan tetap berbentuk `.zip`.
3. Di Claude, buka **Customize > Skills**, pilih upload skill, lalu pilih file zip tadi.
4. Pastikan skill **tulis-bab-skripsi** dalam keadaan aktif.

Kalau menu Skills tidak muncul, aktifkan dulu fitur *code execution* di pengaturan Claude.

### Untuk pengguna Claude Code

```bash
git clone https://github.com/ranggahalimperdana/skill-penulisan-skirpsi-claude.git
cp -r skill-penulisan-skirpsi-claude/tulis-bab-skripsi ~/.claude/skills/
```

## Cara pakai

Setelah terpasang, langsung saja minta di chat. Contoh:

- "Tuliskan 1.1 Latar Belakang dari poin-poin ini: ..."
- "Sunting paragraf tinjauan pustaka saya ini: ..."
- "Parafrasekan kalimat ini, sumbernya (Nama, 2024): ..."
- "Cek apakah rumusan masalah saya sudah sesuai pedoman?"

Hasilnya paling bagus kalau kamu melampirkan naskah Word, proposal terakhir, atau daftar pustaka dari *reference manager* (Zotero, Mendeley, dan sejenisnya), supaya istilah dan sitasinya mengikuti naskahmu.

Aturan bawaan skill ini: sitasi APA 7, sumber tiga tahun terakhir bila memungkinkan, dan tiga desimal untuk metrik. Kalau pembimbingmu menetapkan aturan lain, sebutkan saja di chat.

## Catatan penting

- Skill ini membantu menulis, bukan menggantikan riset. Data, angka, dan keputusan desain tetap harus berasal dari penelitianmu sendiri.
- Periksa ulang setiap sitasi dan angka sebelum naskah diserahkan.
- Ikuti arahan pembimbing kalau berbeda dengan isi skill ini.
