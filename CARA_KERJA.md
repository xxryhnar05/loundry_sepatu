# 🧺 Cara Kerja Storage di Loundry Sepatu - Versi Santai

Halo! 👋 Jadi di aplikasi laundry ini kita punya 3 sistem penyimpanan data. Gampang kok, gak ribet. Mari kita bahas satu-satu.

---

## **1️⃣ SHARED PREFERENCES - Tema Gelap/Terang (The Simple One)**

### 🤔 Apa itu SharedPreferences?

Bayangin SharedPreferences itu kayak **post-it note di smartphone mu**. Kecil, sederhana,
cuma buat nyimpen info-info penting yang gak berubah-ubah. Pas banget buat tema dark/light mode!

### 🎯 Cara Kerjanya (Step by Step)

```
USER PERTAMA KALI BUKA APP
    ↓
App check: "Hey, pernah buka app ini sebelumnya gak?"
    ↓
SharedPreferences cek post-it note: "Ada data 'isDarkMode' gak?"
    ↓
Kalau ada → Pakai tema yang disimpan
Kalau gak ada → Pakai tema default (Light Mode)
    ↓
USER TOGGLE DARK MODE (on/off)
    ↓
ThemeService catat di post-it: "isDarkMode = true"
    ↓
App berubah jadi dark mode
    ↓
USER CLOSE & REOPEN APP
    ↓
SharedPreferences baca post-it: "Oh, itu user suka dark mode ya?"
    ↓
✅ App auto-open dengan dark mode (sesuai preferensi sebelumnya)
```

### 💡 Real-World Analogy

Bayangkan lo punya **lemari kecil di rumah** (SharedPreferences):

- **Dalam lemari itu**: Post-it dengan tulisan "Dark Mode? YES"
- **Kapan dicek**: Setiap kali lo buka pintu rumah
- **Kapan diupdate**: Kalau lo toggle switch dark mode
- **Bertahan berapa lama**: Sampai lo uninstall app (hapus rumahnya)

### 📱 Lokasi di App

```
Settings Page
    ↓
🎨 Theme Persistence Section
    ↓
Toggle "Dark Mode"
    ↓
    ├─ ON  → isDarkMode = true  → Simpan ke SharedPreferences
    └─ OFF → isDarkMode = false → Simpan ke SharedPreferences
```

### 🔧 File yang Handle Ini

`lib/shared/services/theme_service.dart`

```dart
// Begini caranya:
class ThemeService {
  // isDarkMode ini observable (bisa di-observe di UI)
  final RxBool isDarkMode = false.obs;

  // Waktu app start: load dari SharedPreferences
  Future<void> init() async {
    final prefs = await SharedPreferences.getInstance();
    bool saved = prefs.getBool('isDarkMode') ?? false;
    isDarkMode.value = saved;  // Set ke UI
  }

  // Waktu user toggle: update SharedPreferences
  Future<void> toggleTheme() async {
    final prefs = await SharedPreferences.getInstance();
    isDarkMode.value = !isDarkMode.value;
    await prefs.setBool('isDarkMode', isDarkMode.value);  // Simpan!
  }
}
```

### 🎬 Real Demo Flow

```
[User di Settings Page]
    ↓
[UI shows] "Dark Mode: OFF" (toggle dalam posisi OFF)
    ↓
[User swipe toggle ke ON]
    ↓
ThemeService.toggleTheme() dipanggil:
    1. isDarkMode.value = true (update UI state)
    2. prefs.setBool('isDarkMode', true) (simpan ke disk)
    ↓
[UI instantly change ke dark mode] ✨
    ↓
[User close app sepenuhnya]
    ↓
[User buka app lagi]
    ↓
main.dart jalankan ThemeService.init()
    ↓
ThemeService baca dari SharedPreferences: "isDarkMode = true"
    ↓
[App open dengan dark mode langsung] 🌙
```

### ✨ Keuntungan SharedPreferences

✅ **Super cepat** - Cuma baca/tulis satu value  
✅ **Ringan** - Gak perlu database berat  
✅ **Persisten** - Data survive sampai app uninstall  
✅ **Gampang digunakan** - Cuma key-value (seperti HashMap)

---

## **2️⃣ HIVE - Penyimpanan Data Lokal (The Cool One)**

### 🤔 Apa itu Hive?

Kalau SharedPreferences itu post-it note, Hive itu **almari yang bisa nyimpen banyak barang** dengan kategori-kategorinya. Bisa nyimpen data kompleks, nested objects, arrays, semuanya!

Hive itu **database mini** yang ada di smartphone mu. Cepat, efisien, gak perlu internet.

### 🎯 Cara Kerjanya (Step by Step)

```
APP START
    ↓
LocalStorageService.init() dipanggil:
    1. Hive.initFlutter() → Initialize Hive
    2. Hive.openBox('appBox') → Buka "almari" bernama 'appBox'
    ↓
✅ Almari sudah siap dipakai!
    ↓
USER SIMPAN DATA (misalnya: profil user, order history, cache data)
    ↓
LocalStorageService.write('user_profile', {
    'name': 'Budi',
    'email': 'budi@laundry.com',
    'phone': '081234567890'
})
    ↓
Hive nulis data ke almari 'appBox' dengan key 'user_profile'
    ↓
Data tersimpan di **device storage** (tidak ada cloud, offline-first)
    ↓
APP CLOSE COMPLETELY
    ↓
USER BUKA APP LAGI
    ↓
LocalStorageService.read<Map>('user_profile')
    ↓
✅ Hive ambil data dari almari → Langsung pakai!
```

### 💡 Real-World Analogy

Bayangkan lo punya **almari besar di rumah** (Hive Box):

```
┌─────────────────────────────────┐
│      ALMARI HIVE ('appBox')     │
├─────────────────────────────────┤
│                                 │
│  🏷️ 'user_profile'              │
│  └─ { name: Budi, email: ... }  │
│                                 │
│  🏷️ 'orders'                    │
│  └─ [ {id:1}, {id:2}, ... ]     │
│                                 │
│  🏷️ 'cache_data'                │
│  └─ { products: [...], ... }    │
│                                 │
│  🏷️ 'settings'                  │
│  └─ { notif: true, ... }        │
│                                 │
└─────────────────────────────────┘
```

Setiap label adalah **key**, isinya adalah **value** (bisa kompleks).

### 📱 Lokasi di App

```
Settings Page
    ↓
💾 Local Storage (Hive) Section
    ↓
┌─────────────────────────┐
│ Input: [     TextField     ]   │
│ Button: [Simpan ke Hive]       │
│                               │
│ Status: Data saved!           │
│ Display: "Budi Santoso"       │
└─────────────────────────┘
```

### 🔧 File yang Handle Ini

`lib/shared/services/local_storage_service.dart`

```dart
// Begini caranya:
class LocalStorageService {
  static const String boxName = 'appBox';
  static Box<dynamic> get box => Hive.box(boxName);

  // Initialize (cuma sekali, pas app start)
  static Future<void> init() async {
    await Hive.initFlutter();
    await Hive.openBox(boxName);  // Buka almari!
  }

  // Simpan data (apa aja bisa!)
  static Future<void> write(String key, dynamic value) async {
    await box.put(key, value);  // key = label, value = barangnya
  }

  // Ambil data
  static T? read<T>(String key) {
    return box.get(key) as T?;
  }

  // Hapus data
  static Future<void> delete(String key) async {
    await box.delete(key);
  }
}
```

### 🎬 Real Demo Flow - Simpan & Baca Data

```
[User di Settings Page → Hive Section]
    ↓
[User ketik di TextField: "Budi Santoso"]
    ↓
[User tap tombol: "Simpan ke Hive"]
    ↓
LocalStorageService.write('nama_pemilik', 'Budi Santoso')
    ↓
Hive buka almari 'appBox':
    box.put('nama_pemilik', 'Budi Santoso')
    ↓
💾 Data ditulis ke device storage (gak perlu internet!)
    ↓
[UI update] Status: "✅ Data saved!"
[UI display] "Budi Santoso"
    ↓
[User close app sepenuhnya]
    ↓
[User buka app lagi]
    ↓
main.dart call LocalStorageService.init()
    ↓
Settings Page rebuild
    ↓
LocalStorageService.read<String>('nama_pemilik')
    ↓
Hive ambil dari almari:
    box.get('nama_pemilik') → "Budi Santoso"
    ↓
[UI display] "Budi Santoso" (data masih ada!) 🎉
```

### 💾 Tipe Data yang Bisa Disimpan

```dart
// String
await LocalStorageService.write('username', 'budi');

// Number
await LocalStorageService.write('order_count', 5);

// Boolean
await LocalStorageService.write('notifications', true);

// List
await LocalStorageService.write('orders', [
  {'id': 1, 'status': 'done'},
  {'id': 2, 'status': 'pending'},
]);

// Map/Object
await LocalStorageService.write('user', {
  'name': 'Budi',
  'email': 'budi@laundry.com',
  'phone': '081234567890',
});

// Nested (kompleks sekali)
await LocalStorageService.write('profile', {
  'user': {'name': 'Budi', 'age': 25},
  'orders': [
    {'id': 1, 'items': ['baju', 'celana']},
    {'id': 2, 'items': ['sepatu']},
  ],
  'settings': {'notif': true, 'dark_mode': false},
});
```

### ✨ Keuntungan Hive

✅ **Bisa simpan data kompleks** - Objects, arrays, nested stuff  
✅ **Offline-first** - Gak perlu internet  
✅ **Cepat** - Database embedded di app  
✅ **Reliable** - Data persisten di device  
✅ **Gampang** - API mirip HashMap

### ⚠️ Kekurangan Hive

❌ **Data hanya lokal** - Gak sync antar device  
❌ **Hilang kalau uninstall** - Gak ada backup  
❌ **Gak scalable** - Buat data besar-besaran gak cocok

---

## **3️⃣ SUPABASE - Cloud Auth & Database (The Powerful One)**

### 🤔 Apa itu Supabase?

Kalau SharedPreferences itu post-it dan Hive itu almari rumah, Supabase itu **gudang besar di awan** (cloud). Bisa diakses dari mana aja, dari device apa aja, synchronous, dan real-time!

Supabase itu **backend as a service** yang pake Postgres database + Auth system. Basically: **server yang jalan di cloud, lo gak perlu setup sendiri.**

### 🎯 Cara Kerjanya (3 Parts: Auth, Database, Sync)

#### **PART A: Authentication (Login/Signup)**

```
USER BUKA APP
    ↓
App check: "Sudah login gak?"
    ↓
AuthService.isLoggedIn() check Supabase:
    - Ada session? Ada JWT token? Ada user data?
    ↓
Kalau ada → Load user profile & redirect ke /home
Kalau gak ada → Redirect ke /login
    ↓
[LOGIN PAGE]
    ↓
User input email + password, tap Login
    ↓
AuthController.signIn() dipanggil:
    1. AuthService.signIn(email, password)
    2. Kirim ke Supabase Auth server:
       POST /auth/v1/token
       body: { email, password }
    ↓
Supabase server check:
    - Email ada di database?
    - Password benar?
    ↓
Kalau benar:
    - Generate JWT token
    - Return: { access_token, user_id, ... }
    ↓
App simpan JWT di memory (untuk request berikutnya)
    ↓
App ambil user profile dari database:
    SELECT * FROM users WHERE id = user_id
    ↓
✅ User logged in! Redirect ke /home
    ↓
[HOME PAGE]
    ↓
App bisa akses protected resources dengan JWT
    ↓
[USER LOGOUT]
    ↓
AuthService.signOut() dipanggil:
    1. Hapus JWT token
    2. Clear currentUser state
    3. Redirect ke /login
```

#### **PART B: Database Operations (CRUD)**

```
App punya user yang sudah login
    ↓
UserRepository.fetchUserById(user_id) dipanggil:
    1. Kirim query ke Supabase:
       SELECT * FROM users WHERE id = user_id
    ↓
Supabase check RLS (Row Level Security):
    - User ini punya akses ke data ini?
    ↓
Kalau boleh → Return data
Kalau gak boleh → Return error 403 Forbidden
    ↓
✅ App dapat user profile
    ↓
[USER UPDATE PROFILE]
    ↓
UserRepository.upsertUser(user) dipanggil:
    1. Kirim data ke Supabase:
       INSERT OR UPDATE users SET { name, email, ... }
    ↓
Supabase simpan ke database
    ↓
✅ Profile updated!
    ↓
[USER LAIN] (juga login)
    ↓
App auto-sync: "Eh, ada perubahan data dari Supabase!"
    ↓
Real-time update (jika enabled)
```

#### **PART C: Synchronization (The Magic)**

```
DEVICE 1 (User A):
    app/data/user_profile → name: "Budi"
    ↓
[Update profile name ke "Budi Santoso"]
    ↓
POST /users/{id}
    body: { full_name: "Budi Santoso" }
    ↓
Supabase database update
    ↓
    ↓ [Real-time event broadcast]
    ↓
DEVICE 2 (User B - kalau kelihatan data User A):
    [Receive real-time update notification]
    ↓
    Auto-refresh UI
    ↓
    Display: name: "Budi Santoso" (updated!) ✨
```

### 💡 Real-World Analogy

Bayangkan Supabase itu **sebuah toko laundry pusat**:

```
┌──────────────────────────────────────────┐
│      SUPABASE (Cloud - Server)           │
├──────────────────────────────────────────┤
│                                          │
│  🔐 Authentication System (Pintu Masuk)  │
│  - Verify siapa yang login               │
│  - Issue JWT token (kartu member)        │
│  - Manage session                        │
│                                          │
│  💾 PostgreSQL Database (Gudang Data)    │
│  ┌──────────────────────────────────┐   │
│  │ TABLE: users                     │   │
│  │ ├─ id: UUID (user identifier)   │   │
│  │ ├─ email: string                │   │
│  │ ├─ full_name: string            │   │
│  │ ├─ created_at: timestamp        │   │
│  │ └─ ...                          │   │
│  │                                 │   │
│  │ TABLE: orders                    │   │
│  │ ├─ id: UUID                     │   │
│  │ ├─ user_id: (reference ke users)│   │
│  │ ├─ status: string               │   │
│  │ └─ ...                          │   │
│  └──────────────────────────────────┘   │
│                                          │
│  🔒 Row Level Security (RLS)             │
│  - User A cuma lihat data User A         │
│  - User B cuma lihat data User B         │
│                                          │
│  🌐 Real-time Sync (WebSocket)           │
│  - Live update ketika data berubah       │
│  - Notify semua connected clients        │
│                                          │
└──────────────────────────────────────────┘
         ⬆️ HTTPS/WebSocket ⬇️
    [Smartphone 1]     [Smartphone 2]
    [Web Browser]      [Desktop App]
```

### 📱 Lokasi di App

```
[LOGIN PAGE] lib/modules/auth/login_view.dart
    ↓
User input email + password
    ↓
AuthService.signIn() → Supabase Auth

[SIGNUP PAGE] lib/modules/auth/signup_view.dart
    ↓
User input name + email + password
    ↓
AuthService.signUp() → Supabase Auth
UserRepository.upsertUser() → Create profile di DB

[ACCOUNT PAGE] lib/modules/account/account_view.dart
    ↓
Display user profile dari AuthController.currentUser
    ↓
Click Logout
    ↓
AuthService.signOut() → Clear session

[SETTINGS PAGE] lib/modules/settings/settings_view.dart
    ↓
☁️ Cloud (Supabase) Section
    ├─ "Check Auth" button
    │   └─ AuthService.getCurrentUser() → show login status
    └─ "Fetch Data" button
        └─ UserRepository.fetchTable('users') → show count
```

### 🔧 File-File yang Handle Ini

**A. Authentication Service**

```
lib/shared/services/auth_service.dart
```

```dart
class AuthService {
  // Sign Up
  static Future<dynamic> signUp(email, password, fullName) async {
    // 1. Kirim ke Supabase Auth
    final response = await client.auth.signUp(
      email: email,
      password: password,
    );
    // 2. Response: { user: {...}, session: {...} }
    return response;
  }

  // Sign In
  static Future<dynamic> signIn(email, password) async {
    // 1. Kirim ke Supabase Auth
    final response = await client.auth.signInWithPassword(
      email: email,
      password: password,
    );
    // 2. Response: { user: {...}, session: {...} }
    return response;
  }

  // Sign Out
  static Future<void> signOut() async {
    await client.auth.signOut();
  }

  // Get Current User
  static dynamic getCurrentUser() {
    return client.auth.currentUser;
  }

  // Check Logged In
  static bool isLoggedIn() {
    return client.auth.currentUser != null;
  }

  // Listen Auth Changes (Real-time)
  static Stream authStateChanges() {
    return client.auth.onAuthStateChange;
  }
}
```

**B. Database Service**

```
lib/shared/services/supabase_service.dart
```

```dart
class SupabaseService {
  static late SupabaseClient client;

  // Initialize Supabase
  static Future<void> init({
    required String url,
    required String anonKey,
  }) async {
    client = SupabaseClient(url, anonKey);
  }

  // Generic Fetch (ambil data dari table)
  static Future<List<dynamic>> fetchTable(String table) async {
    try {
      final response = await client
          .from(table)
          .select('*');
      return response ?? [];
    } catch (e) {
      print('Error fetching $table: $e');
      return [];
    }
  }
}
```

**C. Repository (CRUD Layer)**

```
lib/data/repositories/user_repository.dart
```

```dart
class UserRepository {
  static const String _table = 'users';

  // Get by ID
  static Future<UserModel?> fetchUserById(String userId) async {
    try {
      final response = await SupabaseService.client
          .from(_table)
          .select('*')
          .eq('id', userId)
          .single();
      return UserModel.fromMap(response);
    } catch (e) {
      print('Error fetching user: $e');
      return null;
    }
  }

  // Get All
  static Future<List<UserModel>> fetchAllUsers() async {
    try {
      final response = await SupabaseService.client
          .from(_table)
          .select('*');
      return (response as List)
          .map((e) => UserModel.fromMap(e))
          .toList();
    } catch (e) {
      print('Error fetching users: $e');
      return [];
    }
  }

  // Create/Update (Upsert)
  static Future<bool> upsertUser(UserModel user) async {
    try {
      await SupabaseService.client
          .from(_table)
          .upsert(user.toMap());
      return true;
    } catch (e) {
      print('Error upserting user: $e');
      return false;
    }
  }

  // Delete
  static Future<bool> deleteUser(String userId) async {
    try {
      await SupabaseService.client
          .from(_table)
          .delete()
          .eq('id', userId);
      return true;
    } catch (e) {
      print('Error deleting user: $e');
      return false;
    }
  }
}
```

**D. Data Model**

```
lib/data/models/user_model.dart
```

```dart
class UserModel {
  final String id;
  final String email;
  final String? fullName;
  final String? avatarUrl;
  final DateTime? createdAt;
  final DateTime? updatedAt;

  UserModel({
    required this.id,
    required this.email,
    this.fullName,
    this.avatarUrl,
    this.createdAt,
    this.updatedAt,
  });

  // Dari Supabase response ke UserModel
  factory UserModel.fromMap(Map<String, dynamic> map) {
    return UserModel(
      id: map['id'] ?? '',
      email: map['email'] ?? '',
      fullName: map['full_name'],
      avatarUrl: map['avatar_url'],
      createdAt: DateTime.parse(map['created_at'] ?? ''),
      updatedAt: DateTime.parse(map['updated_at'] ?? ''),
    );
  }

  // Dari UserModel ke Map (buat kirim ke Supabase)
  Map<String, dynamic> toMap() {
    return {
      'id': id,
      'email': email,
      'full_name': fullName,
      'avatar_url': avatarUrl,
      'updated_at': updatedAt?.toIso8601String(),
    };
  }
}
```

**E. Controller (State Management)**

```
lib/modules/auth/auth_controller.dart
```

```dart
class AuthController extends GetxController {
  final isLoading = false.obs;
  final errorMessage = ''.obs;
  final currentUser = Rx<UserModel?>(null);

  // Form Controllers
  late TextEditingController emailController;
  late TextEditingController passwordController;
  late TextEditingController nameController;

  @override
  void onInit() {
    super.onInit();
    _initializeControllers();
    _checkCurrentUser();
    _listenAuthChanges();
  }

  // Sign Up
  Future<void> signUp({
    required String email,
    required String password,
    required String fullName,
  }) async {
    try {
      isLoading.value = true;
      errorMessage.value = '';

      // 1. Sign up di Supabase Auth
      await AuthService.signUp(email, password, fullName);

      // 2. Get user ID dari Supabase Auth
      final user = AuthService.getCurrentUser();
      if (user == null) throw Exception('User creation failed');

      // 3. Create user profile di database
      final userModel = UserModel(
        id: user.id,
        email: email,
        fullName: fullName,
      );
      await UserRepository.upsertUser(userModel);

      // 4. Update state
      currentUser.value = userModel;

      // 5. Redirect ke home
      Get.offNamed('/home');
    } catch (e) {
      errorMessage.value = 'Sign up failed: ${e.toString()}';
    } finally {
      isLoading.value = false;
    }
  }

  // Sign In
  Future<void> signIn({
    required String email,
    required String password,
  }) async {
    try {
      isLoading.value = true;
      errorMessage.value = '';

      // 1. Sign in di Supabase Auth
      await AuthService.signIn(email, password);

      // 2. Ambil user profile dari database
      final user = AuthService.getCurrentUser();
      final userModel = await UserRepository.fetchUserById(user.id);

      // 3. Update state
      currentUser.value = userModel;

      // 4. Redirect ke home
      Get.offNamed('/home');
    } catch (e) {
      errorMessage.value = 'Sign in failed: ${e.toString()}';
    } finally {
      isLoading.value = false;
    }
  }

  // Sign Out
  Future<void> signOut() async {
    try {
      isLoading.value = true;
      await AuthService.signOut();
      currentUser.value = null;
      Get.offNamed('/login');
    } catch (e) {
      errorMessage.value = 'Sign out failed: ${e.toString()}';
    } finally {
      isLoading.value = false;
    }
  }
}
```

### 🎬 Real Demo Flow - Complete Signup to Home

```
[User open app untuk pertama kali]
    ↓
main.dart:
    1. Load .env file → ambil SUPABASE_URL & SUPABASE_ANON_KEY
    2. SupabaseService.init(url, anonKey)
    3. Initialize authentication
    ↓
App check: AuthService.isLoggedIn()? NO
    ↓
[Redirect ke /login]
    ↓
[User di Login Page → click "Belum punya akun? Daftar"]
    ↓
[Redirect ke /signup]
    ↓
[User input: Name, Email, Password]
    ↓
[User tap "Daftar"]
    ↓
AuthController.signUp(name, email, password):

    Step 1: AuthService.signUp(email, password)
    └─ HTTPS POST ke Supabase: /auth/v1/signup
    └─ Body: { email: "budi@laundry.com", password: "123456" }
    └─ Supabase response: { user: { id: "uuid-xxx", email: ... }, ... }

    Step 2: Create user profile di database
    └─ UserRepository.upsertUser(UserModel)
    └─ HTTPS POST ke Supabase: /rest/v1/users
    └─ Body: { id: "uuid-xxx", email: "budi@laundry.com", full_name: "Budi Santoso" }
    └─ Database INSERT: users table

    Step 3: Update app state
    └─ currentUser.value = UserModel(...)
    └─ isLoading.value = false

    Step 4: Redirect
    └─ Get.offNamed('/home')
    ↓
✅ [User berhasil signup & login!]
    ↓
[Home Page]
    ↓
[User lihat nama di profile: "Budi Santoso"] (dari currentUser)
    ↓
[User navigate ke Account Page]
    ↓
[Account Page display]:
    - Avatar + Name: "Budi Santoso" (dari currentUser.value)
    - Email: "budi@laundry.com"
    - ID: "uuid-xxx"
    - Registered: "Nov 17, 2025"
    - Logout button
    ↓
[User tap Logout]
    ↓
AuthController.signOut():
    Step 1: AuthService.signOut()
    └─ Clear JWT token dari Supabase
    └─ HTTPS POST ke Supabase: /auth/v1/logout

    Step 2: Clear app state
    └─ currentUser.value = null
    └─ isLoading.value = false

    Step 3: Redirect
    └─ Get.offNamed('/login')
    ↓
[Login Page lagi] 🔄 (cycle dimulai lagi)
```

### 📊 Tabel Auth Status

```
┌──────────────────────────┬──────────────────┐
│ Condition                │ What Happens     │
├──────────────────────────┼──────────────────┤
│ First open app           │ → /login         │
│ User signup              │ → /home          │
│ User already logged in   │ → /home          │
│ User logout              │ → /login         │
│ Session expired          │ → /login (error) │
│ Password wrong           │ → Error message  │
└──────────────────────────┴──────────────────┘
```

### ☁️ Database Schema (Supabase)

Jadi kita punya 1 table: `users`

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,           -- User ID dari Supabase Auth
  email TEXT UNIQUE NOT NULL,    -- Email login
  full_name TEXT,                -- Nama lengkap user
  avatar_url TEXT,               -- URL foto profil (optional)
  created_at TIMESTAMP,          -- Kapan user dibuat
  updated_at TIMESTAMP           -- Kapan terakhir update
);
```

### 🔐 Row Level Security (RLS) - Keamanan

RLS memastikan user cuma bisa akses data mereka sendiri:

```sql
-- User A gak bisa liat data User B
-- User A cuma bisa liat data User A

CREATE POLICY "Users can read own profile"
ON users FOR SELECT USING (auth.uid() = id);
-- Translation:
-- "Ketika user SELECT dari table users,
--  hanya bisa ambil row yang id-nya sama dengan auth.uid() (id mereka sendiri)"

CREATE POLICY "Users can update own profile"
ON users FOR UPDATE USING (auth.uid() = id);
-- Translation:
-- "Ketika user UPDATE row di table users,
--  hanya bisa update row yang id-nya sama dengan id mereka sendiri"

CREATE POLICY "Users can insert their own profile"
ON users FOR INSERT WITH CHECK (auth.uid() = id);
-- Translation:
-- "Ketika user INSERT data,
--  harus id-nya sama dengan id mereka sendiri"
```

Jadi kalau user A (id = uuid-aaa) coba query:

```
SELECT * FROM users WHERE id = 'uuid-bbb'  (User B)
```

Supabase akan return: **403 Forbidden** ❌

Tapi kalau:

```
SELECT * FROM users WHERE id = 'uuid-aaa'  (Mereka sendiri)
```

Supabase akan return: **data mereka** ✅

### ✨ Keuntungan Supabase

✅ **Authentication built-in** - Gak perlu bikin sendiri  
✅ **Real-time database** - Live update antar device  
✅ **Aman dengan RLS** - User cuma bisa akses data mereka  
✅ **Scalable** - Terus bisa grow tanpa rework  
✅ **Sync across devices** - Buka app di 2 HP, data sync otomatis  
✅ **Cloud backup** - Data backup otomatis

### ⚠️ Kekurangan Supabase

❌ **Perlu internet** - Gak bisa offline sepenuhnya  
❌ **Billing** - Kalau pakai banyak ada biaya  
❌ **Dependency eksternal** - Kalau server down, app mati

---

## **🎯 QUICK COMPARISON - Kapan Pakai Apa**

```
┌─────────────────┬─────────────────────────────────────────────────┐
│ Fitur           │ Kapan Pakai?                                    │
├─────────────────┼─────────────────────────────────────────────────┤
│ SharedPrefs     │ • Tema (dark/light)                             │
│ (Post-it note)  │ • Preferensi user (bahasa, notifikasi, dll)     │
│                 │ • Flag sederhana (true/false)                   │
│                 │ • Token/session key (temporary)                 │
│                 │ • Banyak: gak perlu, cuma nilai sederhana       │
│                 │                                                 │
│ Hive            │ • Cache data (product list, order history)      │
│ (Almari rumah)  │ • Data kompleks yang sering dibaca              │
│                 │ • Offline persistence (kalau gak ada internet)  │
│                 │ • Data lokal yang tidak perlu sync antar device │
│                 │ • Database mini untuk kebutuhan sederhana        │
│                 │                                                 │
│ Supabase        │ • User authentication (login/signup/logout)     │
│ (Server cloud)  │ • Shared data (user profiles, orders, dll)      │
│                 │ • Data yang perlu real-time update              │
│                 │ • Multi-user collaboration                      │
│                 │ • Data yang perlu backup & scale                │
│                 │ • Requires: INTERNET                            │
└─────────────────┴─────────────────────────────────────────────────┘
```

---

## **🚀 COMPLETE WORKFLOW DIAGRAM**

```
┌─────────────────────────────────────────────────────────────────────┐
│ APP START                                                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  main.dart runs:                                                   │
│  ├─ dotenv.load() → Load .env file                                 │
│  ├─ LocalStorageService.init() → Open Hive 'appBox'               │
│  ├─ SupabaseService.init() → Connect ke cloud                     │
│  ├─ ThemeService.init() → Load theme dari SharedPreferences        │
│  └─ GetMaterialApp configured with routes & theme                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ CHECK LOGIN STATUS                                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  AuthController.onInit() runs:                                     │
│  ├─ Check: AuthService.isLoggedIn()?                               │
│  ├─ If YES → Fetch user profile from Supabase → Go to /home       │
│  └─ If NO → Go to /login                                           │
│                                                                     │
│  Real-time listener:                                               │
│  └─ AuthService.authStateChanges().listen() → Auto-update state   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ ROUTING DECISIONS                                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  If logged in:                                                     │
│  ├─ /home (main page with bottom nav)                              │
│  │  ├─ Home (app home)                                             │
│  │  ├─ Services (layanan laundry)                                  │
│  │  ├─ Profile (profil user lokal)                                 │
│  │  └─ Settings (pengaturan app)                                   │
│  │                                                                 │
│  ├─ /account (lihat profile detail + logout)                       │
│  │                                                                 │
│  └─ /settings (toggle theme, test Hive, test Supabase)            │
│                                                                     │
│  If NOT logged in:                                                 │
│  ├─ /login (input email + password)                                │
│  └─ /signup (input nama + email + password)                        │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────────┐
│ USER INTERACTIONS - 3 STORAGE SYSTEMS AT WORK                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1️⃣ SharedPreferences (Theme) - In Settings Page                   │
│     ├─ Toggle "Dark Mode" switch                                   │
│     ├─ ThemeService.toggleTheme()                                  │
│     ├─ App instantly switch to dark/light                          │
│     └─ Simpan di SharedPreferences key 'isDarkMode'               │
│                                                                     │
│  2️⃣ Hive Local Storage - In Settings Page                          │
│     ├─ Input text field                                            │
│     ├─ Click "Simpan ke Hive"                                      │
│     ├─ LocalStorageService.write('nama_pemilik', value)           │
│     ├─ Data simpan di almari Hive 'appBox'                        │
│     └─ Display text instantly updated                              │
│                                                                     │
│  3️⃣ Supabase (Auth + Database) - Multiple Pages                    │
│     ├─ /login page                                                 │
│     │  └─ AuthController.signIn() → Supabase Auth                  │
│     │                                                               │
│     ├─ /signup page                                                │
│     │  └─ AuthController.signUp() → Supabase Auth + Database      │
│     │                                                               │
│     ├─ /account page                                               │
│     │  ├─ Display currentUser (dari AuthController)               │
│     │  ├─ Data diambil dari Supabase users table                  │
│     │  └─ Click logout → Clear session                             │
│     │                                                               │
│     └─ /settings page (Cloud section)                              │
│        ├─ "Check Auth" → AuthService.getCurrentUser()              │
│        └─ "Fetch Data" → UserRepository.fetchAllUsers()            │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## **🎓 RINGKASAN SIMPEL**

### Bayangin gini:

```
🏠 RUMAH KAMU (Device)

1. 📝 Post-it di meja (SharedPreferences)
   → Untuk inget preferensi (dark mode? yes/no)

2. 📦 Almari besar di rumah (Hive)
   → Untuk nyimpen barang-barang (cache, settings, offline data)

3. 🏢 Kantor pusat di awan (Supabase)
   → Untuk sinkronisasi dengan semua cabang (multi-device sync)
   → Untuk authenticate (verifikasi siapa lo)
   → Untuk data yang perlu backup
```

### Analogi Lengkap:

```
SHARED PREFERENCES = Papan pengumuman di depan rumah
"Dark Mode: ON/OFF" - cuma itu aja

HIVE = Lemari/gudang pribadi di rumah
Bisa simpan barang-barang, buku, dokumen
Gak diketahui orang lain

SUPABASE = Bank/Kantor pusat di kota
Nyimpen uang penting (user auth)
Data sync ke semua cabang (devices)
Aman dengan security
```

---

## **✅ RINGKASAN FITUR**

| Fitur            | Lokasi       | Cara Pakai                | Persisten?                |
| ---------------- | ------------ | ------------------------- | ------------------------- |
| **Theme Toggle** | Settings     | Klik switch               | ✅ SharedPreferences      |
| **Local Data**   | Settings     | Input + Save button       | ✅ Hive                   |
| **Auth**         | Login/Signup | Input + Sign In/Up button | ✅ Supabase + JWT         |
| **Profile**      | Account      | View data                 | ✅ Supabase               |
| **Logout**       | Account      | Click button              | ✅ Clear Supabase session |

---

**Yang paling penting:** 3 sistem ini bekerja **bersamaan**, bukan kompetisi! 🎉

Terima kasih sudah baca. Sekarang lo paham gimana data flow di aplikasi ini! 💪
