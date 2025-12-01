# 🧺 Penjelasan Singkat - 3 Storage System

Yo! Gue jelasin dengan singkat tapi jelas. Gak bakal panjang-panjang!

---

## **1️⃣ SHARED PREFERENCES (Tema)**

### Apa itu?

Catatan sederhana di smartphone. Kalau user set dark mode, app inget preferensi itu.

### Cara kerja:

```
User toggle dark mode
    ↓
SharedPreferences simpan: isDarkMode = true
    ↓
App close
    ↓
App buka lagi
    ↓
SharedPreferences baca: isDarkMode = true
    ↓
Dark mode langsung aktif ✅
```

### Dimana?

- **File**: `lib/shared/services/theme_service.dart`
- **Lokasi UI**: Settings → Dark Mode toggle
- **Yang disimpan**: true/false (on/off)

### Keuntungan:

✅ Cepat  
✅ Persisten (inget selamanya)  
✅ Cocok buat setting simpel

---

## **2️⃣ HIVE (Data Lokal)**

### Apa itu?

Almari di smartphone. Bisa simpan data kompleks (object, list, nested stuff).

### Cara kerja:

```
User input nama & click "Simpan"
    ↓
Hive simpan ke almari: nama_pemilik = "Budi"
    ↓
App close completely
    ↓
App buka lagi
    ↓
Hive baca dari almari: "Budi"
    ↓
Display nama ✅
```

### Dimana?

- **File**: `lib/shared/services/local_storage_service.dart`
- **Lokasi UI**: Settings → Input text + "Simpan ke Hive"
- **Yang bisa disimpan**: String, int, bool, List, Map, nested objects

### Keuntungan:

✅ Bisa simpan data kompleks  
✅ Offline (gak butuh internet)  
✅ Persisten

### Contoh:

```dart
// Simpan
await LocalStorageService.write('nama', 'Budi');

// Baca
String nama = LocalStorageService.read<String>('nama');
// Output: "Budi"

// Hapus
await LocalStorageService.delete('nama');
```

---

## **3️⃣ SUPABASE (Cloud Auth + Database)**

### Apa itu?

Server di cloud. Handle authentication (login/signup) + menyimpan data di database. Data sync antar device.

### Cara kerja:

**Signup:**

```
User input nama, email, password
    ↓
Click "Daftar"
    ↓
Kirim ke Supabase server (HTTPS)
    ↓
Supabase: "Oke, create user di auth"
    ↓
Supabase: "Oke, create profile di database"
    ↓
Return JWT token (credentials)
    ↓
App simpan token + user data
    ↓
Redirect ke /home ✅
```

**Login:**

```
User input email & password
    ↓
Click "Login"
    ↓
Kirim ke Supabase (HTTPS)
    ↓
Supabase cek: Password cocok?
    ↓
Kalau cocok: Return JWT token
    ↓
App baca user profile dari database
    ↓
Redirect ke /home ✅
```

**Logout:**

```
User click "Logout"
    ↓
Invalidate JWT token
    ↓
Clear user data dari app
    ↓
Redirect ke /login ✅
```

### Dimana?

- **Auth file**: `lib/shared/services/auth_service.dart`
- **Database file**: `lib/shared/services/supabase_service.dart`
- **Model**: `lib/data/models/user_model.dart`
- **Repository**: `lib/data/repositories/user_repository.dart`
- **Controller**: `lib/modules/auth/auth_controller.dart`
- **UI**: Login, Signup, Account pages

### Database Schema:

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,        -- User ID
  email TEXT,                 -- Email login
  full_name TEXT,             -- Nama lengkap
  created_at TIMESTAMP        -- Kapan dibuat
);
```

### Keuntungan:

✅ Real-time sync antar device  
✅ Authentication built-in  
✅ Aman (RLS - cuma bisa akses data sendiri)  
✅ Cloud backup otomatis

---

## **🎯 TABEL PERBANDINGAN**

| Aspek                 | SharedPreferences     | Hive                       | Supabase                |
| --------------------- | --------------------- | -------------------------- | ----------------------- |
| **Untuk apa**         | Tema, preferensi      | Data lokal                 | Auth + cloud data       |
| **Offline**           | ✅                    | ✅                         | ❌ Perlu internet       |
| **Sync antar device** | ❌                    | ❌                         | ✅                      |
| **Tipe data**         | Simple (bool, string) | Complex (list, map)        | Database struktur       |
| **File**              | theme_service.dart    | local_storage_service.dart | auth + supabase_service |
| **UI**                | Settings toggle       | Settings input             | Login/Signup/Account    |

---

## **📍 FLOW APP SINGKAT**

```
APP START
    ↓
Initialize 3 services:
├─ SharedPreferences (load tema)
├─ Hive (buka almari)
└─ Supabase (connect server)
    ↓
Check: User sudah login?
    ├─ YES → Go to /home
    └─ NO → Go to /login
    ↓
USER MAIN PAGE:
├─ Home (view utama)
├─ Services (layanan)
├─ Profile (profil lokal)
└─ Settings (tes 3 storage)
    ↓
USER CLICK SETTINGS:
├─ 🎨 Dark Mode (SharedPreferences)
├─ 💾 Input text (Hive)
└─ ☁️ Check auth (Supabase)
```

---

## **💡 CONTOH KODE DARI PROGRAM LO**

### 1. SharedPreferences - Dark Mode

**File**: `lib/shared/services/theme_service.dart`

```dart
class ThemeService extends GetxService {
  final RxBool isDarkMode = false.obs;  // Observable (UI watch ini)
  static const String _key = 'isDarkMode';

  // Load tema saat app start
  Future<ThemeService> init() async {
    final prefs = await SharedPreferences.getInstance();
    isDarkMode.value = prefs.getBool(_key) ?? false;
    return this;
  }

  // Toggle dark/light mode
  Future<void> toggleTheme() async {
    final prefs = await SharedPreferences.getInstance();
    isDarkMode.value = !isDarkMode.value;  // Change in-memory
    await prefs.setBool(_key, isDarkMode.value);  // Save to disk
  }
}
```

**Usage di Settings:**

```dart
// Toggle saat user tap
await ThemeService().toggleTheme();

// Display tema sekarang
Obx(() => Text(themeService.isDarkMode.value ? 'Dark Mode' : 'Light Mode'))
```

---

### 2. Hive - Simpan Data Lokal

**File**: `lib/shared/services/local_storage_service.dart`

```dart
class LocalStorageService {
  static const String boxName = 'appBox';

  // Initialize saat app start
  static Future<void> init() async {
    await Hive.initFlutter();
    await Hive.openBox(boxName);  // Buka almari
  }

  // Simpan data
  static Future<void> write(String key, dynamic value) async {
    await box.put(key, value);  // Tulis ke laci
  }

  // Baca data
  static T? read<T>(String key) {
    return box.get(key) as T?;  // Ambil dari laci
  }

  // Hapus data
  static Future<void> delete(String key) async {
    await box.delete(key);  // Hapus laci
  }
}
```

**Usage di Settings:**

```dart
// Simpan
await LocalStorageService.write('nama_pemilik', 'Budi Santoso');

// Baca
String? nama = LocalStorageService.read<String>('nama_pemilik');
// Output: "Budi Santoso"

// Hapus
await LocalStorageService.delete('nama_pemilik');
```

---

### 3. Supabase - Authentication

**File**: `lib/modules/auth/auth_controller.dart`

```dart
class AuthController extends GetxController {
  final emailController = TextEditingController();
  final passwordController = TextEditingController();
  final nameController = TextEditingController();

  final isLoading = false.obs;
  final errorMessage = ''.obs;
  final currentUser = Rx<UserModel?>(null);

  // Check user saat app start
  @override
  void onInit() {
    super.onInit();
    _checkCurrentUser();
    _listenAuthChanges();
  }

  void _checkCurrentUser() {
    final user = AuthService.getCurrentUser();
    if (user != null) {
      _fetchUserProfile(user.id);  // Load profile dari DB
    }
  }

  // SIGNUP
  Future<void> signUp({
    required String email,
    required String password,
    required String fullName,
  }) async {
    isLoading.value = true;
    errorMessage.value = '';

    try {
      // 1. Auth signup ke Supabase
      final response = await AuthService.signUp(
        email: email,
        password: password,
        fullName: fullName,
      );

      if (response.user != null) {
        // 2. Create profile di database
        final newUser = UserModel(
          id: response.user!.id,
          email: email,
          fullName: fullName,
        );
        await UserRepository.upsertUser(newUser);

        // 3. Update state
        currentUser.value = newUser;
        // 4. Go to home
        Get.offNamed('/home');
      }
    } catch (e) {
      errorMessage.value = 'Sign up gagal: ${e.toString()}';
    } finally {
      isLoading.value = false;
    }
  }

  // LOGIN
  Future<void> signIn({
    required String email,
    required String password,
  }) async {
    isLoading.value = true;
    errorMessage.value = '';

    try {
      // 1. Auth signin ke Supabase
      final response = await AuthService.signIn(
        email: email,
        password: password,
      );

      if (response.user != null) {
        // 2. Fetch profile dari database
        await _fetchUserProfile(response.user!.id);
        // 3. Go to home
        Get.offNamed('/home');
      }
    } catch (e) {
      errorMessage.value = 'Sign in gagal: ${e.toString()}';
    } finally {
      isLoading.value = false;
    }
  }

  // LOGOUT
  Future<void> signOut() async {
    isLoading.value = true;
    try {
      // 1. Invalidate session di Supabase
      await AuthService.signOut();
      // 2. Clear state
      currentUser.value = null;
      emailController.clear();
      passwordController.clear();
      // 3. Go to login
      Get.offNamed('/login');
    } catch (e) {
      errorMessage.value = 'Sign out gagal: ${e.toString()}';
    } finally {
      isLoading.value = false;
    }
  }

  // Fetch user profile
  Future<void> _fetchUserProfile(String userId) async {
    final user = await UserRepository.fetchUserById(userId);
    currentUser.value = user;
  }
}
```

**Usage di Login Page:**

```dart
// Button Login
ElevatedButton(
  onPressed: () {
    authController.signIn(
      email: authController.emailController.text,
      password: authController.passwordController.text,
    );
  },
  child: Obx(() => authController.isLoading.value
    ? CircularProgressIndicator()
    : Text('Login')),
)

// Display error
Obx(() => authController.errorMessage.value.isNotEmpty
  ? Text(authController.errorMessage.value, style: TextStyle(color: Colors.red))
  : SizedBox())

// Display user di Account page
Obx(() => authController.currentUser.value != null
  ? Text('Welcome, ${authController.currentUser.value!.fullName}')
  : Text('Not logged in'))
```

---

## **🔐 Security (RLS)**

Supabase pakai RLS (Row Level Security). Artinya:

- User A cuma bisa liat data User A
- User B cuma bisa liat data User B
- Hacker gak bisa liat data apa-apa

```sql
-- Policy:
CREATE POLICY "Users see own data"
ON users FOR SELECT USING (auth.uid() = id);

-- Artinya: "User cuma bisa SELECT data yang id-nya sama dengan ID mereka"
```

---

## **✅ CHECKLIST SETUP**

Buat run app:

- [ ] `flutter pub get` - Download packages
- [ ] Setup `.env` file dengan Supabase credentials
- [ ] Setup `users` table di Supabase
- [ ] Setup RLS policies di Supabase
- [ ] `flutter run` - Run app

---

## **⚡ QUICK START**

```powershell
# 1. Jalankan app
flutter run

# 2. App akan buka di /login

# 3. Click "Daftar" untuk signup

# 4. Input data & click "Daftar"
# → App create user di Supabase
# → Redirect ke /home

# 5. Coba Settings:
# → Toggle dark mode (SharedPreferences)
# → Input text & save (Hive)
# → Check auth status (Supabase)

# 6. Click account icon → View profile
# → Click logout → Back to login
```

---

**That's it! 3 storage system selesai! 🎉**

Kalau ada yang gak ngerti, tanya aja!
