# 🧺 Cara Kerja Storage di Loundry Sepatu - Dijelasin Santai!

Yo! Jadi lo mau ngerti gimana data bekerja di aplikasi laundry ini, kan? Gue jelasin dengan super detail, kayak lo lagi tanya ke teman. Gampang!

---

## **1️⃣ SHARED PREFERENCES - TEMA GELAP/TERANG**

### Ini Apa Sih?

Bayangin lo punya **smartphone dengan tombol dark mode**. Tombol itu ditekan, terus semua warna jadi gelap. Terus lo tutup aplikasi. Besoknya lo buka aplikasi lagi... **warna masih gelap kan?**

Nah, **siapa yang inget** bahwa lo suka dark mode? Siapa yang nyimpan preferensi lo itu?

**Jawab: SharedPreferences!**

SharedPreferences itu kayak **catatan di papan tulis rumah lo sendiri**. Cuma lo yang bisa liat, cuma simpel-simpel, tapi **persisten** (gak hilang).

### Gimana Cara Kerjanya? (Langkah demi Langkah)

Gini nih, cerita dari awal sampai akhir:

**HARI PERTAMA:**

```
Pukul 10:00 AM
You open app for the first time
    ↓
App: "Yooo, user ini baru. Apa tema preferensinya?"
    ↓
SharedPreferences: "Gak ada data apa-apa di catatan gue"
    ↓
App: "Yaudah, pakai default. Light mode aja."
    ↓
[APP SHOW: Light mode dengan warna terang]
    ↓
Pukul 11:00 AM
User open Settings
    ↓
User lihat toggle "Dark Mode: OFF"
    ↓
User swipe toggle ke ON
    ↓
App: "Wah, user mau dark mode!"
    ↓
ThemeService.toggleTheme() dijalankan:
    - isDarkMode = true (update di app memory)
    - SharedPreferences.setBool('isDarkMode', true)
      → Catat di papan tulis: "isDarkMode = true"
    ↓
[APP INSTANTLY CHANGE: All colors go dark] 🌙
    ↓
User: "Aahhh, gelap jadi. Bagus!"
    ↓
Pukul 11:30 AM
User: "Udah, gue mau tidur"
    ↓
User swipe app away (close aplikasi completely)
```

**HARI KEDUA:**

```
Pukul 10:00 AM (next day)
User bangun tidur, buka aplikasi lagi
    ↓
main.dart runs:
    - ThemeService.init() dipanggil
    ↓
ThemeService: "Yo, catatan di papan tulis apa?"
    ↓
SharedPreferences: "Catatan gue: isDarkMode = true"
    ↓
ThemeService: "Oke, pakai dark mode deh"
    ↓
[APP OPEN: Langsung dark mode!] 🌙
    ↓
User: "Wah, kenapa udah dark mode?"
User: "Oh iya, gue kemarin set dark mode"
User: "Keren, inget preferensi gue!"
```

### Paham Kan?

SharedPreferences itu **catatan simpel yang persisten**. Cuma buat info kecil-kecilan kayak:

- Dark mode on/off ✅
- Notifikasi on/off ✅
- Bahasa pilihan ✅
- Font size ✅

**Bukan untuk** simpan data besar-besaran atau kompleks.

### Lokasi Fisik di File

Kode yang handle tema ada di:

```
lib/shared/services/theme_service.dart
```

Kalau lo buka file itu, lo lihat:

```dart
class ThemeService extends GetxService {
  final RxBool isDarkMode = false.obs;  // ← Ini observable (bisa di-observe di UI)

  Future<void> init() async {
    final prefs = await SharedPreferences.getInstance();
    bool saved = prefs.getBool('isDarkMode') ?? false;
    isDarkMode.value = saved;  // Load dari papan tulis (SharedPreferences)
  }

  Future<void> toggleTheme() async {
    final prefs = await SharedPreferences.getInstance();
    isDarkMode.value = !isDarkMode.value;  // Toggle
    await prefs.setBool('isDarkMode', isDarkMode.value);  // Catat di papan tulis
  }
}
```

**Yang penting:**

- `init()` = Baca catatan pas app start
- `toggleTheme()` = Update catatan saat user toggle

### Dimana Tampilannya?

Settings page (bawah navbar):

```
Settings Page
    ↓
🎨 Theme Persistence (SharedPreferences)
    ↓
┌─────────────────────────────────┐
│ Dark Mode        [TOGGLE SWITCH] │
│                                 │
│ Status: Currently ON            │
└─────────────────────────────────┘
```

User klik toggle, terus:

1. UI change instantly (dark mode on)
2. SharedPreferences update (save ke disk)
3. Next time user open app, dark mode langsung aktif ✨

---

## **2️⃣ HIVE - PENYIMPANAN DATA LOKAL**

### Ini Apa Sih?

Okay, jadi **SharedPreferences itu cuma buat simpan nilai simpel** (true/false, string pendek, number).

Tapi gimana kalau lo mau simpan **data yang kompleks**? Misalnya:

- List of orders (berisi banyak fields)
- User profile (foto, nama, email, phone, dll)
- Settings kompleks (array, nested objects)

Nah, untuk itu... **Hive!**

Hive itu kayak **lemari/filing cabinet besar di rumah lo**. Di dalamnya ada banyak **laci dengan label**. Setiap laci bisa isi barang berbeda-beda.

### Gimana Cara Kerjanya?

**SCENARIO: User input nama pemilik laundry di settings**

```
User di Settings Page
    ↓
Lihat section: "💾 Local Storage (Hive)"
    ↓
Ada text field, user ketik: "Budi Santoso"
    ↓
User tap button: "Simpan ke Hive"
    ↓
LocalStorageService.write('nama_pemilik', 'Budi Santoso') dipanggil
    ↓
Hive.box('appBox').put('nama_pemilik', 'Budi Santoso')
    ↓
    Hive buka almari (box) bernama 'appBox'
    Hive tulis ke laci dengan label 'nama_pemilik'
    Value: 'Budi Santoso'
    ↓
💾 Data disimpan ke device storage (flash memory, gak hilang)
    ↓
[UI update] Status: "✅ Data saved!"
[UI display] "Budi Santoso"
    ↓
User close app completely (kill app dari memory)
```

**BESOKNYA:**

```
User buka app lagi
    ↓
main.dart run:
    - LocalStorageService.init()
    - Ini buka almari 'appBox'
    ↓
Settings page rebuild
    ↓
LocalStorageService.read<String>('nama_pemilik')
    ↓
Hive.box('appBox').get('nama_pemilik')
    ↓
    Hive buka almari 'appBox'
    Hive buka laci 'nama_pemilik'
    Return: 'Budi Santoso'
    ↓
[UI display] "Budi Santoso" (data masih ada!) ✨
```

### Lebih Detail: Gimana Hive Nyimpen Data?

Gini nih, saat lo jalanin:

```dart
await LocalStorageService.write('nama_pemilik', 'Budi Santoso');
```

Yang terjadi adalah:

**STEP 1: Ambil box**

```
Hive: "Mau buka box apa?"
Code: "Buka box 'appBox'"
Hive: "Oke, lagi membuka..."
```

**STEP 2: Tulis data**

```
Code: "Tulis ke laci 'nama_pemilik'"
Hive: "Oke, lagi menulis..."
Hive: "Data: 'Budi Santoso'"
Hive: "Selesai! Disimpan ke flash memory"
```

**STEP 3: Verify**

```
App: "Berhasil disimpan?"
Hive: "Yep, berhasil!"
App: "Yay!"
```

### Kalo Baca Data?

```dart
String? nama = LocalStorageService.read<String>('nama_pemilik');
```

Yang terjadi:

```
LocalStorageService: "Hive, baca dari laci 'nama_pemilik'"
    ↓
Hive: "Searching... Found it!"
Hive: "Value: 'Budi Santoso'"
    ↓
LocalStorageService: "Oke, return ke app"
    ↓
nama = 'Budi Santoso'
```

### Data Apa Aja Bisa Disimpan?

```dart
// String
await LocalStorageService.write('nama', 'Budi');
// ✅ OK

// Number
await LocalStorageService.write('umur', 25);
// ✅ OK

// Boolean
await LocalStorageService.write('verified', true);
// ✅ OK

// List (array)
await LocalStorageService.write('hobi', ['coding', 'gaming', 'tidur']);
// ✅ OK

// Map (object/dictionary)
await LocalStorageService.write('user', {
  'nama': 'Budi',
  'email': 'budi@laundry.com',
  'phone': '081234567890',
});
// ✅ OK

// Nested (kompleks)
await LocalStorageService.write('data', {
  'profile': {
    'nama': 'Budi',
    'contact': {
      'email': 'budi@laundry.com',
      'phone': '081234567890',
    }
  },
  'orders': [
    {'id': 1, 'status': 'done'},
    {'id': 2, 'status': 'pending'},
  ]
});
// ✅ OK (Hive handle nested data)
```

### Sebaliknya: Gimana Baca Data?

```dart
// Baca string
String? nama = LocalStorageService.read<String>('nama');
// Output: "Budi"

// Baca number
int? umur = LocalStorageService.read<int>('umur');
// Output: 25

// Baca list
List? hobi = LocalStorageService.read<List>('hobi');
// Output: ['coding', 'gaming', 'tidur']

// Baca map
Map? user = LocalStorageService.read<Map>('user');
// Output: {'nama': 'Budi', 'email': '...', 'phone': '...'}
```

### Hapus Data?

```dart
await LocalStorageService.delete('nama');
// Laci 'nama' dihapus dari almari
```

### Lokasi Fisik di File

Kode yang handle Hive ada di:

```
lib/shared/services/local_storage_service.dart
```

Buka file itu:

```dart
class LocalStorageService {
  static const String boxName = 'appBox';  // Nama almari

  static Box<dynamic> get box => Hive.box(boxName);  // Akses ke almari

  // Buka almari saat app start
  static Future<void> init() async {
    await Hive.initFlutter();  // Initialize Hive di Flutter
    await Hive.openBox(boxName);  // Buka almari 'appBox'
  }

  // Simpan ke almari
  static Future<void> write(String key, dynamic value) async {
    await box.put(key, value);  // Tulis ke laci 'key'
  }

  // Baca dari almari
  static T? read<T>(String key) {
    return box.get(key) as T?;  // Baca dari laci 'key'
  }

  // Hapus dari almari
  static Future<void> delete(String key) async {
    await box.delete(key);  // Hapus laci 'key'
  }
}
```

### Dimana Tampilannya?

Settings page (same section):

```
Settings Page
    ↓
💾 Local Storage (Hive)
    ↓
┌─────────────────────────────────┐
│ Input: [     Type text here    ] │
│ Button: [Simpan ke Hive]        │
│                                 │
│ Status: ✅ Data saved!          │
│ Display: "Budi Santoso"         │
└─────────────────────────────────┘
```

User:

1. Type text
2. Click "Simpan ke Hive"
3. Data tersimpan di Hive (almari)
4. Display updated instantly
5. Next time app open, data masih ada ✨

### Kapan Pakai Hive?

✅ **Pakai Hive untuk:**

- Cache data (product list yang berat di-fetch dari server)
- Offline persistence (user buka app offline, Hive bisa kasih data)
- Data lokal kompleks (settings dengan nested objects)
- Temp storage (simpan data sementara)

❌ **Jangan pakai Hive untuk:**

- Sync antar device (Hive cuma lokal)
- Data sensitive (password, token) - pakai SharedPreferences atau secure storage
- Data besar banget (misalnya video)

---

## **3️⃣ SUPABASE - CLOUD AUTH & DATABASE (The Big Boss)**

### Ini Apa Sih?

Okay, jadi SharedPreferences itu **catatan kecil di rumah lo**. Hive itu **almari di rumah lo**. Tapi **keduanya gak sync ke tempat lain**.

Sekarang gimana kalau:

- Lo login di smartphone, terus buka app di tablet...
- Apakah data lo di tablet sama dengan di smartphone?
- **TIDAK!** Karena Hive itu lokal per device.

Nah, untuk itu... **Supabase!**

Supabase itu kayak **kantor pusat bank di kota** yang:

- Nyimpen uang penting (authentication)
- Sync ke semua cabang (devices)
- Aman dengan security (RLS)
- Backup otomatis
- Open 24/7

### Gimana Cara Kerjanya?

**SCENARIO: User pertama kali signup/login**

```
[USER BUKA APP]
    ↓
App check: "Ini user pertama kali?"
    ↓
AuthService.isLoggedIn()
    └─ Cek Supabase: "Ada JWT token?"
    └─ Ada token? YES → User pernah login
    └─ Ada token? NO → User belum login
    ↓
Kalau NO:
    [App redirect ke /login]
    ↓
[LOGIN PAGE]
    ↓
User: "Yo, gue baru nih"
User click: "Belum punya akun? Daftar"
    ↓
[SIGNUP PAGE]
    ↓
User input:
    - Nama: "Budi Santoso"
    - Email: "budi@laundry.com"
    - Password: "password123"
    ↓
User click: "Daftar"
    ↓
AuthController.signUp() dipanggil
    ↓
    STEP 1: AuthService.signUp(email, password, fullName)
    └─ Kirim request HTTPS ke Supabase server
    └─ POST /auth/v1/signup
    └─ Body: {
           email: "budi@laundry.com",
           password: "password123"
       }
    ↓
    Supabase server (di cloud) terima request
        1. Check: "Email ini udah ada?"
        2. Check: "Password strong enough?"
        3. Hash password (encrypt)
        4. Create user di database
        5. Return: {
               user: {
                   id: "uuid-abc123",
                   email: "budi@laundry.com"
               },
               session: {
                   access_token: "jwt-token-xyz789",
                   ...
               }
           }
    ↓
    App terima response dari Supabase
    ↓
    STEP 2: UserRepository.upsertUser()
    └─ Create user profile di database
    └─ POST /rest/v1/users
    └─ Body: {
           id: "uuid-abc123",
           email: "budi@laundry.com",
           full_name: "Budi Santoso"
       }
    ↓
    Supabase insert ke table 'users'
    ↓
    STEP 3: Store JWT token in app memory
    └─ JWT = credentials untuk request berikutnya
    ↓
    STEP 4: Update app state
    └─ currentUser.value = UserModel(
           id: "uuid-abc123",
           email: "budi@laundry.com",
           fullName: "Budi Santoso"
       )
    ↓
    STEP 5: Redirect ke /home
    ↓
✅ SIGNUP SUCCESS! User sekarang logged in!
    ↓
[HOME PAGE]
    ↓
App bisa akses protected resources (pake JWT token)
```

### Gimana Login?

```
[LOGIN PAGE]
    ↓
User input:
    - Email: "budi@laundry.com"
    - Password: "password123"
    ↓
User click: "Login"
    ↓
AuthController.signIn() dipanggil
    ↓
    STEP 1: AuthService.signIn(email, password)
    └─ Kirim request HTTPS ke Supabase server
    └─ POST /auth/v1/token
    └─ Body: {
           email: "budi@laundry.com",
           password: "password123"
       }
    ↓
    Supabase server check:
        1. Check: "Email ini ada?"
        2. Hash password yang dikirim + compare dengan yang tersimpan
        3. Cocok? Generate JWT token
        4. Return: {
               user: {id: "uuid-abc123", email: ...},
               session: {access_token: "jwt-token-xyz789", ...}
           }
        5. TIDAK cocok? Return error
    ↓
    Kalau berhasil:
        App terima JWT token
        ↓
        STEP 2: App fetch user profile
        └─ UserRepository.fetchUserById("uuid-abc123")
        └─ GET /rest/v1/users?id=eq.uuid-abc123
        └─ (Pake JWT token untuk authorization)
        ↓
        Supabase check RLS (Row Level Security):
        └─ "User ini punya akses ke data ini?"
        └─ user.id == 'uuid-abc123'? (checking own data)
        └─ YES → Return data
        └─ NO → Return 403 Forbidden
        ↓
        App update state
        └─ currentUser.value = UserModel(...)
        ↓
        Redirect ke /home
        ↓
        ✅ LOGIN SUCCESS!
```

### Gimana Logout?

```
[ACCOUNT PAGE]
    ↓
User lihat profil mereka
User click: "Logout"
    ↓
AuthController.signOut() dipanggil
    ↓
    STEP 1: AuthService.signOut()
    └─ Kirim request HTTPS ke Supabase
    └─ POST /auth/v1/logout
    └─ (Pake JWT token)
    ↓
    Supabase server:
        1. Invalidate JWT token
        2. Clear session
        3. Return: success
    ↓
    STEP 2: Clear app state
    └─ JWT token dihapus dari memory
    └─ currentUser.value = null
    ↓
    STEP 3: Redirect
    └─ Get.offNamed('/login')
    ↓
[LOGIN PAGE]
    ↓
✅ LOGOUT SUCCESS! User kembali ke awal.
```

### Gimana Real-Time Update?

Misalnya:

- User A (di HP) update nama mereka
- User B (di tablet, sedang lihat profile User A)
- Apakah User B auto-update?

**Kalau enable real-time** (Supabase WebSocket), **YES!**

```
USER A (Smartphone):
    Update profile:
    name: "Budi Santoso" → "Budi Santoso Updated"
    ↓
    UserRepository.upsertUser()
    ↓
    HTTPS POST to Supabase
    ↓
    Supabase update database
    ↓
    Supabase broadcast: "Eh, table 'users' berubah!"
    ↓
        ↓ (WebSocket connection)
        ↓
USER B (Tablet):
    Receive real-time notification
    ↓
    "Eh, ada update di user 'uuid-abc123'!"
    ↓
    Auto-refresh UI
    ↓
    Display profile baru User A instantly ✨
```

### Database Schema (Supabase)

Di Supabase, ada 1 table: `users`

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  -- ^ User ID dari Supabase Auth (auto-generated)

  email TEXT UNIQUE NOT NULL,
  -- ^ Email login (harus unik)

  full_name TEXT,
  -- ^ Nama lengkap user (optional)

  avatar_url TEXT,
  -- ^ URL foto profil (optional)

  created_at TIMESTAMP,
  -- ^ Kapan user dibuat

  updated_at TIMESTAMP
  -- ^ Kapan terakhir update
);
```

**Visual:**

```
┌────────────────────────────────────────────────────────┐
│ TABLE: users                                           │
├───────┬──────────────────┬──────────┬────────────┬─────┤
│ id    │ email            │ full_name│ created_at │ ...│
├───────┼──────────────────┼──────────┼────────────┼─────┤
│ uuid1 │ budi@laundry.com │ Budi S.  │ 2025-11-17│ ... │
│ uuid2 │ ali@laundry.com  │ Ali T.   │ 2025-11-16│ ... │
│ uuid3 │ dini@laundry.com │ Dini P.  │ 2025-11-15│ ... │
└───────┴──────────────────┴──────────┴────────────┴─────┘
```

### Row Level Security (RLS) - Keamanan

**Ini PENTING!** Tanpa RLS, User A bisa liat data User B. **Bahaya!**

Jadi kita set RLS policy:

```sql
-- Policy 1: User hanya bisa baca data mereka sendiri
CREATE POLICY "Users can read own profile"
ON users FOR SELECT
USING (auth.uid() = id);

-- Translation:
-- "Ketika user SELECT dari table 'users',
--  hanya return rows yang id-nya sama dengan auth.uid() (ID mereka sendiri)"
```

**Contoh:**

```
USER A (id = uuid-aaa):
    Query: SELECT * FROM users
    ↓
    Supabase apply RLS:
    "auth.uid() = uuid-aaa"
    "Rows yang match: uuid-aaa"
    ↓
    Return hanya data User A ✅

USER B (id = uuid-bbb):
    Same query: SELECT * FROM users
    ↓
    Supabase apply RLS:
    "auth.uid() = uuid-bbb"
    "Rows yang match: uuid-bbb"
    ↓
    Return hanya data User B ✅

ATTACKER (gak punya account):
    Try query: SELECT * FROM users
    ↓
    Supabase: "Who are you? Gak ada auth.uid()"
    ↓
    Return: 401 Unauthorized ❌
```

### Lokasi Fisik di File

Ada beberapa file yang handle Supabase:

**1. Auth Service**

```
lib/shared/services/auth_service.dart
```

Handle: signUp, signIn, signOut, getCurrentUser, isLoggedIn

**2. Database Service**

```
lib/shared/services/supabase_service.dart
```

Handle: Initialize Supabase, connect ke database

**3. User Model**

```
lib/data/models/user_model.dart
```

Handle: Data structure (dari Supabase response ke Dart object)

**4. User Repository**

```
lib/data/repositories/user_repository.dart
```

Handle: CRUD operations (Create, Read, Update, Delete)

**5. Auth Controller**

```
lib/modules/auth/auth_controller.dart
```

Handle: State management untuk auth flow

**6. Login View**

```
lib/modules/auth/login_view.dart
```

Handle: UI untuk login

**7. Signup View**

```
lib/modules/auth/signup_view.dart
```

Handle: UI untuk signup

**8. Account View**

```
lib/modules/account/account_view.dart
```

Handle: UI untuk lihat profile + logout

### Dimana Tampilannya?

Ada di 3 tempat:

**A. LOGIN PAGE**

```
/login route
    ↓
┌─────────────────────────────────┐
│  SHINING CLEAN                  │
│                                 │
│  Email:    [_______________]    │
│  Password: [_______________]    │
│                                 │
│  [    LOGIN    ]                │
│                                 │
│  Belum punya akun? Daftar       │
└─────────────────────────────────┘
```

**B. SIGNUP PAGE**

```
/signup route
    ↓
┌─────────────────────────────────┐
│  SHINING CLEAN                  │
│                                 │
│  Nama:     [_______________]    │
│  Email:    [_______________]    │
│  Password: [_______________]    │
│                                 │
│  [    DAFTAR    ]               │
│                                 │
│  Sudah punya akun? Login        │
└─────────────────────────────────┘
```

**C. ACCOUNT PAGE**

```
/account route
    ↓
┌─────────────────────────────────┐
│       PROFIL                    │
│       [   B   ] (avatar)        │
│       Budi Santoso              │
│       budi@laundry.com          │
│                                 │
│  ┌───────────────────────────┐  │
│  │ ID: uuid-abc123           │  │
│  │ Nama: Budi Santoso        │  │
│  │ Email: budi@laundry.com   │  │
│  │ Registered: Nov 17, 2025  │  │
│  └───────────────────────────┘  │
│                                 │
│  [    LOGOUT    ]               │
└─────────────────────────────────┘
```

**D. SETTINGS PAGE (Supabase section)**

```
Settings Page
    ↓
☁️ Cloud (Supabase Auth & Database)
    ↓
┌─────────────────────────────────┐
│ [Check Auth]  [Fetch Data]      │
│                                 │
│ Status: Logged in as            │
│ budi@laundry.com                │
│                                 │
│ Found 3 users in database       │
└─────────────────────────────────┘
```

---

## **🎯 RINGKASAN SINGKAT**

### SharedPreferences (Post-it Note)

```
User: "Gue suka dark mode"
    ↓
ThemeService: "Oke, gue catat"
    ↓
SharedPreferences: "Catat di papan: isDarkMode = true"
    ↓
App close & reopen
    ↓
ThemeService: "Apa catatan?"
    ↓
SharedPreferences: "isDarkMode = true"
    ↓
App open dark mode ✅
```

### Hive (Almari Rumah)

```
User: "Gue mau simpan nama 'Budi Santoso'"
    ↓
User click: "Simpan ke Hive"
    ↓
LocalStorageService: "Oke, gue tulis ke almari"
    ↓
Hive: "Tulis ke laci 'nama_pemilik': 'Budi Santoso'"
    ↓
App close & reopen
    ↓
LocalStorageService: "Apa di almari?"
    ↓
Hive: "Ada laci 'nama_pemilik': 'Budi Santoso'"
    ↓
Display: "Budi Santoso" ✅
```

### Supabase (Kantor Pusat Bank)

```
User: "Gue mau signup"
    ↓
User input email & password
    ↓
User click: "Daftar"
    ↓
AuthService: "Kirim ke Supabase server"
    ↓
HTTPS request: POST /auth/v1/signup
    ↓
Supabase server: "Oke, create user & token"
    ↓
Response: { user: {...}, token: "jwt-xyz..." }
    ↓
App: "Oke, user logged in!"
    ↓
User buka app di device lain
    ↓
App check: "Sudah ada JWT token?"
    ↓
Pake JWT token untuk fetch data dari Supabase
    ↓
Data auto-sync antar device ✅
```

---

## **✅ KESIMPULAN**

Ada 3 sistem storage yang bekerja bareng:

1. **SharedPreferences** = Catatan simpel

   - Cepat, ringan, persisten
   - Buat: tema, preferensi boolean, values kecil

2. **Hive** = Almari lokal

   - Bisa simpan data kompleks, offline-first
   - Buat: cache, offline persistence, data lokal kompleks

3. **Supabase** = Server di cloud
   - Real-time sync, authentication, aman
   - Buat: user auth, shared data, backup

**Semuanya bekerja harmonis!** 🎉

Hope ini lebih jelas sekarang! Hubungi kalo masih ada yang gak ngerti. 😊
