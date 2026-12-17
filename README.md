# FORESTY-MiniRiset-ChainOfCustody-2026
# Mini Riset FORESTY 2026/2027 - Digital Forensics (Level 1)

**Judul:** Evaluasi Alur Verifikasi Integritas Bukti Digital (Chain of Custody) Berbasis Hashing Read-Only pada Media Penyimpanan Lokal Terisolasi  
**Nama:** Rangga Noval Maulana  
**Prodi / Angkatan:** S-1 Teknologi Informasi / 2026  

## Ringkasan PoC
Pengujian dilakukan pada VM Kali Linux lokal menggunakan file sintetis 10 MB (`bukti_asli.bin`) untuk memvalidasi deteksi perubahan 1 byte (*tampering*) menggunakan SHA-256 pada akses *read-only* (`chmod 444`).

## Cara Menjalankan
```bash
# 1. Buat file dummy 10MB
dd if=/dev/urandom of=bukti_asli.bin bs=1M count=10

# 2. Kunci read-only & catat baseline hash
chmod 444 bukti_asli.bin
sha256sum bukti_asli.bin > baseline.sha256

# 3. Simulasi normal & tampering 1 byte pada salinan
cp bukti_asli.bin bukti_normal.bin
cp bukti_asli.bin bukti_palsu.bin
chmod 644 bukti_palsu.bin
echo "x" >> bukti_palsu.bin

# 4. Verifikasi hash
cat baseline.sha256 && sha256sum bukti_normal.bin bukti_palsu.bin
