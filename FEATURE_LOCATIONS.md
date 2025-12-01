# 📍 LOKASI SEMUA FITUR - COMPLETE MAP

## **1️⃣ SHARED PREFERENCES (Theme Dark/Light Mode)**

### **📁 File Location**

```
lib/shared/services/theme_service.dart
```

### **🔧 Fungsi**

- Menyimpan pilihan tema user (dark/light) ke SharedPreferences
- Otomatis load tema saat app start
- Toggle theme dengan 1 baris code

### **💻 Cara Menggunakan**

#### **A. Di UI Widget (untuk Toggle Tema)**

```dart
// Sudah ada contoh di: lib/shared/widgets/theme_toggle.dart
import 'package:get/get.dart';
import 'lib/shared/services/theme_service.dart';

// Di dalam build():
final ThemeService themeService = Get.find();

Obx(() {
  return SwitchListTile(
    title: const Text('Dark Mode'),
    value: themeService.isDarkMode.value,
    onChanged: (_) async => await themeService.toggleTheme(),
  );
});
```

#### **B. Dari Mana Saja di App**

```dart
// Get service
final ThemeService themeService = Get.find();

// Check current theme
bool isDark = themeService.isDarkMode.value;

// Toggle theme
await themeService.toggleTheme();
```

### **📍 Tampilan di Settings Page**

- Path: `lib/modules/settings/settings_view.dart`
- Section: "🎨 Theme Persistence (SharedPreferences)"
- UI: Toggle switch untuk dark/light mode

### **🎯 Data Structure**

```dart
class ThemeService extends GetxService {
  final RxBool isDarkMode = false.obs;  // Observable boolean
  static const String _key = 'isDarkMode';  // SharedPreferences key
}
```

### **💾 Storage**

- **Type**: SharedPreferences (key-value local storage)
- **Key**: `'isDarkMode'`
- **Value**: `true` (dark) atau `false` (light)
- **Persistence**: Persisten di device sampai user clear app data

---

## **2️⃣ HIVE (Local NoSQL Database)**

### **📁 File Location**

```
lib/shared/services/local_storage_service.dart
```

### **🔧 Fungsi**

- NoSQL local database yang cepat
- Menyimpan data kompleks (objects, arrays, nested data)
- Cocok untuk cache offline data
- Auto-persisted di device

### **💻 Cara Menggunakan**

#### **A. Inisialisasi (sudah dilakukan di main.dart)**

```dart
// Di: lib/main.dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Initialize Hive
  await LocalStorageService.init();  // ← Sudah dilakukan

  runApp(const MyApp());
}
```

#### **B. Simpan Data**

```dart
import 'lib/shared/services/local_storage_service.dart';

// Simpan string
await LocalStorageService.write('user_name', 'Budi');

// Simpan number
await LocalStorageService.write('order_count', 5);

// Simpan object (harus di-convert ke Map)
await LocalStorageService.write('user_data', {
  'name': 'Budi',
  'email': 'budi@example.com',
});

// Simpan list
await LocalStorageService.write('orders', [
  {'id': 1, 'status': 'done'},
  {'id': 2, 'status': 'pending'},
]);
```

#### **C. Baca Data**

```dart
// Baca string
String? name = LocalStorageService.read<String>('user_name');
// Output: "Budi"

// Baca number
int? count = LocalStorageService.read<int>('order_count');
// Output: 5

// Baca object
Map<String, dynamic>? userData =
  LocalStorageService.read<Map>('user_data');
// Output: {'name': 'Budi', 'email': 'budi@example.com'}

// Baca list
List? orders = LocalStorageService.read<List>('orders');
// Output: [{'id': 1, ...}, {'id': 2, ...}]
```

#### **D. Hapus Data**

```dart
await LocalStorageService.delete('user_name');
```

### **📍 Tampilan di Settings Page**

- Path: `lib/modules/settings/settings_view.dart`
- Section: "💾 Local Storage (Hive)"
- UI: Input text → tombol "Simpan ke Hive" → display data tersimpan

### **🎯 Data Structure**

```dart
class LocalStorageService {
  static const String boxName = 'appBox';

  static Future<void> init() async {
    await Hive.initFlutter();
    await Hive.openBox(boxName);  // Box name: 'appBox'
  }

  static Box<dynamic> get box => Hive.box(boxName);
}
```

### **💾 Storage Details**

- **Type**: Hive (embedded NoSQL database)
- **Box Name**: `'appBox'`
- **Supported Types**: String, int, double, bool, List, Map
- **Location**: Device filesystem
- **Persistence**: Persisten hingga user uninstall app

### **💡 Use Cases**

```
✅ Cache user profile locally
✅ Store offline orders
✅ Save app preferences/settings
✅ Cache API responses
✅ Store temporary data
```

---

## **3️⃣ SUPABASE (Cloud - Auth & Database)**

### **📁 File Locations**

#### **A. Authentication Service**

```
lib/shared/services/auth_service.dart
```

Functions:

- `signUp(email, password, fullName)` - Daftar user baru
- `signIn(email, password)` - Login
- `signOut()` - Logout
- `getCurrentUser()` - Get user data
- `isLoggedIn()` - Check login status

#### **B. Database Operations**

```
lib/shared/services/supabase_service.dart
```

Functions:

- `fetchTable(tableName)` - Ambil semua data dari tabel
- Extensible untuk custom queries

#### **C. Data Model**

```
lib/data/models/user_model.dart
```

- UserModel class dengan fields: id, email, fullName, avatarUrl, createdAt, updatedAt
- fromMap() & toMap() untuk serialization

#### **D. Repository (CRUD)**

```
lib/data/repositories/user_repository.dart
```

Functions:

- `fetchUserById(userId)` - Get user by ID
- `fetchAllUsers()` - Get all users
- `upsertUser(user)` - Create/update user
- `deleteUser(userId)` - Delete user

#### **E. Authentication Controller (GetX)**

```
lib/modules/auth/auth_controller.dart
```

Functions:

- `signUp()` - Handle signup form
- `signIn()` - Handle login form
- `signOut()` - Handle logout
- Manages form state & error handling

#### **F. UI Pages**

**LoginPage:**

```
lib/modules/auth/login_view.dart
```

- Email & password fields
- Login button
- Error display
- Link ke signup

**SignupPage:**

```
lib/modules/auth/signup_view.dart
```

- Nama, email, password fields
- Signup button
- Error display
- Link ke login

**AccountPage:**

```
lib/modules/account/account_view.dart
```

- Display user profile
- Logout button
- User info (ID, email, registered date)

### **🔧 Inisialisasi (di main.dart)**

```dart
// lib/main.dart
Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Load .env file
  await dotenv.load();

  // Initialize Supabase
  final supabaseUrl = dotenv.env['SUPABASE_URL'] ?? '';
  final supabaseAnonKey = dotenv.env['SUPABASE_ANON_KEY'] ?? '';

  if (supabaseUrl.isNotEmpty && supabaseAnonKey.isNotEmpty) {
    await SupabaseService.init(url: supabaseUrl, anonKey: supabaseAnonKey);
  }

  runApp(const MyApp());
}
```

### **💻 Cara Menggunakan**

#### **A. Sign Up (Daftar User Baru)**

```dart
// Di: lib/modules/auth/auth_controller.dart
final AuthController authController = Get.find();

await authController.signUp(
  email: 'user@example.com',
  password: 'password123',
  fullName: 'Budi Santoso',
);
// ✅ Success → Create user di Supabase + create profile di DB
// ❌ Error → Show error message
```

#### **B. Sign In (Login)**

```dart
await authController.signIn(
  email: 'user@example.com',
  password: 'password123',
);
// ✅ Success → Load user profile + redirect to home
// ❌ Error → Show error message
```

#### **C. Sign Out (Logout)**

```dart
await authController.signOut();
// ✅ Clear user data + redirect to login
```

#### **D. Get Current User**

```dart
// Anywhere in app
final AuthController authController = Get.find();
final UserModel? currentUser = authController.currentUser.value;

if (currentUser != null) {
  print('Name: ${currentUser.fullName}');
  print('Email: ${currentUser.email}');
}
```

#### **E. Fetch User Data from Cloud**

```dart
import 'lib/data/repositories/user_repository.dart';

// Get specific user
final user = await UserRepository.fetchUserById('user-id');

// Get all users
final allUsers = await UserRepository.fetchAllUsers();
```

#### **F. Update User Profile**

```dart
final updatedUser = currentUser?.copyWith(fullName: 'Budi Baru');
await UserRepository.upsertUser(updatedUser!);
```

### **🗄️ Database Schema (Supabase)**

**Table: `users`**

```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  full_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Columns:**

- `id` - User ID (dari Supabase Auth)
- `email` - User email
- `full_name` - User's full name
- `avatar_url` - Profile picture URL (optional)
- `created_at` - Timestamp saat user dibuat
- `updated_at` - Timestamp terakhir update

### **🔐 Setup Supabase**

1. **Buat account** di https://supabase.com
2. **Buat table `users`** dengan query di atas
3. **Enable RLS (Row Level Security)** dengan policies:

   ```sql
   -- Users can read their own data
   CREATE POLICY "Users read own data"
   ON users FOR SELECT
   USING (auth.uid() = id);

   -- Users can update their own data
   CREATE POLICY "Users update own data"
   ON users FOR UPDATE
   USING (auth.uid() = id);
   ```

4. **Set .env** di root project:
   ```
   SUPABASE_URL="https://your-project.supabase.co"
   SUPABASE_ANON_KEY="your-anon-key"
   ```

### **📍 Tampilan di Settings Page**

- Path: `lib/modules/settings/settings_view.dart`
- Section: "☁️ Cloud (Supabase Auth & Database)"
- UI:
  - "Check Auth" button → show login status
  - "Fetch Data" button → show table rows count

### **🎯 Routes (Navigasi)**

```
/login       → LoginView (email + password)
/signup      → SignupView (nama + email + password)
/home        → HomeView (after login)
/account     → AccountView (profile + logout)
/settings    → SettingsView (test all 3 features)
```

### **🔌 Initial Route**

```dart
// lib/core/app_pages.dart
class AppPages {
  static const initial = '/login';  // ← User dimulai di login
}
```

---

## **📊 FEATURE COMPARISON TABLE**

| Fitur             | SharedPreferences       | Hive                         | Supabase                                      |
| ----------------- | ----------------------- | ---------------------------- | --------------------------------------------- |
| **Fungsi**        | Key-value storage       | NoSQL DB                     | Cloud DB + Auth                               |
| **Use Case**      | Preferensi user         | Cache data                   | Cloud sync                                    |
| **Data Type**     | String, bool, int       | Complex objects              | Structured tables                             |
| **Persistence**   | Device local            | Device local                 | Cloud server                                  |
| **Offline**       | ✅ Yes                  | ✅ Yes                       | ❌ No (perlu internet)                        |
| **Sync**          | ❌ No                   | ❌ No                        | ✅ Auto-sync                                  |
| **Location File** | `theme_service.dart`    | `local_storage_service.dart` | `auth_service.dart` + `supabase_service.dart` |
| **UI Demo**       | Settings → Theme toggle | Settings → Hive input        | Settings → Auth check + Account page          |

---

## **🎯 FLOW CHART - USER JOURNEY**

```
APP START
   ↓
[main.dart] Initialize 3 services:
   ├─ SharedPreferences (load theme)
   ├─ Hive (open appBox)
   └─ Supabase (connect to cloud)
   ↓
App checks: Is user logged in?
   ├─ YES → Redirect to /home
   └─ NO → Show /login
   ↓
[LOGIN PAGE]
   ├─ Input email + password
   ├─ Click Login → AuthController.signIn()
   │   ├─ AuthService.signIn() → Supabase auth
   │   ├─ UserRepository.fetchUserById() → load profile
   │   └─ Success → Redirect to /home
   └─ Click "Daftar" → /signup
   ↓
[SIGNUP PAGE]
   ├─ Input nama + email + password
   ├─ Click Daftar → AuthController.signUp()
   │   ├─ AuthService.signUp() → Supabase auth
   │   ├─ UserRepository.upsertUser() → create profile in DB
   │   └─ Success → Redirect to /home
   └─ Click "Login" → back to /login
   ↓
[HOME PAGE] (after login)
   ├─ Bottom nav: Home | Layanan | Profil | Settings
   └─ Account icon available
   ↓
[ACCOUNT PAGE]
   ├─ Show user profile from currentUser.value
   ├─ Display: name, email, ID, registration date
   └─ Click Logout → AuthController.signOut()
       ├─ AuthService.signOut() → Supabase logout
       ├─ Clear currentUser
       └─ Redirect to /login
   ↓
[SETTINGS PAGE] (dari bottom nav)
   ├─ 🎨 Theme Toggle
   │   └─ Switch → ThemeService.toggleTheme()
   │       └─ Save to SharedPreferences
   ├─ 💾 Hive Local Storage
   │   ├─ Input text
   │   ├─ Click "Simpan" → LocalStorageService.write()
   │   └─ Display saved data
   └─ ☁️ Supabase Cloud
       ├─ Check Auth → show login status
       └─ Fetch Data → query table from cloud
```

---

## **🔍 QUICK REFERENCE**

### **Q: Di mana saya bisa toggle tema?**

A: `lib/modules/settings/settings_view.dart` → Section "🎨 Theme Persistence"

### **Q: Di mana saya simpan data lokal?**

A: Pakai `LocalStorageService.write(key, value)` dari mana saja

### **Q: Di mana login page?**

A: `lib/modules/auth/login_view.dart` → Route `/login`

### **Q: Di mana profil user ditampilkan?**

A: `lib/modules/account/account_view.dart` → Route `/account`

### **Q: Di mana saya cek user sudah login atau belum?**

A: `AuthController.currentUser.value` atau `AuthService.isLoggedIn()`

### **Q: Di mana data cloud disimpan?**

A: Supabase table `users` (setup di dashboard Supabase)

### **Q: Bagaimana fetch data dari Supabase?**

A: `UserRepository.fetchTable('table_name')` atau custom query via `SupabaseService.client`

---

## **✅ STATUS LENGKAP**

- ✅ SharedPreferences (theme) - IMPLEMENTED
- ✅ Hive (local storage) - IMPLEMENTED
- ✅ Supabase (auth + database) - IMPLEMENTED
- ✅ All UI pages - IMPLEMENTED
- ✅ All services initialized - IMPLEMENTED
- ✅ Routes configured - IMPLEMENTED
- ✅ flutter analyze - NO ERRORS

---

**Ready to run?**

```powershell
flutter pub get
flutter run
```

Aplikasi akan start di LoginPage! 🎉
