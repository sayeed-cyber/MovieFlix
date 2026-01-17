# 🎯 EXACTLY WHERE TO ADD YOUR API KEY

## The ONLY File You Need to Edit

**File Path:** `lib/constants/api_constants.dart`

## What You'll See in the File

```dart
class ApiConstants {
  // TODO: Replace with your TMDB API key
  // Get your API key from: https://www.themoviedb.org/settings/api
  static const String apiKey = 'YOUR_TMDB_API_KEY_HERE';  ← CHANGE THIS LINE
  
  static const String baseUrl = 'https://api.themoviedb.org/3';
  static const String imageBaseUrl = 'https://image.tmdb.org/t/p/w500';
  // ... rest of the file
}
```

## What to Change

### ❌ BEFORE (Won't work - this is what you have now)
```dart
static const String apiKey = 'YOUR_TMDB_API_KEY_HERE';
```

### ✅ AFTER (Will work - with your real API key)
```dart
static const String apiKey = 'a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6';
```
*Note: Use YOUR actual key from TMDB, not the example above*

## Step-by-Step Visual Guide

### 1️⃣ Open the File
- Navigate to: `D:\Engg Projects\mobile_app\lib\constants\api_constants.dart`
- Or in VS Code: Use Ctrl+P and type "api_constants.dart"

### 2️⃣ Find Line 5
Look for this exact text:
```dart
static const String apiKey = 'YOUR_TMDB_API_KEY_HERE';
```

### 3️⃣ Replace ONLY the Text Inside Quotes
Keep: `static const String apiKey = '` and `';`
Replace: `YOUR_TMDB_API_KEY_HERE`

### 4️⃣ Your Key Should Look Like
- Length: 32 characters
- Format: Mix of letters and numbers
- Example: `8f7e9d6c5b4a3f2e1d0c9b8a7f6e5d4c`

### 5️⃣ Save the File
- Press Ctrl+S (Windows)
- File → Save

### 6️⃣ Verify It Looks Right

✅ **CORRECT:**
```dart
static const String apiKey = '8f7e9d6c5b4a3f2e1d0c9b8a7f6e5d4c';
```

❌ **WRONG - Missing quotes:**
```dart
static const String apiKey = 8f7e9d6c5b4a3f2e1d0c9b8a7f6e5d4c;
```

❌ **WRONG - Extra spaces:**
```dart
static const String apiKey = ' 8f7e9d6c5b4a3f2e1d0c9b8a7f6e5d4c ';
```

❌ **WRONG - Still placeholder:**
```dart
static const String apiKey = 'YOUR_TMDB_API_KEY_HERE';
```

## How to Get Your TMDB API Key

### Quick 2-Minute Process:

1. **Go to TMDB website**
   ```
   https://www.themoviedb.org/signup
   ```

2. **Create Account**
   - Enter username, email, password
   - Verify email

3. **Request API Key**
   - Login → Click your profile icon
   - Settings → API → Request an API Key
   - Choose "Developer"
   - Fill form:
     * Type: Educational
     * Name: MovieFlix
     * URL: http://localhost
     * Description: Personal project

4. **Copy Your Key**
   - Look for "API Key (v3 auth)"
   - Copy the long string of characters

5. **Paste in File**
   - Open `lib/constants/api_constants.dart`
   - Replace `YOUR_TMDB_API_KEY_HERE` with your key
   - Save!

## Common Mistakes to Avoid

1. ❌ Don't remove the single quotes `'` around the key
2. ❌ Don't add spaces before or after the key
3. ❌ Don't change any other lines in the file
4. ❌ Don't forget to save the file after editing
5. ❌ Don't share your API key publicly

## After Adding the Key

Run the app:
```bash
flutter run
```

If you see movies loading → ✅ Success!
If you see "Invalid API key" error → ❌ Check the key again

## Need More Help?

- Detailed guide: `TMDB_API_SETUP.md`
- Setup steps: `QUICK_START.md`
- Full checklist: `SETUP_CHECKLIST.md`

---

**That's it! Just ONE line to change in ONE file!** 🎉
