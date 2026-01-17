# TMDB API Key Setup Guide

## Step 1: Create a TMDB Account

1. Visit [https://www.themoviedb.org/](https://www.themoviedb.org/)
2. Click on "Join TMDb" (top right)
3. Fill in the registration form:
   - Username
   - Password
   - Email
4. Verify your email address

## Step 2: Request an API Key

1. Login to your TMDB account
2. Click on your profile icon (top right)
3. Select "Settings"
4. From the left sidebar, click on "API"
5. Click on "Request an API Key"
6. Choose "Developer" option
7. Accept the Terms of Use
8. Fill in the application form:
   - **Type of Use**: Educational/Personal
   - **Application Name**: Movie App (or any name)
   - **Application URL**: http://localhost (for development)
   - **Application Summary**: Personal movie browsing app for learning Flutter
9. Submit the form

## Step 3: Copy Your API Key

1. After approval (usually instant), you'll see your API key
2. Copy the **API Key (v3 auth)** value
3. It will look something like: `a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6`

## Step 4: Add API Key to Your App

1. Open the file: `lib/constants/api_constants.dart`
2. Find this line:
   ```dart
   static const String apiKey = 'YOUR_TMDB_API_KEY_HERE';
   ```
3. Replace `YOUR_TMDB_API_KEY_HERE` with your actual API key:
   ```dart
   static const String apiKey = 'a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6';
   ```
4. Save the file

## Step 5: Run the App

```bash
# Install dependencies
flutter pub get

# Run the app
flutter run
```

## Important Notes

- ⚠️ **Never commit your API key to public repositories**
- 🔒 Keep your API key private and secure
- 📊 Free TMDB API tier allows 1,000,000 requests per month
- ✅ The API key is free forever for personal use

## Troubleshooting

### Error: "Invalid API key"
- Double-check that you copied the correct API key
- Make sure there are no extra spaces in the key
- Verify the key is inside single quotes: `'your_key_here'`

### Error: "Network error" or "Failed to load movies"
- Check your internet connection
- Verify the API key is correctly set
- Check if TMDB services are operational

### Movies not loading
- Make sure you've run `flutter pub get`
- Restart the app after adding the API key
- Check the console for error messages

---

**Need help?** Visit [TMDB API Documentation](https://developers.themoviedb.org/3/getting-started/introduction)
