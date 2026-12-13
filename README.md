# Monitoring RIM Operasional (GitHub Pages + Firebase)

## 1. Siapkan Firebase
1. Buka https://console.firebase.google.com → **Add project**.
2. **Build → Firestore Database → Create database** (pilih lokasi `asia-southeast2` Jakarta, mode production).
3. Tab **Rules** → tempel isi `firestore.rules` → **Publish**.
4. **Build → Authentication → Get started → Sign-in method → Email/Password → Enable**.
5. Tab **Users → Add user**: buat akun untuk tiap anggota tim (email + password).
6. **Project settings (ikon roda gigi) → Your apps → Web (</>)** → daftarkan app → salin objek `firebaseConfig`.

## 2. Isi konfigurasi
Buka `index.html`, cari blok `ISI KONFIGURASI FIREBASE`, ganti nilai `cfg` dengan milik Anda.
(API key Firebase memang publik; keamanan data dijaga oleh Rules + login di atas.)

## 3. Upload ke GitHub
1. Buat repository baru, upload `index.html` (dan file lain bila perlu).
2. **Settings → Pages → Branch: main, folder: / (root) → Save**.
3. Alamat: `https://USERNAME.github.io/NAMA-REPO/`.

## 4. Izinkan domain login
Firebase → **Authentication → Settings → Authorized domains → Add domain**: `USERNAME.github.io`.

## 5. Pemakaian
Login → **Impor Excel** (pilih template Anda) → data masuk database bersama.
Menu **Label Ordner** dan **Daftar Rak** punya tombol **Cetak** (A4, skala 100%, matikan "headers and footers" di dialog cetak).
Tanpa mengisi konfigurasi, aplikasi berjalan dalam mode lokal (data hanya di browser itu).
